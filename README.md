# Pincode Checker

A single-page tool that takes a leads Excel or CSV, cleans every pincode, finds its area, city and state, and marks each lead serviceable or not based on a city list you maintain.

---

## What it is

- One static page (`index.html`) with no backend and no build step.
- Reads `.xlsx`, `.xls` and `.csv` files in the browser. Nothing is uploaded to a server.
- Cleans messy pincodes (spaces, hyphens, text around the number, numbers stored as text).
- Looks up each unique pincode once through the India Post directory (api.postalpincode.in) and caches the answer in the browser.
- Leads with no pincode are left out of the result. They can optionally go to a separate "No Pincode" sheet.
- Opens in dark mode by default. A Light / Dark button in the header switches it, and the choice is remembered in the browser.
- Standardises phone numbers to 10 digits by removing +91, 91, 0091, 091 and a leading 0.
- Gives back one Excel file with the original columns (pincode and phone corrected in place, no repeated columns) plus: Area, City / District, State, Serviceable, Pincode Status and Phone Status.

---

## Public links

- Live site: https://kzpincode.pages.dev/

---

## Folder layout

```
pincode-checker/
├── index.html      # the whole tool (HTML + CSS + JS)
├── README.md
└── CHANGELOG.md
```

---

## Main pages/files

| File | Purpose |
|------|---------|
| `index.html` | The tool. Excel upload, pincode lookup, phone standardising, serviceable cities list, Excel download, quick check for a few pincodes. |
| `README.md` | This file. |
| `CHANGELOG.md` | Version history, newest first. |

---

## Shared files

- None. There are no shared CSS, JS or image files. Everything is inside `index.html`.
- The SheetJS library is loaded from cdnjs (`xlsx@0.18.5`).

---

## Key facts

- "City" means the postal district returned by India Post (for example Noida shows as Gautam Buddha Nagar). The "Also match block and area names" option covers names that are not districts.
- The serviceable cities list and the pincode cache are stored in the browser's local storage. A different browser or device starts empty. Use Export list / Import list to move the cities.
- A pincode is treated as "no pincode" when the cell has no digits at all. A cell with digits that do not form a valid 6-digit pincode is kept and flagged "Check".
- Serviceable values: `Yes`, `No`, `Check` (pincode not found, malformed, or lookup failed).
- The phone column is found automatically (header like phone, mobile, contact, WhatsApp, else the column with the most valid numbers) and can be changed or skipped. Spaces, hyphens, brackets and prefixes like `p:` are removed.
- The country code is removed only when exactly 10 digits remain, so a real number that starts with 91 is never cut. If a cell has several numbers, the first valid one is used and flagged.
- Phone Status values: `OK`, `Standardised`, `Multiple numbers, first used`, `Invalid number`, `Check: does not start with 6-9`, `No phone number`.
- By default the corrected pincode and phone replace the original columns, so nothing is repeated. Untick "Replace the original pincode column" or "Replace the original phone column" to keep the original and add a Pincode (Clean) or Phone (Clean) column next to it.
- Same city names exist in more than one state (Aurangabad, Bilaspur, Hamirpur). Add the state when you type the city, or tick the city from the "Cities found in this file" table, which stores the state automatically.

---

## Deployment

1. Create a Cloudflare Pages project (direct upload or connect a GitHub repo).
2. Set the build command to none and the output directory to the repo root.
3. Deploy. `index.html` is served as the home page.

The page also works when opened from a local file, as long as the computer is online.

---

## Maintenance notes

- Lookups depend on the free api.postalpincode.in service. If lookups fail, use "Retry these". If the service is down for long, the lookup function in `index.html` is the only place to change.
- Districts get renamed (Allahabad / Prayagraj, Faizabad / Ayodhya). If the directory still uses an old name, tick that spelling in the cities table or add it by hand.
- Clearing browser data removes the saved cities and cache. Export the city list now and then.
- Some CSV exports are tab-separated and UTF-16. They open as normal; if one does not, save it as .xlsx from Excel first.

---

## Checklist before each release

- [ ] Upload a sample file and confirm the pincode column is auto-picked
- [ ] Rows with an empty pincode are absent from "All Leads"
- [ ] A pincode with spaces or a hyphen is corrected
- [ ] Phone numbers like +91 98765 43210 and 09876543210 become 9876543210, and the phone column is auto-picked
- [ ] The download has no repeated columns (no Pincode (Clean) or Phone (Clean) next to the originals)
- [ ] Ticking a city updates the Serviceable / Not serviceable counts
- [ ] The downloaded file opens in Excel with all sheets and filters
- [ ] README.md and CHANGELOG.md updated

---

## Tech stack

| Part | Tool |
|------|------|
| Page | Plain HTML, CSS, JavaScript |
| Excel read / write | SheetJS (xlsx 0.18.5) from cdnjs |
| Pincode data | India Post directory via api.postalpincode.in |
| Storage | Browser local storage |
| Hosting | Cloudflare Pages (static) |
