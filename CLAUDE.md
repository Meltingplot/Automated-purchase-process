# CLAUDE.md

## Project Overview

**ERPNext Procurement AI** (`procurement_ai`) is a Frappe v15 custom app that automates the purchase process. Upload any procurement document (cart, order confirmation, delivery note, invoice) and the plugin extracts structured data via a multi-LLM consensus pipeline, then creates the complete ERPNext document chain retrospectively.

**Publisher:** Meltingplot GmbH | **License:** MIT | **Python:** >=3.11

## Running Tests

```bash
cd /home/tim/python/frappe_docker/development/apps/Automated-purchase-process
pytest tests/                    # all 8 test files, pure Python (no Frappe instance needed)
pytest tests/test_sanitizer.py   # single file
```

Tests are standalone unit tests using pytest + unittest.mock. No Frappe site required.

## Key Commands (inside dev container)

```bash
bench migrate                    # imports custom field fixtures
bench build                      # compiles JS (purchase_order/receipt/invoice_custom.js)
bench restart                    # restart workers after code changes
```

## Architecture

### Processing Pipeline

```
Upload (PDF/Image/Email)
  -> Text + page images extracted (pdfplumber for PDFs, PIL for images)
  -> Native text detection (is_native_text flag: >=50% pages have rich text)
  -> InputSanitizer (NFKC normalize, strip invisible chars, injection scan)
  -> Conventional OCR baseline (Tesseract/EasyOCR on page images, cross-check only)
  -> Document Classification (via LLM consensus on document_type field)
  -> Parallel LLM Extraction (Claude / OpenAI / Gemini / Local)
     Strategy depends on document type:
       Native text PDF (e-invoices, digital docs): text as primary source
       Scanned PDF / images: page images via vision as primary source
     Local LLMs always receive text only (vision support varies)
  -> OutputGuard (JSON extraction, Pydantic validation, plausibility checks)
  -> ConsensusEngine (field-by-field majority voting, OCR cross-check)
  -> Validation (confidence threshold, required fields)
  -> [if require_document_review] Human Review UI (edit fields, map items)
  -> RetrospectiveChainBuilder (Supplier -> PO -> PR -> PI)
  -> Attach source file to created documents
```

### Document Review Workflow

When `require_document_review` is enabled in Settings (default: on), the pipeline pauses after LLM extraction and consensus, entering the **Awaiting Review** status. The user sees:

- **Header fields** — editable inputs for all extracted fields (supplier, dates, amounts, etc.) with per-field confidence badges (N/M agreement across LLM providers). `document_type` is an editable Select — it determines which documents get created; `run_chain_from_review()` prefers it over the original classification (via `_resolve_detected_type`).
- **Items table** — editable rows for each line item (incl. per-item Tax % and Type stock/service), with a "Map to Item" Link control to manually select an existing ERPNext Item (bypasses `_resolve_item` fuzzy matching). Rows can be **deleted** (× button) and **added** ("+ Add Item"); collection reindexes by DOM order.
- **Totals plausibility line** — live check: items sum vs. Subtotal, and Subtotal + Tax + Shipping vs. Total. Both checks tolerate either subtotal convention — goods-only (shipping on a separate line) or goods+shipping — by comparing against whichever value the Subtotal matches and adding the shipping field only when it is not already inside the Subtotal. (A shipping *item row* is mirrored to the Shipping Cost field; it must not also be counted again.)
- **Approve & Create Documents** button — saves `reviewed_data` + `item_mapping` JSON, triggers `run_chain_from_review()` background job. Client-side validation blocks approval with a clear message when a date field is empty, a row has no item name, or no rows exist; the server rejects invalid reviewed data with a per-field Pydantic error list. The button is guarded against double-clicks (`frappe.dom.freeze`).

The `item_mapping` parameter flows through `RetrospectiveChainBuilder.build_chain()` into all three chain builders (`_build_items`, `_build_receipt_items`, `_build_invoice_items`). When an item index has a mapped item_code, `_resolve_item()` is skipped entirely for that item.

**Index alignment**: `sanitize_extracted_data()` stamps every item with `_orig_idx` (its index in the raw/reviewed list) before removing shipping/discount/surcharge rows. All consumers of `item_mapping`/`stock_uom_mapping` (the three `_build_*_items`, `precreate_items`, `check_review_matches`) key mapping lookups by `item.get("_orig_idx", idx)` — never by position in the sanitized list.

When `require_document_review` is disabled, the pipeline auto-creates documents as before (no pause).

