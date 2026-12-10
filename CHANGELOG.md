# Changelog

All notable changes to Pincode Checker, newest first.

---

## v1.8 - No repeated columns

**Date:** 10-12-2026

- The downloaded Excel no longer repeats data. The corrected pincode and the 10-digit phone now replace the original POST CODE and PHONE columns in place, so Pincode (Clean) and Phone (Clean) are no longer added.
- "Replace the original pincode column" and "Replace the original phone column" are now ticked by default. Untick either one to keep the original and get the (Clean) column next to it, as before.
- Added the Phone Status column to the same output, and the "No Pincode" sheet follows the same rule.
- README updated with the phone cleaning rules and the new column behaviour.

Files Changed: index.html, README.md, CHANGELOG.md

---

## v1.7 - Phone numbers standardised to 10 digits

**Date:** 10-12-2026

- New Phone column picker in step 2. The phone column is found automatically (by header name like phone, mobile, contact or WhatsApp, else the column with the most valid numbers). Choose "None" to skip.
- Country code and prefixes are stripped so every number is 10 digits: +91, 91, 0091, 091 and a leading 0. Spaces, hyphens, brackets and prefixes like "p:" (Meta lead exports) are removed too. Numbers stored as numbers, text or scientific notation also work.
- The country code is only removed when exactly 10 digits remain, so a real number that starts with 91 (like 9198765432) is never cut.
- When a cell holds several numbers (separated by / , ; or a new line), the first valid one is used and flagged.
- Two columns are added to the download: Phone (Clean) and Phone Status (OK, Standardised, Multiple numbers first used, Invalid number, Check does not start with 6-9, No phone number). Leads on the No Pincode sheet get them as well.
- New option "Replace the original phone column", off by default. The result preview shows Phone, Phone (Clean) and Phone Status, and the step 2 summary counts how many numbers will be standardised.

Files Changed: index.html, README.md, CHANGELOG.md

---

## v1.6 - Local places built in

**Date:** 09-12-2026

- Lucknow, Barabanki, Sandila and Itaunja (all Uttar Pradesh) are added to the Serviceable cities list once, on first load after this update.
- These four match the postal district, block or any post office name, even with "Also match block and area names" off. Sandila (district Hardoi) and Itaunja (block of Lucknow / Barabanki) are now caught.
- Other cities behave as before. Chips for these four show a hover note, and the flag is kept in Export and Import.

Files Changed: index.html, README.md, CHANGELOG.md

---

## v1.5 - Import serviceable cities from Excel or CSV

**Date:** 09-12-2026

- The Serviceable cities Import button now takes .xlsx, .xls, .csv, .tsv and .txt files as well as the saved .json list.
- A file of pincodes works: each pincode is looked up and its city (district) and state are added to the list. Repeated pincodes are looked up once.
- A file with a City (or District) column, and an optional State column, adds those cities directly. A plain one-column list of city names also works.
- Cities already on the list are not added twice. A toast reports how many cities were added and how many pincodes were not found or failed.

Files Changed: index.html, README.md, CHANGELOG.md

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
