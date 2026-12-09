# Changelog

All notable changes to Pincode Checker, newest first.

---

## v1.4 - Add pincodes from a file

**Date:** 09-12-2026

- "Check pincodes" tab (renamed from "Check a few pincodes") now has an Add from file button and accepts a dropped file. Works with .xlsx, .xls, .csv, .tsv and .txt.
- The pincode column is found automatically (by header name, else the column with the most valid pincodes). Files with no header, just a list of pincodes, also work.
- Pincodes are cleaned the same way as the main tool, repeated ones are removed, and ones already in the box are not added twice. A toast reports how many were added and skipped.
- Added a Clear button and a live count of pincodes in the box.

Files Changed: index.html, README.md, CHANGELOG.md

---

## v1.3 - Neutral wording

**Date:** 28-11-2026

- Page text, README and changelog now use neutral wording and just say "leads file".
- Added the live link to the README.

Files Changed: index.html, README.md, CHANGELOG.md

---

## v1.2 - Dark by default and favicon

**Date:** 28-11-2026

- Dark mode is now the default on first visit. The Light / Dark button still works and remembers the choice.
- Added a favicon (six pincode boxes on a red square), embedded in the page so no extra file is needed.

Files Changed: index.html, CHANGELOG.md

---

## v1.1 - Compact layout and theme toggle

**Date:** 28-11-2026

- Tighter spacing across the page: smaller header, steps, dropzone, stats and tables.
- Serviceable cities panel reduced to a header row, chips and one input row.
- Pincode column, sheet picker and Look up button now sit on one row; options laid out in a grid.
- Sheet picker hidden when the file has only one sheet.
- Light / Dark mode button in the header. First visit follows the device setting; the choice is remembered.

Files Changed: index.html, CHANGELOG.md

---

## v1.0 - Initial release

**Date:** 28-11-2026

- Upload a leads file (.xlsx, .xls, .csv) and pick the pincode column (auto-detected).
- Pincode cleaning for spaces, hyphens, surrounding text and numbers stored as text.
- Leads with no pincode are excluded from the result, with an option to keep them on a separate "No Pincode" sheet.
- Lookup of area, city (district) and state for each unique pincode, with retry and a browser-side cache.
- Serviceable cities list saved in the browser, with add, remove, export and import.
- "Cities found in this file" table to tick serviceable cities with live counts.
- Download as Excel with All Leads plus optional Serviceable, Not Serviceable and Check Manually sheets.
- Quick check tab for a handful of pincodes.

Files Changed: index.html, README.md, CHANGELOG.md