### Module Layout

| Directory | Purpose |
|---|---|
| `procurement_ai/doctype/` | 4 DocTypes: AI Procurement Job, AI Extraction Result (child), AI Procurement Settings (single), AI Escalation Log |
| `procurement_ai/api/` | `ingest.py` (upload + pipeline), `status.py` (dashboard stats) |
| `procurement_ai/page/` | Procurement AI Dashboard (custom Frappe page) |
| `extraction/` | `pdf_parser.py`, `ocr_engine.py` (Tesseract/EasyOCR), `preprocessor.py`, `email_parser.py` |
| `llm/` | `graph.py` (LangGraph StateGraph), `nodes.py`, `models.py` (provider factory), `prompts.py`, `sanitizer.py`, `output_guard.py`, `consensus.py`, `schemas.py` (Pydantic), `local_trust.py`, `local_health.py` |
| `chain_builder/` | `retrospective.py` (orchestrator), `document_matcher.py` (find-before-create), `supplier.py`, `purchase_order.py`, `purchase_receipt.py`, `purchase_invoice.py`, `attachments.py` |
| `validation/` | `field_validator.py`, `amount_checker.py`, `supplier_matcher.py` |
| `utils/` | `security.py` (file upload validation), `logging.py` |
| `fixtures/` | `custom_field.json` (6 custom fields on PO/PR/PI) |
| `public/js/` | `purchase_order_custom.js`, `purchase_receipt_custom.js`, `purchase_invoice_custom.js` |

### DocTypes

- **AI Procurement Job** (`AIPROC-####`): Central job record. Tracks status (Pending/Processing/Awaiting Review/Needs Review/Completed/Error), has a `company` field (Link to Company, required) that defaults to `AI Procurement Settings.default_company` but can be changed per job, stores OCR text, extraction results (child table), consensus data, confidence score, reviewed_data (user-corrected JSON), item_mapping (user-selected Item codes), and links to created Supplier/PO/PR/PI. All chain builders use the job's company for warehouse/account lookups. Deletion clears `ai_procurement_job` back-references on linked PO/PR/PI via `on_trash`.
- **AI Extraction Result**: Child table of Job. One row per LLM provider with extracted_data JSON, confidence, timing, token count, deviation fields.
- **AI Procurement Settings** (Single): All configuration -- API keys (Password fields), LLM provider settings, OCR engine choice, confidence threshold, auto-submit toggle, escalation email, local LLM config (provider/URL/model/trust level).
- **AI Escalation Log** (`ESC-####`): Created when consensus fails. Types: Low Confidence, Field Dispute, Amount Mismatch, Supplier Unclear, OCR Mismatch, Processing Error.

### Custom Fields (via fixtures)

6 hidden fields on Purchase Order, Purchase Receipt, Purchase Invoice:
- `ai_retrospective` (Check) -- marks document as AI-created
- `ai_procurement_job` (Link -> AI Procurement Job) -- traceability

All are `read_only=1`, `no_copy=1`, `hidden=1`, `print_hide=1`.

### Retrospective Chain Logic

| Source Document | Creates |
|---|---|
| Cart / Order Confirmation | Purchase Order |
| Delivery Note | Purchase Order + Purchase Receipt |
| Invoice | Purchase Order + Purchase Receipt + Purchase Invoice |

Source file is attached to all **newly created** documents via Frappe's File attachment system. Matched (existing) documents do not get a duplicate attachment.

### Document Matching (`document_matcher.py`)

The chain builder uses "find before create" logic. For each document type, it first tries to match an existing document before creating a new one. All queries exclude cancelled documents (`docstatus != 2`).

**Purchase Order matching** (`find_matching_purchase_order`):

| Priority | Method | Confidence | Description |
|---|---|---|---|
| 1 | `po_name_exact` | 1.00 | `order_reference` matches PO `name` exactly |
| 2 | `po_confirmation_no` | 0.95 | `order_reference` matches PO `order_confirmation_no` **and** the PO's items cover the extracted document (coverage ≥ 0.7) |
| 3 | `items_supplier_date` | 0.70–0.90 | Supplier + item overlap (Jaccard >= 0.7) + date proximity (±90 days), boosted by amount match and date closeness |

**Purchase Receipt matching** (`find_matching_purchase_receipt`):

