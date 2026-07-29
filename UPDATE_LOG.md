# UPDATE LOG — ver 160
**Serial:** SHJ-160-290726
**Date:** 2026-07-29
**Base:** ver 158 (SHJ-158-270726)

---

## PATCH_v160 — Editable Terms & Conditions, Document Type Toggle & Square Red Stamp Only

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Document Type Switcher | Added a `<select id="nmq-doc-type">` within the "Trading Quotation" header card to toggle between Quotation and PI. This updates printed headers, labels, and WhatsApp messages dynamically. |
| 2 | Side-by-Side Shipping Details | Added a collapsible shipping details section with checkbox. When unchecked, name, GSTIN, and address fields become editable. When checked, they dynamically mirror billing customer details. The printed layout removes "BILL FROM" and shows "BILL TO" and "SHIP TO" side-by-side. |
| 3 | Square Stamp Only | Removed the circular red stamp from the signatory section, leaving only the rotated square red stamp (`SHREEJI INDUSTRIES DELHI`). |
| 4 | Custom Editable Terms & Conditions | Implemented a CRUD point list editor on the trading quote tab. Custom points are loaded and saved dynamically inside `localStorage`. Output printed document dynamically loops and renders only the active points. |
| 5 | Syntax and Empty Load Fixes | Ensured `nmqRenderTerms()` runs before the empty item list early return in `nmqRender()`, guaranteeing terms editor loads even on zero items. Ran node syntax validations across client HTML/JS files successfully. |

---

# UPDATE LOG — ver 158
**Serial:** SHJ-158-270726
**Date:** 2026-07-27
**Base:** ver 157 (SHJ-157-270726)

---

## PATCH_v158 — Product DB Tags / Categories & Filtered Market Rates Printing

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Tags Option in Product DB | Added a "Tags / Categories" selection interface to the Product DB Add/Edit form, supporting toggleable pills of default tags (`Special Purpose HS`, `Common Market`, `DJ`, `T22O Package`, `Pin Based`) and custom tags (saved in `localStorage` under `shj_product_db_tags`). Tags are shown as colored badges in the database list. |
| 2 | Product GS Schema Sync | Added `tags` to `PROD_HDR` headers inside `product.gs` App Script. The synchronization logic automatic schema migration pulls/pushes this column safely without data loss. |
| 3 | Market Rates Mapping to Product DB | Reworked the Market Rates tab list to load profile items dynamically from the Product DB. Individual cost parameters (weight, size, GST, labour, anodizing, margin) are mapped by product code and stored in `localStorage` under `shj_market_prod_details`. |
| 4 | Category Filter Bar | Implemented a horizontal scrolling category filter bar with selection pills in the Market Rates tab (supporting `All`, `Uncategorized`, and specific tag filtering). Clicking a category filters the live list view. |
| 5 | Filtered PDF & Print Lists | Updated the Print Price List and PDF exports to restrict printing strictly to the currently selected category profiles. |

---

# UPDATE LOG — ver 157
**Serial:** SHJ-157-270726
**Date:** 2026-07-27
**Base:** ver 156 (SHJ-156-270726)

---

## PATCH_v157 — Size Input & PPL Formula and Clean Client Print Layout

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Size (mm) Input | Added a "Size (mm)" input to the Market Rates editor. Default is 0 (denoting standard 12ft length). |
| 2 | Cut-size Weight & Rate | Calculated weight as `base_weight / ppl` and base rate as `(base_weight * rawPrice) / ppl` where `ppl = pcsCalc(size)` whenever `size > 0`. |
| 3 | Print Layout Cleaned | Excluded Raw Al Price from header, and completely hid Weight (Kg) and Base Rate (₹) columns from printed/PDF tables to show only S.No, Item Name (with size details if applicable), and Final Rate. |

---

# UPDATE LOG — ver 156
**Serial:** SHJ-156-270726
**Date:** 2026-07-27
**Base:** ver 155 (SHJ-155-270726)

---

## PATCH_v156 — Dynamic Ingot Cost Linked Re-calculations and Weight Index

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Raw Price Auto-Calc | Made Raw Aluminium price input automatically calculate Base and Final rates in real-time across all items, including the active editor row. |
| 2 | Weight Indexing | Displayed a dynamic Weight Index column (`Final Rate * Wt/Len`) on the printed/PDF price list. |
| 3 | Formula Synchronization | Ensured all price index and calculation formulas align exactly with estimate items and PI templates. |

---

