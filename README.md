# Royal Construction

Website for Royal Construction, a building company. It is a scrollable 3D street showing a house, flats, a school, a hospital, a renovation and an interiors studio, in English and Hindi.

## Run it

The whole site is one file, `index.html`, with no build step.

    python3 -m http.server 8000

Then open http://localhost:8000. An internet connection is needed: Three.js 0.158.0 and Lenis 1.1.13 load from jsDelivr, and the fonts (Syne, Anek Latin, Anek Devanagari) load from Google Fonts.

## Put it online

Upload `index.html` to any static host. On GitHub Pages: Settings > Pages > Deploy from a branch > `main`, `/ (root)`.

## Enquiry form

Enquiries are emailed through [FormSubmit](https://formsubmit.co), and visitors can also open a prefilled WhatsApp message. To change where they go, edit `WA` and `MAIL` in `index.html`, along with the matching `tel:`, `wa.me` and `mailto:` links.

After the site goes live, send one test enquiry and approve the confirmation email from FormSubmit. Emails are not delivered until that is done.

## Before launch

The projects and cities in "Featured projects" are samples. Replace them with real work.