| Priority | Method | Confidence | Description |
|---|---|---|---|
| 1 | `pr_linked_to_po` | 0.95 | A PR Item links to the matched PO **and** that PR's items overlap the document (Jaccard ≥ 0.7) |
| 2 | `pr_items_supplier_date` | 0.65–0.85 | Supplier + item overlap + date proximity |

> **Multiple invoices per order (same Auftragsnummer, different items)** — the central edge case. An order delivered/invoiced in parts is captured **retrospectively as fully independent chains**: a separate PO + PR + PI per invoice, even though they share one supplier order number. Every matcher is therefore item-aware, so a later invoice is never merged into an earlier part:
> - **PO** `po_confirmation_no` — the Auftragsnummer is stamped on every retrospective PO of that order, so it alone is ambiguous. It is gated by item **coverage** (≥ 0.7 of the extracted items present on the PO): a PO from a different part (disjoint items) is not reused → a new PO is created. (This is the automatic equivalent of the manual "append `-1` to the order id" workaround.)
> - **PR/PI PO-link** (`_match_pr_by_purchase_order` / `_match_pi_by_purchase_order`) — scan **all** linked PRs/PIs and reuse one only when its items overlap the document (Jaccard ≥ 0.7).
> - **PI amount+date** — gated by item overlap so an unrelated same-supplier invoice with a coincidentally similar total is not pulled in.
>
> All gates use `_LINKED_DOC_MIN_OVERLAP` (0.7) and return *no match* when no extracted item resolves to an existing code (identity unverifiable → create fresh rather than risk a wrong merge). Without these gates, invoice 2 of a multi-invoice order got merged into invoice 1's PO/PR/PI — surfacing as wrong amounts or ERPNext's "Rate must be same as Purchase Order".

**Purchase Invoice matching** (`find_matching_purchase_invoice`):

| Priority | Method | Confidence | Description |
|---|---|---|---|
| 1 | `bill_no` | 1.00 | `document_number` matches PI `bill_no` + same supplier |
| 2 | `pi_linked_to_po` | 0.90 | A PI Item links to the matched PO **and** that PI's items overlap the document (Jaccard ≥ 0.7) |
| 3 | `pi_amount_date` | 0.60–0.80 | Supplier + total amount (±5%) + date proximity (±90 days), **gated by item overlap** (Jaccard ≥ 0.7) — without it, an unrelated invoice from the same supplier with a coincidentally similar total/date got pulled in. Returns no match when no extracted item resolves to an existing code (identity unverifiable). |

**Ambiguity check**: For fuzzy matches (priority 3), if top-2 candidates are within 0.10 confidence, no match is returned (too ambiguous).

**Item linking**: For **every** upstream document — whether it was matched or freshly created — `build_chain()` calls `build_item_links()` to map extracted items to that document's item rows (by item_code, then keyword overlap, then qty+rate). The result is keyed by **extracted item index**, which is exactly what the PR/PI builders look up (`po_item_links[idx]`), so it populates `purchase_order_item` on PR items and `po_detail`/`pr_detail` on PI items for ERPNext's partial receipt/invoice tracking. (The `DocumentMatch.item_links` returned by the matchers is keyed by `item_code` and is **not** used for this — the builders need index keys, so `build_chain()` always recomputes via `build_item_links()`.)

**Result flags**: `build_chain()` returns `*_matched` booleans (e.g. `purchase_order_matched: True`), `*_match_method`, and `*_match_confidence` for each document type.

### Item Matching (`_resolve_item` / `_try_resolve_item` in `purchase_order.py`)

All three chain builders (PO, PR, PI) use the same 4-step matching hierarchy via `_resolve_item`. The `_try_resolve_item` variant runs steps 1-3 only (no creation) and is used by `document_matcher.py` during matching to avoid side effects:

1. **Supplier + supplier_part_no** — query `Item Supplier` child table for matching `supplier` + `supplier_part_no`, prefer items with `delivered_by_supplier=1`; also accept non-drop-ship if exact match
2. **Item code + text overlap** — find items with `delivered_by_supplier=1` where ERPNext item_code matches the extracted code, AND at least one keyword from item_name/description overlaps
3. **Text match** — search any Item by `item_name` LIKE with extracted keywords, score candidates by keyword overlap (requires 2+ keyword matches to accept)
4. **Create new Item** — creates with `delivered_by_supplier=1`, populates `supplier_items` child table with supplier + `supplier_part_no` from extracted data (only in `_resolve_item`, not `_try_resolve_item`)

Keywords are extracted by tokenizing item_name + description, filtering out words < 3 chars and German/English stopwords, sorted longest-first for specificity.