# UPDATE LOG — ver 155
**Serial:** SHJ-155-270726
**Date:** 2026-07-27
**Base:** ver 154 (SHJ-154-270726)

---

## PATCH_v155 — Aligned Market Rate Cost Formula with PI/Estimate Costing

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Formula Sync | Aligned the costing formula exactly with the PI (Proforma Invoice) generation formula: `gstAmount = Base * GST/100`, `subtotal = Base + gstAmount + Labour + Anodizing`, and `Final Rate = subtotal * (1 + Margin/100)`. |
| 2 | Print Interceptor Fix | Excluded the Market Rates tab from the global estimate printer click listener. The "Print Price List (PDF)" button now correctly pops up and opens the print dialog instead of failing or throwing errors. |
| 3 | Version Sync | Sync build stamps, SW cache `shreeji-v155`, and login footers to v155. |

---

# UPDATE LOG — ver 154
**Serial:** SHJ-154-270726
**Date:** 2026-07-27
**Base:** ver 153 (SHJ-153-260726)

---

## PATCH_v154 — Interactive Market Rate Calculator and Clean Client Price List Print

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Interactive CRUD | Changed the Market Rate page to a dynamic calculator list where users can Add, Edit, and Delete items. |
| 2 | Cost Details Row | Included item fields: Item Name, Base Rate, GST (%), Labour, Anodizing, and Margin (%). |
| 3 | Formula Calculation | Calculated Final Rate as `(Base + Labour + Anodizing) * (1 + GST/100) * (1 + Margin/100)`. |
| 4 | Client-Safe Printing | Added a "Print Price List (PDF)" button generating a clean, professional A4 list containing ONLY "Item Name" and "Final Rate (₹)" columns (中間 columns remain hidden). |
| 5 | Estimate Integration | Built an "Import Est" feature to copy description and base rate entries from the active estimate directly into the Market list. |
| 6 | Version Sync | Sync build stamps, SW cache `shreeji-v154`, and login footers to v154. |

---

# UPDATE LOG — ver 153
**Serial:** SHJ-153-260726
**Date:** 2026-07-26
**Base:** ver 152 (SHJ-152-260726)

---

## PATCH_v153 — 48 Tags per Sheet and Enlarged Readable Tag Fonts

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | 48 Tags Per Page | Adjusted the grid layout to support exactly 48 tags per A4 sheet (6 columns x 8 rows) for optimized sheet utilization. |
| 2 | Big, Visible Tag Fonts | Enlarged and bolded tag content fonts (Customer name to 12px 900 bold, Code to 9.5px, Description to 10.5px bold) to fill the 30x30mm space completely for maximum visibility. |
| 3 | Overlap Protection | Capped the description line width at 68% to prevent overlap with the absolute positioned quantity circle in the bottom-right corner. |
| 4 | Auto-Replication Update | Updated the fill-page checkbox label and JavaScript replicator loop to clone 48 copies. |
| 5 | Version Sync | Sync build stamps, SW cache `shreeji-v153`, and login headers to v153. |

---

# UPDATE LOG — ver 152
**Serial:** SHJ-152-260726
**Date:** 2026-07-26
**Base:** ver 151 (SHJ-151-260726)

---

## PATCH_v152 — 42 Tags per Sheet and First Tag Page-Replication

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | 42 Tags Per Page | Adjusted the grid layout to support exactly 42 tags per A4 sheet (6 columns x 7 rows) instead of the previous 54. |
| 2 | Auto-Replication Checkbox | Added a "Fill page with 1st tag (42 copies)" checkbox next to print options. When checked, the first tag in the list is automatically cloned 42 times to populate the entire page grid for easy bulk printing. |
| 3 | Version Sync | Sync build stamps, SW cache `shreeji-v152`, and login headers to v152. |

---

# UPDATE LOG — ver 151
**Serial:** SHJ-151-260726
**Date:** 2026-07-26
**Base:** ver 150 (SHJ-150-260726)

---

## PATCH_v151 — Small Tags Customer Name Formatting and Box Column Removal

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Box Column Removed | Removed the "Box" input column and output details from the 30x30mm tag layout, tables, and generators. |
| 2 | Big, Bold Customer Name | Formatted the Customer No. line to show only the customer name at the top in large, bold, uppercase font without prefixes. |
| 3 | Quantity Unit Parser | Split quantity inputs to parse numbers and units (defaulting to 'pcs'), rendering them as double lines within the print/preview circles. |
| 4 | Version Sync | Sync build stamps, SW cache `shreeji-v151`, and login headers to v151. |

