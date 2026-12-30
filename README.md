# WellSpring Pharmacy Website

Interactive UP pharmacy website demonstration.

## Run locally

Extract the ZIP and open index.html in your browser. For a local HTTP server,
open a terminal in the WellSpring-Pharmacy folder and run:

    python3 -m http.server 8000

Then visit http://localhost:8000.

There are no npm dependencies or build steps.

## Files

- index.html: website structure and sample pharmacy credentials
- style.css: responsive design
- app.js: search, stock filtering, paging, details, CSV import/export, local stock management
- assets/: pharmacy photograph and QR image

## Stock manager

Open "Stock manager demo" in the footer to add, edit, remove, import CSV
records or toggle hospital mode. Download the included CSV template from the
manager. Publish after reviewing the draft to update the preview in this browser.
Changes are saved in localStorage on the current browser and are not shared
with other visitors; there is no real backend or authentication.

## Hosting and production

Upload index.html, style.css, app.js and the assets directory to your static web host.
Replace the sample credentials, pharmacist image, address, contact information,
opening hours and inventory with verified real data.

The QR image and poster URL point to the original private demo. Replace
assets/counter-qr.png and the #posterUrl value in index.html with the final public
website URL and its corresponding QR before using a counter poster.

For production, implement secure admin authentication, database-backed inventory
and weekly publication workflows, and verify the current government directive
with your District Drug Inspector. This is a frontend demonstration, not a
certification of regulatory compliance.