### ERPNext Default Lookups

All chain builders dynamically query defaults instead of hardcoding names:

| Lookup | Primary Source | Fallback |
|---|---|---|
| Supplier Group | `Buying Settings.supplier_group` | First non-group Supplier Group |
| Item Group | `Stock Settings.item_group` | First non-group Item Group |
| Warehouse | `Company.default_warehouse` | First non-group Warehouse (filtered by company) |
| Expense Account | `Company.default_expense_account` | `account_type="Cost of Goods Sold"` → `"Expense Account"` → any non-group Expense account |
| Tax Template / Category | Tax Rule via `erpnext.accounts.party.set_taxes` (supplier `tax_category` + `supplier_group`) → sets `taxes_and_charges` + `tax_category` | None — VAT still comes from the per-item Item Tax Templates (see Tax Handling) |

All throw clear errors if no fallback exists.

### Item Type Classification

The LLM classifies each line item as `item_type: "stock"` (physical goods) or `"service"` (fees, shipping, licenses, consulting, installation). New Items are created with `is_stock_item=0` for services, `is_stock_item=1` for stock. The field is defined in `llm/schemas.py` (LineItem) and sanitized in `retrospective.py` to only allow "stock"/"service"/None.

### Shipping & Discount Line Item Extraction

`sanitize_extracted_data()` in `retrospective.py` detects and extracts special line items before they reach the chain builders:

- **Shipping items** — removed from the items list when `shipping_cost` is already set (avoids double-counting). Detected by keywords (versand, shipping, freight, dhl, dpd, ups, etc.) via `_is_shipping_item()`.
- **Discount items** (Rabatt/Skonto/Vorkasserabatt) — removed from the items list and summed into `discount_amount`. Detected by keyword AND negative `total_price` via `_is_discount_item()`. Applied as document-level `discount_amount` with `apply_discount_on: "Net Total"` on PO/PR/PI, so it reduces the invoiced amount without affecting individual item rates or warehouse stock values.
- **Surcharge items** (Mindermengenaufschlag/Kleinmengenzuschlag) — removed from items list and summed into `surcharge_amount`. Detected by keyword via `_is_surcharge_item()`. Applied as "Actual" charge in `_build_charge_rows()` (like shipping), so it increases item cost proportionally.

### Item Code Consistency Across Chain

When the chain builder creates PO → PR → PI, downstream builders (PR, PI) must use the same `item_code` as the PO. The `po_item_links` / `pr_item_links` dicts carry `item_code` from upstream documents. PR/PI builders prioritize linked item_code over re-resolution to prevent ERPNext validation errors ("Item Code must be equal to...").

### UOM Mapping

German UOM aliases from LLM output are mapped to ERPNext standard UOMs (`_resolve_uom` in `purchase_order.py`): `Stk/Stück` → system piece UOM (dynamically resolved), `kg` → `Kg`, etc. Falls back to the system piece UOM if no match. UOM Conversion Factor records require a `category` field (Link to UOM Category) — `_get_uom_category()` prefers "Anzahl", falls back to the first available category.

### Tax Handling

**VAT is delegated to ERPNext** — procurement_ai no longer builds VAT rows from the per-item `tax_rate`. Each Item carries a (generic) **Item Tax Template** at the Item-master level; on `insert()` ERPNext's `set_missing_item_details` fills `item_tax_rate` per line, `set_taxes_and_charges` adds one `On Net Total` tax row per VAT account (`set_by_item_tax_template=1`, **rate 0**), and `calculate_taxes_and_totals` computes the real per-item tax. The summary tax row legitimately shows **rate 0** while `tax_amount` is correct — this is standard ERPNext behavior with Item Tax Templates, not a bug.

`_apply_tax_template()` (in `purchase_order.py`, reused by PR/PI) only drives the *selection*: it copies the supplier's `tax_category` onto the document and resolves the Purchase Taxes and Charges Template via the Tax Rule (`erpnext.accounts.party.set_taxes`), recording it on `taxes_and_charges`. Failure (no Tax Rule / erpnext unavailable) is non-fatal — VAT still comes from the Item Tax Templates.

> **Why not pre-build the taxes table?** `set_taxes_and_charges` early-returns if `taxes` is already populated, so pre-filling VAT rows (the old `_build_taxes`) blocked ERPNext's per-item computation and left `rate=0` with no tax. The fix: leave `taxes` empty at insert, then append our charge rows afterwards (see below).