---

# UPDATE LOG — ver 150
**Serial:** SHJ-150-260726
**Date:** 2026-07-26
**Base:** ver 149 (SHJ-149-260726)

---

## PATCH_v150 — Pill Navigation Buttons and 30x30mm Tag Grid System

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Pill Tab Buttons | Replaced the old low-contrast white-on-light tabs with clear, dark-blue rounded pill buttons for the sub-tabs. |
| 2 | A4 Tag Grid (30x30mm) | Added the "🏷️ Item Tag (30x30)" sub-tab option, rendering a grid of up to 54 tags (6x9) on an A4 sheet. It features page-breaks for multi-page printing if the count exceeds 54. |
| 3 | Estimate Import | Added a one-click "Import Est" button to pull row details from the current active estimate (customer name, box numbering, parsed product codes, names, quantities) directly into the tags list. |
| 4 | Grid Preview and Print | Implemented a dedicated live A4 grid preview box and print generation engine for the 30x30mm box layout. |

---

# UPDATE LOG — ver 149
**Serial:** SHJ-149-260726
**Date:** 2026-07-26
**Base:** ver 148 (SHJ-148-260726)

---

## PATCH_v149 — Exclude Switcher & Address Print from Estimate Print Interceptor

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Tab Switcher Excluded | Modified `patchPrintButtons()` to check for and skip buttons carrying the `.app-sw-btn` class, preventing tab button clicks from triggering estimate print validation warnings. |
| 2 | Address Print Buttons Excluded | Modified `patchPrintButtons()` to skip any buttons contained inside `#section-address`, allowing the page's printer button to operate with its own layout logic instead of routing to the estimate engine. |
| 3 | Version Sync | Sync build stamps, SW cache `shreeji-v149`, and headers to v149.

---

# UPDATE LOG — ver 148
**Serial:** SHJ-148-260726
**Date:** 2026-07-26
**Base:** ver 147 (SHJ-147-240726)

---

## PATCH_v148 — Dynamic Label Sizes and Packing Label Sub-tab

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Label Size Options | Added a dropdown selector for choosing between custom label sizes (A5, A4, 4"x6" Thermal, 3"x5" Thermal), dynamically re-adjusting inline styles, font sizes, padding and metadata fields. |
| 2 | Packing Label Sub-tab | Added sub-tabs "Address Label" and "Packing Label" to the Address Print section, allowing users to build a custom box items checklist that renders inside the printed label. |
| 3 | scaleAddrPreview Bug Fix | Added safeguards to ensure scale calculations don't go negative or error out when resizing the window while the tab is hidden. |

---

# UPDATE LOG — ver 147
**Serial:** SHJ-147-240726
**Date:** 2026-07-24
**Base:** ver 146 (SHJ-146-110726)

---

## PATCH_v147 — A5 Address Label Printer and Market Rate Chart Tabs

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Address Print Tab | Added a new A5 shipping label generator with a live scaling preview, editable sender/receiver/meta fields, and a print window pop-up handler. |
| 2 | Market Rate Chart Tab | Added a dynamic rate calculator displaying standard profile pricing with manufacturing and anodizing process fees computed from a single editable raw aluminium ingot price. |
| 3 | Horizontal Tab Scroll | Optimized the top app-switcher navigation menu to allow smooth horizontal scrolling on mobile screens while preserving styling on desktop. |

---

# UPDATE LOG — ver 146
**Serial:** SHJ-146-110726
**Date:** 2026-07-11
**Base:** ver 145 (SHJ-145-260626)

---

## PATCH_v146 — Add Product Button, Dropdown Optimization & Real-Time Focus Retaining Autocomplete

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Extra Add Product Button | Added a new, prominent "+ Add Product" button right next to the "From Product DB" and "Blank Row" buttons below the Line Items table in the Estimate tab. |
| 2 | Dropdown Shows Only Item Name | Cleaned autocomplete datalist to only display item/product names, completely removing the product code prefix, suffix, and labels. |
| 3 | Real-Time Input Autocomplete | Hooked description field's `oninput` handler to instantly check against the Product DB and fill the rate and set quantity to 1 when selected from dropdown or fully typed, eliminating the need to blur/move focus. |
| 4 | Re-Render Focus & Cursor Preservation | Implemented active element focus and selection text cursor restoration across all dynamic table re-renders, preventing input jumping and stuttering. |

---

