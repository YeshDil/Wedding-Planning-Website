# PROJECT_CONTEXT.md — Ceylon Vows (Sri Lankan Wedding Planning Directory)

## 1. Architecture & Model
- **Stack:** Pure Multi-Page Static HTML5, CSS3, Vanilla JavaScript, and Tailwind CSS (CDN) — zero Node.js required, ready for instant static hosting or Cloudflare Pages.
- **Business Model:** **0% Commission Directory** — couples connect directly with Sri Lankan venues and vendors via official UTM-tracked websites and one-click inquiry templates.
- **Languages:** Bilingual **English (`EN`)** and **Sinhala (`සිං`)** switcher in the header, persisted in `localStorage`.

## 2. Categories & Scaling Targets
1. **Venues (8 Priority Districts — 500 per district = 4,000 Total Target):**
   - Priority Districts: **Galle**, **Kalutara**, **Colombo**, **Matara**, **Kandy**, **Kegalle**, **Gampaha**, **Ratnapura** (plus full 25-district support).
   - 3-Tier Budget System: **Best**, **Normal Budget**, **Low Budget**.
2. **Photographers & Bridal Salons:**
   - Organized with **Best**, **Normal Budget**, and **Low Budget** tiers.
3. **Decorators:**
   - 3 tiers (**Best**, **Normal Budget**, **Low Budget**), structured to scale up to **15 per district across all 25 Sri Lankan districts**.
4. **Event Planners:**
   - Structured to scale up to **50 across Sri Lanka**.
5. **Honeymoon Destinations:**
   - Structured to scale up to **200 across Sri Lanka**, ordered from Luxury starting with **Jetwing Vil Uyana** down to Mid-Range and Budget options with direct official booking links.

## 3. Photo & Visual Rules
- **Zero Photos on Low Budget:** `Low Budget` tier listings do **not** display or attach individual photos; they render clean, fast-loading text cards with tier badge, district, verification status, and action controls.
- **Unique Photos Elsewhere:** Distinct, non-duplicated photos are assigned to main pages, flagship venues, photographers, and decorators. Neutral category placeholders (`assets/images/placeholders/*.svg`) are used when a non-Low-Budget listing awaits its own official photo.

## 4. Real Data Integrity & Performance
- **Zero Fake Data:** Never invent prices, capacities, phone numbers, or URLs. Unconfirmed pricing displays `"Contact for quote"` / `"මිල විමසන්න"` or `"Estimated"`.
- **Outbound Tracking:** Official links append `utm_source=ceylonvows&utm_medium=directory&utm_campaign=...` and open in a new tab.
- **Conversion Tools:** One-click **"Copy Inquiry Template"** (in English or Sinhala) and **"Claim / Update This Listing"** modal on every card.
- **Performance:** Pagination / **"Load More"** rendering keeps large district datasets fast and responsive.