Shipping (Versandkosten) and surcharge (Mindermengenaufschlag) are **Bezugsnebenkosten** built by `_build_charge_rows()` as `charge_type="Actual"`, `category="Valuation and Total"` rows so they hit stock valuation (landed cost), not just the total.

`_finalize_charges()` runs **after `insert()`** (so ERPNext's per-item VAT auto-population isn't blocked) and, **only when there is a charge**, restructures the taxes table so the charge carries VAT at the Hauptleistung's rate — an ERPNext `Actual` charge has no own tax code, so the only native way to tax it is "charge first + On Previous Row Total":

1. The charge rows are moved to the **front** (rows 1…k).
2. The **main** VAT row is picked via `_main_vat_index()` = the Item-Tax-Template row with the largest `tax_amount` (with mixed 7%/19% items, the rate whose tax is already higher before shipping).
3. That **one** row is converted in place: `charge_type` `On Net Total` → `On Previous Row Total`, `rate` 0 → the real rate (`_rate_for_account()` reads `item_tax_rate`), `row_id` → last charge row, `set_by_item_tax_template` → 0. No second row is added (otherwise the print format would show two rows for the same rate). All other VAT rows stay item-tax-template-driven.

Then `save()` recomputes. ERPNext's `_get_tax_rate()` (taxes_and_totals.py) resolves the rate **per item** from `item_tax_rate` for *every* charge type — including `On Previous Row Total` — so with mixed 7%/19% items each item (and its proportional shipping share) is taxed at *its own* rate, **as long as it carries the main account in its Item Tax Template** (even at 0%). The row's explicit `rate` is only the UI-displayed value and the fallback for items that omit the main account. `_warn_items_missing_account()` logs a warning for exactly that misconfiguration (an item whose Item Tax Template lacks the main account would otherwise fall back to the row rate).

### LLM Amount Convention

Prompts explicitly instruct LLMs to return **NET amounts** (before tax / Netto) for all monetary fields (`unit_price`, `total_price`, `subtotal`, `total_amount`). This matches ERPNext's expectation where tax is applied separately via Tax Templates. The `OutputGuard` plausibility check accepts both net-style (`items + tax = total`) and gross-style (`items = total`) totals without false-flagging.

### Currency Handling

Prompts instruct LLMs to **prefer EUR** when a document shows amounts in more than one currency (extract the EUR values, set `currency: "EUR"`). The review UI exposes `currency` as a **Link control (Currency doctype)** so the user can override the extracted currency; per-item rates are independently editable to enter the values in the chosen currency. The review UI always shows the **original** extracted currency (no conversion in the UI) so the reviewer can compare amounts against the source document.

**All documents are booked in the company base currency** (no multi-currency sub-ledgers). `_convert_to_company_currency()` in `retrospective.py` runs once in `build_chain()` (after approval, before matching): for a foreign-currency document it multiplies every absolute monetary field (item `unit_price`/`total_price`, `subtotal`, `tax_amount`, `total_amount`, `shipping_cost`, `discount_amount`, `surcharge_amount`) by the exchange rate **at the document date** via ERPNext's `get_exchange_rate(currency, company_currency, document_date, args="for_buying")`; percentages (`tax_rate`, `discount_percent`) are left untouched. The whole chain (PO/PR/PI) is then created in the base currency, so ERPNext's `validate_party_account_currency` never trips (it otherwise rejects the *first* foreign-currency invoice of a supplier with no base-currency ledger history). If no exchange rate exists for the document date it raises a clear error pointing at the `Currency Exchange` record. Created docs get an audit comment recording the original currency, total, and applied rate (`_currency_note`). The review UI's comparison panel converts the extracted total with the same rate before computing the delta, so the displayed delta reflects a real mismatch, not the FX difference.

`_apply_document_currency()` in `purchase_order.py` (reused by PR/PI) then just sets the transaction `currency` (now the base currency) with `conversion_rate` at 1 — it is a defensive no-op once conversion has run.

### LLM Provider Support

Cloud providers via LangChain: Claude (`langchain-anthropic`), OpenAI (`langchain-openai`), Gemini (`langchain-google-genai`). Model IDs are configurable in Settings (`claude_model_name`, `openai_model_name`, `gemini_model_name`); fallback defaults live in `DEFAULT_CLOUD_MODELS` in `llm/models.py`.

Local LLMs via `ChatOpenAI` with custom `base_url`: Ollama, vLLM, llama.cpp, LM Studio. All implement OpenAI-compatible API.