# UPDATE LOG — ver 145
**Serial:** SHJ-145-260626
**Date:** 2026-06-26
**Base:** ver 144 (SHJ-144-260626)

---

## PATCH_v145 — Strict Product DB Autocomplete & Auto Default Qty to 1

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Strict Product DB Rule | Restored version 142's strict product/item rules, enforcing that autocomplete suggestions and selections are sourced entirely and strictly from the Product DB. |
| 2 | Auto-Default Qty to 1 | When a product is autocompleted or selected, the row quantity is automatically set to 1 if it is currently blank or 0. This ensures totals show immediately without losing the blank-row default functionality for new items. |
| 3 | Navigation Restore Safeguard | Added automatic restoration of `page-custdb` and `page-proddb` back to the Invoice tab when switching section views, preventing blank page errors. |

---

# UPDATE LOG — ver 144
**Serial:** SHJ-144-260626
**Date:** 2026-06-26
**Base:** ver 143 (SHJ-143-260626)

---

## PATCH_v144 — Add Customer & Product Modals and Price Suggestions

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Add Customer modal dialog | Added a glassmorphic popup modal triggered via `+` next to Customer Name in the Estimate tab to create/save customers directly into the DB and autoselect them. |
| 2 | Add Product modal dialog | Added a popup modal triggered via `+` next to Description in the Estimate tab to register products. Includes auto-formatting of `SHJ-XX-YY` product codes based on Section/MOSFET inputs and reverse-parsing, auto-inserting the item upon saving. |
| 3 | Price History Suggestions | Implemented a transaction price history engine that tracks the last 5 unique transaction rates per product code/description and suggests them on row rate inputs. |

---

# UPDATE LOG — ver 143

## PATCH_v143 — Estimate Blank Quantity & Cust/Prod Database Tabs & Auto Product Code

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Quantity field defaults to blank | Modified `estRenderItems` in `index.html` to default the `Qty` field to blank (empty string) instead of 1 when adding new estimate rows. |
| 2 | Customer and Product Database sub-tabs | Added `Cust DB` and `Product DB` sub-tabs to the `Estimate` section, sharing the existing views from the Invoice & Quotes section dynamically. |
| 3 | Auto Product Code and Parse | Implemented standard product code auto-generation (`SHJ-XX-YY`) and parsing of code elements when entering/clicking the Product DB Code input field. |

---

# UPDATE LOG — ver 142
**Serial:** SHJ-142-250626
**Date:** 2026-06-25
**Base:** ver 141 (SHJ-141-250626)

---

## PATCH_v142 — Print Layout Column Visibility & Colspan Alignment

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Agent Copy Rate Removal | Modified `structureDoc` to physically remove the `Rate` column cells from the table DOM (instead of setting `display: none`) to guarantee it is hidden under all rendering engines, and dynamically adjusted subtotal/total label colspans to keep numerical columns aligned. |
| 2 | Gate Pass Copy Column Removal | Modified `structureDoc` to physically remove both the `Rate` and `Total` column cells from the table DOM (leaving only S.No, Qty, and Item Description), ensuring the columns scale and align perfectly. |

---

# UPDATE LOG — ver 141
**Serial:** SHJ-141-250626
**Date:** 2026-06-25
**Base:** ver 140 (SHJ-140-250626)

---

## PATCH_v141 — Autocomplete and Sync Fixes

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Autocomplete Enter Key Fix | Allowed selecting active trading items by pressing the Enter key on autocomplete suggestions without triggering submission or losing focus. |
| 2 | Sync Input Protection | Prevented background pull sync re-renders from wiping out currently active text input fields (protects active user typing). |
| 3 | Optimize Datalist Performance | Shared the product autocomplete datalist across all estimate rows, eliminating performance lag when rendering many rows. |

---

# UPDATE LOG — ver 140
**Serial:** SHJ-140-250626
**Date:** 2026-06-25
**Base:** ver 139 (SHJ-139-250626)

---

## PATCH_v140 — Agent Records list Privacy & 20-Day Rule Verification

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Hide columns in Agent mode | Added CSS rules to `applyRoleStyles()` to completely hide the `PARTY NAME` and `AMOUNT` columns in the Records tab list when in Agent mode, keeping their details private. |
| 2 | Fix `getAllRecords()` mapping | Updated field extraction in `getAllRecords()` to support both `custName` and `grand` key names from `localStorage` estimates, allowing full customer and amount rendering in Admin mode. |
| 3 | Verified 20-day rule | Inspected and confirmed that the 20-day local storage purge rule is fully active and working in `buildPullData()` on sync operations. |

