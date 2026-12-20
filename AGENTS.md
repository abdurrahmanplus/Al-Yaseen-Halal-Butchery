# Project Rules

## Image Verification Rule
Only use images from the "All Website Images" folder that match items shown in the DoorDash screenshots. Ignore any unrelated images.
## Project Structure
- `/source-assets/` — Read-only original files. Never modify, rename, or delete anything here.
  - `Logo/` — Reference logo only. Use Nano Banana to generate a cleaner, higher-resolution, refined version which you can put in `/output/` rather than using the raw file directly.
  - `Halal Badge/` — Official Halal certification badges.
  - `All Website Images/` — Approved product and shop photos for the website.
  - `Doordash Product Listing/` — Product names, prices, and descriptions.
  - `Website References/` — Visual layout/design inspiration only (do not copy text/logos).
  - `Working Hours/` — Contains the `.csv` file with official opening hours.
- `/output/` — Put all newly generated website code, images, videos, and scripts here.