Trust levels for local LLMs: `full` (1.0 weight, 70B+), `reduced` (0.5, 13B-70B), `validation_only` (0.0, <13B).

Minimum 1 active provider required. Single-provider operation is allowed but forces human review (no auto-acceptance without consensus). With 2+ providers, the `require_document_review` setting controls whether review is optional.

### Security Layers

1. **InputSanitizer** -- NFKC normalization, invisible char removal, injection pattern detection (13 patterns)
2. **Prompt isolation** -- text content in `--- BEGIN/END DOCUMENT DATA ---` block in user message, never in instructions. For vision extraction, page images are sent as separate `image_url` content blocks in the same user message (structurally separated, not text-delimited). System prompt instructs LLM to treat document content as data, not instructions.
3. **OutputGuard** -- JSON extraction, Pydantic schema validation, arithmetic plausibility checks
4. **ConsensusEngine** -- multi-LLM voting makes single-provider manipulation ineffective
5. **Local LLM Trust** -- configurable weight reduction for smaller/more vulnerable models

### API Endpoints

- `POST /api/method/procurement_ai.procurement_ai.api.ingest.process` -- upload file, create job, enqueue processing (requires `create` permission on AI Procurement Job)
- `GET /api/method/procurement_ai.procurement_ai.api.status.get_job_status` -- job status + created doc links
- `GET /api/method/procurement_ai.procurement_ai.api.status.get_dashboard_stats` -- status counts, recent jobs, open escalations (requires `read` permission on AI Procurement Job)

### Scheduler

`process_pending_jobs()` runs on every scheduler tick (`all`), picks up to 10 pending jobs and enqueues them via `frappe.enqueue()` on the `long` queue.

### hooks.py

- `scheduler_events.all` -- process pending jobs
- `doctype_js` -- injects "AI Retrospective" badge into PO, PR, PI forms
- `fixtures` -- Custom Field filtered by `module = "Procurement AI"`

## Dependencies

LangGraph, LangChain (anthropic/openai/google-genai), pdfplumber, pytesseract, easyocr, Pillow, pydantic v2, python-magic, requests.

## Conventions

- Python: formatted with black, imports sorted with isort (black profile), minimum Python 3.11+
- All LLM-facing text passes through `InputSanitizer.sanitize()` before reaching any prompt
- All LLM outputs pass through `OutputGuard.validate_extraction()` before being trusted
- Chain builder functions accept `settings: dict` (from `get_settings_dict()`) and use `settings.get("default_company")` for company-scoped queries (warehouse, expense account)
- Custom fields on standard DocTypes are managed via `fixtures/custom_field.json`, never created programmatically
- File attachments use Frappe's built-in `File` DocType with `attached_to_doctype`/`attached_to_name`
- **Never hardcode ERPNext master data names** (Supplier Group, Item Group, Warehouse, Account). Always query defaults from Settings/Company first, then fall back to dynamic lookup, then `frappe.throw()` with a clear message
- Item matching logic lives in `purchase_order._resolve_item()` and is reused by all three chain builders via import
- UOM resolution lives in `purchase_order._resolve_uom()` and is reused by all three chain builders via import
- New items are created with `delivered_by_supplier=1` and linked to the supplier via `supplier_items` child table. `is_stock_item` is set based on `item_type` ("service" → 0, else → 1)
- LLM extraction uses NET amounts; VAT is computed by ERPNext from the per-item Item Tax Templates (we only set `tax_category`/`taxes_and_charges`), and shipping/surcharge charges are appended after insert (see Tax Handling)
- PR/PI builders must use `item_code` from `po_item_links`/`pr_item_links` when available — never re-resolve independently
- Shipping and discount line items are extracted into document-level fields during sanitization, not kept as item rows
- Phone numbers: `_clean_phone()` replaces `/` with space (German area/number format with `/` is rejected by Frappe)
- UOM Conversion Factor requires `category` field — use `_get_uom_category()` (prefers "Anzahl")
- `frm.call("method_name")` (string form) invokes document methods; `frm.call({ method: "name" })` (object form) resolves as module-level function — use string form for `@frappe.whitelist()` methods on the DocType class
- `process_document` on AI Procurement Job allows statuses: Pending, Error, Needs Review
- `frappe.enqueue()` parameter naming: use `procurement_job_name` (not `job_name`) to avoid collision with frappe's reserved `job_name` parameter
- `get_password()` calls must use `raise_exception=False` for optional API key fields