---

# UPDATE LOG — ver 139
**Serial:** SHJ-139-250626
**Date:** 2026-06-25
**Base:** ver 138 (SHJ-138-250626)

---

## PATCH_v139 — Blank Row Removal & Robust Column Hiding

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Remove Blank Rows completely | Modified `clearBlankRows()` to completely delete any item rows that have no description from the DOM of all A5 print/preview layout copies (Customer, Agent, Gate Pass) and automatically re-index the S.No column sequentially (1, 2, 3...) for the remaining visible rows. |
| 2 | Robust Column Hiding selectors | Simplified `hideCol()` in `structureDoc`, `printOneCopy`, and `pdfAllCopies` to target cell elements across all table rows directly (instead of using `.ea5-tbl thead tr, .ea5-tbl tbody tr`), preventing selector mismatches. |
| 3 | Align COPIES configuration | Updated the `COPIES` array configuration for the Agent copy (`showTotal: true`) to align with the restored total column and adjusted colspan calculations for footer elements. |

---

# UPDATE LOG — ver 138
**Serial:** SHJ-138-250626
**Date:** 2026-06-25
**Base:** ver 137 (SHJ-137-250626)

---

## PATCH_v138 — Agent Copy Total Restored & Table Style Exclusions & Landscape Exports

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Restore Agent Copy Total Column | Restored the `Total` column (Qty × Rate) to the Agent Copy, showing S.No, Qty, Description, Total, and hiding only the `Rate` column, as well as updating its subtext description. |
| 2 | Exclude Print Layout Tables | Excluded `.shj128-doc` and `.ea5-tbl` tables from the general `applyRoleStyles` loop to prevent overriding of column visibility in A5 print preview or exports. |
| 3 | A5 Rotate Center PDF & PRINT | Pre-rendered the landscape canvas with a 90-degree clockwise rotation (making it vertical) and centered it inside the top half of the A4 portrait sheet for PDF/PRINT exports, ensuring identical visual alignments. |

---

# UPDATE LOG — ver 137
**Serial:** SHJ-137-240626
**Date:** 2026-06-24
**Base:** ver 136 (SHJ-136-240626)

---

## PATCH_v137 — 90-Degree Print Rotation & Agent Copy Column Fix

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | 90-Degree A5 Layout Rotation | Rotated the A5 printing and preview formats by 90 degrees clockwise. The A5 page is now oriented as portrait (133mm × 195mm) inside a horizontal wrapper (195mm × 133mm), rendering sideways on the A4 portrait sheet. |
| 2 | Agent Copy Pricing Restored | Restored pricing columns for the Agent Copy: it now hides the `Rate` column but displays the `Total` column, the totals footer (`tfoot`), and the amount in words. |
| 3 | Version stamps unified | All version strings bumped to v137.

---

# UPDATE LOG — ver 136
**Serial:** SHJ-136-240626
**Date:** 2026-06-24
**Base:** ver 135 (SHJ-135-240626)

---

## PATCH_v136 — Price-less Agent Copy & Single A5 Layout

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Agent Copy No Price | Modified Agent Copy to hide both `Rate` and `Total` columns, footers (`tfoot`), and the amount in words, matching the Gate Pass copy style (zero price information shown). |
| 2 | Single A5 Sheet Split | Changed the A5 printing/PDF generation layout to print only one copy on the top half of the page, leaving the bottom half of the sheet blank. |
| 3 | Version stamps unified | All version strings bumped to v136.

---

# UPDATE LOG — ver 135
**Serial:** SHJ-135-240626
**Date:** 2026-06-24
**Base:** ver 134 (SHJ-134-240626)

---

## PATCH_v135 — Copy Indicator Labels & Column Alignment Fixes

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Copy Indicator Labels | Added small copy indicator text ("CUSTOMER COPY", "AGENT COPY", "GATE PASS COPY") at the top right of each A5 document box for both preview and export. |
| 2 | Table Colspan Alignment | Resolved the layout engine column mismatch (blank right column) in Agent and Gate Pass copies by dynamically adjusting the `colspan` of notes row and `tfoot` cells based on the number of hidden columns. |
| 3 | Version stamps unified | All version strings bumped to v135.

---

# UPDATE LOG — ver 134
**Serial:** SHJ-134-240626
**Date:** 2026-06-24
**Base:** ver 133 (SHJ-133-240626)

---

