# GlobalTrade Buyer Discovery — Export Buyer Dashboard

A single-file frontend prototype for **export lead discovery, email validation, B2B buyer segmentation, and outreach tracking**, built with HTML, Tailwind CSS (CDN), and vanilla JavaScript.

## Features

- **KPI Overview:** Live counters for Total Prospects, Valid Emails (with invalid leads flagged), AI Classified B2B buyers, and Outreach Sent.
- **Discovery & Narrow-Down Filters:**
  - Instant keyword search across company name, contact name, product category, and email.
  - Filter by **Product Niche** (`Singing Bowls`, `Home Decor`, `Artisan Lamps`, `Wellness & Handicrafts`), **Location** (`Houston, TX`, `Austin, TX`, `Los Angeles, CA`, `New York, NY`), **Discovery Source** (`LinkedIn`, `Google Maps`, `Trade Directory`, `ImportYeti`, `Manual`), and **Buyer Type** (`B2B`, `Individual`).
- **Lead Validation & Duplicate Guard:**
  - Automatically checks email format (`Valid` / `Invalid`) and flags invalid leads so outreach is skipped.
  - Prevents adding duplicate buyers with an existing company name or email address.
- **B2B Export Pitch Composer:**
  - Pre-populates a personalized wholesale export email template for each valid buyer (`Send Pitch` / `Follow-up`) with a simulated `Export_Catalog_&_Pricing_2026.pdf` attachment.
- **Outreach & Validation Log:** Tracks recent additions, blocked invalid emails, and sent pitches to help prevent duplicate outreach.
- **CSV Export:** Downloads the currently filtered buyer list as `export_buyer_leads.csv`.

## Getting Started

No build step or dependencies are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/kafihakaisar-engkaisar/export-buyer-dashboard.git
   cd export-buyer-dashboard
   ```
2. Open `index.html` directly in any modern web browser (internet connection required to load Tailwind CSS and Google Fonts from their CDNs).

## Project Structure

```text
export-buyer-dashboard/
├── index.html   # Complete UI, mock buyer dataset, and client-side dashboard logic
└── README.md    # Project documentation
```

## Notes

- This is a client-side UI prototype backed by in-memory sample data (`buyers` and `logs` in `index.html`). Added leads and outreach statuses reset on page refresh, and email sending is simulated in the browser.
