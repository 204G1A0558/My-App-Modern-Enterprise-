# Enterprise Management (Modern UI)

A modern, dynamic, and user-friendly web application for managing enterprises, agencies, products, and invoices. 

## Features
- Modern UI with animated backgrounds
- Agency selection and product browsing
- Add products to cart (per agency)
- Invoice/bill generation and PDF download
- Responsive and visually appealing design

## Structure
- `index.html` — Welcome/landing page
- `agencies.html` — List of agencies and navigation
- `agency.html` — Dynamic agency page (products, add to cart)
- `bill.html` — Invoice/bill summary and PDF download
- `styles.css` — Modern CSS for all pages

## Running the App
1. Place your agency/company product images in this folder (see `agency.html` for file names).
2. Run a local server in this directory:
   ```
   python -m http.server 8000
   ```
3. Open [http://localhost:8000/index.html](http://localhost:8000/index.html) in your browser.

## Customization
- Edit `agency.html` to add more agencies or products.
- Edit `styles.css` for branding/colors.

---

**All navigation, UI, and billing logic is fully client-side and requires no backend.**