## PATCH_v134 — PDF Auto-Open & Copy Columns Formatting Fixes

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | PDF Auto-Opening | Modified PDF export functions (`estExportPDF`, `shj128PDF`, `pdfAllCopies`) to automatically open the generated PDF file in a new browser tab/viewer after download using `window.open(pdf.output('bloburl'), '_blank')`. |
| 2 | Robust Copy Column Hiding | Standardized `pdfAllCopies` and `printOneCopy` column hiding logic with the `hideCol` helper function. Hides the 4th column (`Rate`) for Agent Copy, and both the 4th (`Rate`) and 5th (`Total`) columns along with footers for Gate Pass copy. |
| 3 | Version stamps unified | All version strings bumped to v134.

---

# UPDATE LOG — ver 133
**Serial:** SHJ-133-240626
**Date:** 2026-06-24
**Base:** ver 132 (SHJ-132-240626)

---

## PATCH_v133 — Local Storage & Pull Null-Safety Fixes

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Robust lsGet wrapper | Modified `lsGet` to ensure that it never returns `null` or `undefined` when a fallback value is provided (preventing `TypeError` on `.forEach` calls if `null` is saved in `localStorage`). |
| 2 | Robust pullFromSheet assignments | Coerced `products`, `estimates`, and `purgeKeys` variables to always default to `[]` in `pullFromSheet` to prevent errors from empty/null API responses. |
| 3 | Version stamps unified | All version strings bumped to v133.

---

# UPDATE LOG — ver 132
**Serial:** SHJ-132-240626
**Date:** 2026-06-24
**Base:** ver 131 (SHJ-131-240626)

---

## PATCH_v132 — Sync Robustness, Error Logging & Service Worker Safeguards

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Service Worker Bypass List | Added `googleusercontent.com` and `action=` parameters to Service Worker bypass condition to prevent caching or intercepting sync traffic. |
| 2 | Service Worker reg.update() | Added `reg.update()` to service worker registration to force-check and apply SW code changes immediately. |
| 3 | Detailed Sync Error Reporting | Modified `pullFromSheet` and `setStatus` to capture, log, and display the exact error message (e.g. JSON parsing, HTTP errors) on the status dot tooltip. |
| 4 | Version stamps unified | All version strings bumped to v132.

---

# UPDATE LOG — ver 131
**Serial:** SHJ-131-240626
**Date:** 2026-06-24
**Base:** ver 130 (SHJ-130-240626)

---

## PATCH_v131 — Service Worker redirect bypass for sync

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Exclude Apps Script Redirect from SW | Added `script.googleusercontent.com` to the Service Worker's bypass list so GET redirects work over network without triggering offline fallback error. |
| 2 | Version stamps unified | All version strings bumped to v131. |

---

# UPDATE LOG — ver 130
**Serial:** SHJ-130-240626
**Date:** 2026-06-24
**Base:** ver 129 (SHJ-129)

---

## PATCH_v130 — CORS preflight & redirect fixes for estimate sync

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | PUSH_ESTIMATE CORS preflight fix | Changed Content-Type from `application/json` to `text/plain` and added `redirect: 'follow'` to prevent OPTIONS preflight blocks on Google Apps Script Web App. |
| 2 | PULL_DATA GET redirect & cache fix | Appended cache-buster `&v=` timestamp parameter and added `redirect: 'follow'` to ensure GET request follows Apps Script redirects correctly on all devices. |
| 3 | Version stamps unified | Title, build metadata, SW cache (`shreeji-v130`), and PIN screen updated to `v130` (SHJ-130-240626). |

---

# UPDATE LOG — ver 129
**Serial:** SHJ-129-120626
**Date:** 2026-06-12
**Base:** ver 128 (SHJ-128)

---

## RELEASE_v129 — version bump to push exe auto-update

No functional change. v128 was uploaded to GitHub correctly (verified complete, ends with `</html>`), but the desktop exe reported "v127 is latest" — raw.githubusercontent.com caches the file ~5 minutes, so the exe checked a stale copy. v129 gives a clean newer marker for the updater. Pairs with **product.gs v2** on the Google Sheet side (unified actions, serial numbers, date+time stamps, ARCHIVE sheet).

---

# UPDATE LOG — ver 128
**Serial:** SHJ-128-120626
**Date:** 2026-06-12
**Base:** ver 127 (SHJ-127) — *note: a v127 entry was never written to this log; v127 existed only in index.html*

---

## PATCH_v128 — ThermalSync A5 Print System + file-corruption repair

