# Spine Automotive - Client Asset & Placeholder Checklist

> [!NOTE]
> **Branding Update (Completed)**:
> - **Official Logo**: Configured with `assets/images/spine_automotive_logo_transparent.png` across header brand links, hero badges, footer wordmarks, and JSON-LD schema.
> - **Favicon**: Configured with `assets/images/spine_automotive_favicon_64x64.png`.

---

## 1. Contact Form Free Access Key (Web3Forms)
- **File**: `index.html` (approx. line 954)
- **Current Status**: Configured (`access_key` is populated for form delivery to `spineautomotive2025@gmail.com`).
- **How to rotate or replace if needed**:
  1. Go to [https://web3forms.com/](https://web3forms.com/).
  2. Enter your company email: `spineautomotive2025@gmail.com`.
  3. Click **Create Access Key** and replace the `value="..."` attribute on `<input type="hidden" name="access_key" ...>` in `index.html`.

---

## 2. Phone Number & WhatsApp
- **Current Verified Value**: `+91 9955495538` (and `9955495538`)
- **Files**:
  - `index.html` (Header WhatsApp link, Hero phone, Contact Section, Footer, JSON-LD Schema)
  - `privacy.html` (Section 6: Grievance Officer)
  - `assets/js/main.js` (Fallback contact strings)
- **Format**:
  - Phone link: `<a href="tel:+919955495538">+91 9955495538</a>`
  - WhatsApp link: `<a href="https://wa.me/919955495538?text=...">`
- *If your company phone or direct desk line changes in the future, search for `9955495538` across the files and update.*

---

## 3. Product & Facility Photography (Current Status)
Product Cards 1–3 now use real photographs under `assets/images/Products/*.jpeg`. The Hero CAD schematic card and Custom Chassis card still use vector engineering schematics (`assets/images/schematics/*.svg`):

| Section | Current File | Status / Notes | Target File |
| :--- | :--- | :--- | :--- |
| **Hero Card** | `assets/images/schematics/semi-trailer.svg` | Vector CAD blueprint schematic | `index.html` (Hero section) |
| **Product: Semi-Trailers** | `assets/images/Products/semi-trailer.jpeg` | Real photo configured | `index.html` (Products card 1) |
| **Product: Flatbed** | `assets/images/Products/flatbed-trailer.jpeg` | Real photo configured | `index.html` (Products card 2) |
| **Product: Tipper** | `assets/images/Products/tipper-trailer.jpeg` | Real photo configured | `index.html` (Products card 3) |
| **Product: Custom Chassis** | `assets/images/schematics/custom-chassis.svg` | Schematic (pending real photo) | `index.html` (Products card 4) |

*Tip: When replacing `custom-chassis.svg` in the future, save photos at 16:9 (1280x720 or 1600x900) in `.jpeg` or `.webp` format.*

---

## 4. Quality & Compliance Certifications (ISO / ARAI / ICAT)
- **File**: `index.html` (Quality section, approx. lines 796–834)
- **Current Status**:
  - Raw Material Standards: **Active Protocol** (`status-active`, IS 2062 / E350 & E450 Steel).
  - ISO 9001:2015: **Certified ISO 9001:2015** (`status-active`).
  - AIS / CMVR: **Engineering Compliance** (`status-active`).
- **Optional Future Detail**: You can optionally add your ISO Certification Number, Registrar Name, and Certificate validity period inside the ISO 9001:2015 card note in `index.html`.

---

## 5. Google Maps Exact Location Link
- **File**: `index.html` (Contact section, approx line 515)
- **Current Value**: Embedded Google Map centered on Adityapur Industrial Area Phase-1.
- **How to update with your exact Google Business Profile pin**:
  1. Search your exact shop address or Google Business profile on [Google Maps](https://maps.google.com).
  2. Click **Share** &rarr; **Embed a map**.
  3. Copy the `src="..."` URL from the iframe code and paste it into the `<iframe>` `src` attribute in `index.html`.

---

## 6. Domain Name (Live)
- **Current Live URL**: `https://spineautomotive.in/` (hosted on GitHub Pages via `.github/workflows/deploy.yml`).
- **Configured Across**:
  - `sitemap.xml` (`https://spineautomotive.in/` and `https://spineautomotive.in/privacy.html`)
  - `robots.txt` (`Sitemap: https://spineautomotive.in/sitemap.xml`)
  - `<link rel="canonical">`, Open Graph `og:url`, Twitter `twitter:url`, and JSON-LD schema in `index.html` and `privacy.html`.