### 0. CRITICAL FIX — file truncation since v123
Every `index.html` uploaded to GitHub from v123 through v127 was **cut off mid-file**: it ended inside the PATCH v116 comment with an unclosed `<script>` and **no `</body></html>`**. (Last intact upload was v121.) The dangling dead fragment has been removed and the document is properly closed again. Nothing functional was lost — the truncated PATCH v116 print UI had already been replaced by v124, and is now replaced again by v128.

### 1. NEW — A5 print layout engine
| Item | Spec |
|------|------|
| Sheet | A4 portrait 210 × 297 mm, `@page` margin 0 |
| Copies | **2 identical A5-landscape copies** per sheet (cut line dashed) |
| Master box | **195 mm × 133 mm, 2 px solid black border**, drawn first — everything fits inside |
| Strips | 20 mm header · 15 mm party detail · product area (auto-fit) · 15 mm footer |
| Auto-fit | product table font shrinks (9.5 → 6 px) until no overflow / no hidden text |
| Removed | "for Shreeji Industries / Authorised Signatory" — **gone completely** from estimate |
| Optional | `Received By | Signature | Date` row — only when checkbox ticked |

### 2. CHANGE — PRINT tab UI
Preview on top (largest area) → **☑ Add Signature Section** → counters **Customer Copy / Agent Copy / Gate Pass** (blank = 0, negatives blocked, max 99) → centered **PDF | JPG | PRINT ALL** buttons. Preview updates live as quantities change (shows the first copy type with a count, with its column rules). Copy column rules kept from v124: Customer = Rate+Qty+Total · Agent = Qty+Total · Gate Pass = Qty only.

Counts → sheets: N copies of a type = ceil(N/2) full sheets (each sheet always carries 2 identical documents). All counters 0 → one default sheet of 2 customer copies.

### 3. UNIFY — PDF = JPG = PRINT
All three exports render from the **same HTML, same CSS, same mm dimensions** (single layout engine; no separate PDF template). PDF: html2canvas → jsPDF A4 portrait, one page per sheet. JPG: one file per sheet. Print: synchronous popup (user-gesture preserved — v115 lesson).

### 4. RETIRED
`#shj-print-panel-v101`, `#shj-print-setup`, `#shj-copy-panel-v124`, `#shj-sticky-bar-v124` — hidden by CSS and removed on sight (they produced the old, non-matching formats).

### Version stamps (all 4 verified)
`<title>` v128 · `shj-build` v128|SHJ-128-120626|2026-06-12 · SW cache `shreeji-v128` · PIN footer S/N SHJ-128-120626

---

# UPDATE LOG — ver 126
**Serial:** SHJ-126-110626
**Date:** 2026-06-11
**Base:** ver 125 (SHJ-125)

---

## PATCH_v126 — PDF ALL fix + unified product.gs

### 1. FIX — "PDF libraries not loaded." on 📄 PDF ALL

**Root cause:** index.html loaded html2canvas + html2pdf via script tags, but **jsPDF was never loaded**. `pdfAllCopies()` requires `window.jspdf` → it always alerted "PDF libraries not loaded."

**Fixes:**
| # | Fix | Detail |
|---|-----|--------|
| 1 | Static script tag added | `jspdf/2.5.1/jspdf.umd.min.js` now loads at startup (next to html2canvas) |
| 2 | Lazy-load fallback | `shjLoadPdfLibs()` — if libs are still missing when PDF ALL is clicked, they're loaded on demand and the export retries automatically. Alert only shows if the CDN truly can't be reached (offline). |

### 2. FIX — product.gs not working (DEEP CHECK)

**Root cause:** the app calls the web app from TWO modules with DIFFERENT expectations:
| Module | Actions used | Expected reply key |
|--------|--------------|--------------------|
| Product DB tab | GET_PRODUCTS, SAVE_PRODUCT, DELETE_PRODUCT, SAVE_ESTIMATE | `data` |
| Estimate auto-sync (PATCH_v107) | PULL_DATA, PUSH_ESTIMATE | `products` / `estimates` / `purgeKeys` |

- Old **product.gs v1** answered GET_PRODUCTS with key `products` → Product DB tab showed "reply looks wrong" and Pull failed.
- Old **Products-Code.gs (v125)** did not know PUSH_ESTIMATE / PULL_DATA → estimate auto-sync silently failed; estimates never pulled back to other devices.

**Fix: NEW unified `product.gs` v2 (Serial SHJ-126-110626)** — replaces BOTH old files:
| # | Change | Detail |
|---|--------|--------|
| 1 | All actions supported | PULL_DATA, GET_PRODUCTS, GET_ESTIMATES, SAVE/DELETE/SYNC_PRODUCT(S), SAVE/PUSH/DELETE/SYNC_ESTIMATE(S) |
| 2 | Dual reply keys | GET replies carry BOTH `data` and `products`/`estimates` → both app modules work |
| 3 | One estimate handler | SAVE_ESTIMATE and PUSH_ESTIMATE share one upsert (dedup by estNo) — payload shapes of both modules accepted |
| 4 | Sheet header upgrade | Existing v125 ESTIMATES sheet keeps its 14 columns; `purgeDate` + `data` (full JSON) are auto-appended — no data loss |
| 5 | 20-day purge kept | 30-min cron: purge old estimates + dedup PRODUCTS/ESTIMATES. Old rows without purgeDate fall back to date+20 |
| 6 | Serial in replies | Every reply carries `serial: SHJ-126-110626` so you can verify which version is deployed |

**Deploy:** paste `product.gs` into the Apps Script of the Products sheet (delete ALL old code) → Save → Deploy → Manage deployments → ✏ → New version → Deploy. Do NOT create a new deployment (URL must stay the same).

### 3. Version stamps synced
title `v126 PWA` · meta `shj-build v126|SHJ-126-110626|2026-06-11` · SW cache `shreeji-v126` · footer S/N `SHJ-126-110626`

---

# UPDATE LOG — ver 125
**Serial:** SHJ-125
**Date:** 2026-06-10
**Base:** ver 124 (SHJ-124)

---

## PATCH_v125 — PDF ALL button (all copies in one PDF)

### Change
Added **📄 PDF ALL** button left of PRINT ALL on the Print tab.

Clicking PDF ALL combines all selected copies (Customer Copy + Agent Copy + Gate Pass) into **one PDF file** and downloads it as `[EstNo]-ALL.pdf`.

Each copy respects the same column rules as print: Customer = Rate+Qty+Total, Agent = Qty+Total, Gate Pass = Qty only. Signature section included if checkbox is ticked.

---

# UPDATE LOG — ver 124
**Serial:** SHJ-124
**Date:** 2026-06-10
**Base:** ver 123 (SHJ-123)

---

## PATCH_v124 — Print Tab UI Redesign v2 + Sticky Bottom Toolbar

### Changes

| # | Change | Detail |
|---|--------|--------|
| 1 | Preview first | Print preview (`#est-doc`) shown at top, full-width, before copy controls |
| 2 | Copy defaults = 0 | Customer Copy, Agent Copy, Gate Pass all default to 0; blank auto-corrects to 0 |
| 3 | Renamed Packing → Gate Pass | `id:'gatepass'`, label `🏷 Gate Pass` |
| 4 | Single PRINT ALL button | Right-aligned, removed old 3-button row (PRINT ALL COPIES / PDF / JPG) |
| 5 | Sticky bottom toolbar | Fixed bar on all tabs: ✏ Edit · 🖨 Print · 🖼 JPG · 📄 PDF · 💾 Save |
| 6 | Version stamps synced | title, shj-build meta, SW cache (shreeji-v124), footer S/N all updated |

### Result
Print tab layout: preview on top → copy count controls below → right-aligned Print All button.
Sticky bar always visible at bottom on all tabs (mobile + desktop).

---

# UPDATE LOG — ver 123
**Serial:** SHJ-123
**Date:** 2026-06-08
**Base:** ver 121 (SHJ-121)

---

## PATCH_v123 — Fix: ⚡ Grid Entry Tab + ↑ Push to Sheet Button

### Problem
PATCH_v104 (already in the file) was rebuilding `est-nav` at runtime via JavaScript,
destroying the Grid Entry tab added in v121. It also mapped `grid → 'est'` (wrong),
so clicking Grid Entry opened the New Estimate form instead.

The "↑ Push to Sheet" button was unreachable because the RECORDS tab shows
`est-page-all` (PATCH_v103 combined view), not `est-page-list` where the button lived.

### Fixes Applied to PATCH_v104

| Fix | Detail |
|-----|--------|
| Added `⚡ Grid` to `buildNav()` | 5th tab now rendered at runtime |
| Added `'grid'` to `setActive()` | Tab highlights correctly when active |
| Added `grid` case in `shjTab()` | Shows `est-page-grid`, calls `grdInit()` |
| Fixed `estGo` map | `grid:'g