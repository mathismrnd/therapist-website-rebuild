# Therapist website rebuild: from an outdated site to a practice that brings in patients and training clients

![Status](https://img.shields.io/badge/status-live-brightgreen) ![Platform](https://img.shields.io/badge/platform-Wix-blue) ![Focus](https://img.shields.io/badge/focus-SEO%20%7C%20UX%20%7C%20content-blueviolet) ![AI](https://img.shields.io/badge/AI-Claude%20(site%20structure)-orange)

## At a glance

| | |
|---|---|
| **Client** | A clinical nurse and therapist in independent practice in Paris (a friend, as a client project) |
| **Problem** | Her website was a single outdated page: it could take bookings, but did not explain what she offers, was hard to find on Google and gave organisations no way to buy a training. |
| **Solution** | A full rebuild on Wix: from one page to a structured multi-page site, a complete SEO overhaul, two clear paths (patients and organisations), plus the tools behind them: an automated patient follow-up and a structured training offer. |
| **Outcome** | A live site with one job per visitor: patients learn about her approach and book online, organisations find a training offer they can buy and send a qualified request. |
| **My role** | Solo, with the client as decision-maker: audit, information architecture, copywriting, SEO, build on Wix, patient follow-up tool, training offer design. |
| **Timeline** | Several days spread over review rounds with the client (progress, brand image, what to put forward), plus one afternoon for the follow-up tool. |
| **Live site** | [garance-gribe-sexologue.com](https://www.garance-gribe-sexologue.com/) |

## The problem

An independent therapist gets most new clients from two sources: patients searching Google for a specialist near them, and organisations (hospitals, companies, schools, local authorities) looking for someone to train their teams. The old site served neither well.

**What it cost:** low visibility on local searches, little to convince a hesitant patient to book, and training requests that arrived by word of mouth only, with no clear formats, prices or process.

**Why a rebuild rather than a touch-up:** the problem was the structure, not the design. The site needed to be rethought around who visits it and what each visitor needs to decide.

## The solution

I started from the two audiences and the decision each one has to make, then rebuilt the site around them.

**Key features:**

- **Two distinct journeys**: a patient path (consultations, approach, background, FAQ, online booking) and an organisation path ("Train your teams"), each with its own call to action in the header.
- **Online booking**: patients book in-person or video sessions directly through her booking platform, with opening days and access details stated upfront.
- **A training offer organisations can buy**: four audience pages (health and social care, companies and works councils, education, associations and local authorities), standard formats from a 3-hour workshop to a 2-day course, starting prices, delivery modes, group sizes, deliverables and a downloadable PDF catalogue.
- **Qualified inbound requests**: a 3-step process (describe the need, receive a proposal and quote, run the session) and a short form that captures organisation, audience and need, with a reply committed within 48 working hours.
- **Trust signals**: credentials and partner institutions surfaced on the home page, a dedicated "About" page and a FAQ that answers the questions patients hesitate to ask.
- **Complete SEO overhaul**: keyword-led page titles and meta descriptions, one search intent per page, local SEO (Paris, arrondissement, metro station), a clean URL structure, an XML sitemap and FAQ content written around real search queries.
- **Automated patient follow-up**: bookings from the booking platform feed a Google Sheet, and Google Apps Script automates the follow-up, so she keeps track of her patients without manual data entry. Built in one afternoon.
- **Training programme design**: I also structured the training offer itself (formats, audiences, process, deliverables), so that what the site promises is backed by an actual service.

**Key trade-offs:**

- **Wix over a custom-coded site**: the client must be able to edit her own pages without me. Autonomy and low maintenance mattered more than technical flexibility.
- **An existing booking platform over a custom booking tool**: patients already trust it, it handles reminders and availability, and it costs nothing to integrate.
- **Published starting prices for training**: it filters out requests that would never convert and shortens the sales cycle, at the cost of some flexibility in negotiation.
- **Short review rounds with the client**: several back-and-forths to validate progress, brand image and what she wanted to put forward. Slower than building alone, but the site reflects her practice and she owns it.
- **AI as a sparring partner, not an author**: I used Claude to challenge the site structure and page hierarchy against search intent. The final copy and choices are mine and the client's.

## Results

| Metric | Before | After | How it was measured |
|---|---|---|---|
| Visitor journeys | One generic path | Two dedicated paths (patients, organisations) | Site structure |
| Training offer online | No structured offer | 4 audience pages, 4 formats with starting prices, PDF catalogue | Live site |
| Site size | 1 page | Home, Consultations, Training (with 4 audience pages), About, FAQ, Contact | Site structure |
| Patient follow-up | Manual | Bookings synced to Google Sheets, follow-up automated with Apps Script | Built and in use |

**Key takeaway:** the biggest gain was not the design but the structure: once each visitor had a clear path and the training offer had formats and prices, the site could do the selling instead of word of mouth alone.

## What this project shows

- **Scoping a fuzzy request**: "my site is old" became a clear brief built around two audiences and their decisions.
- **Turning a service into an offer**: formats, prices, process and deliverables that an organisation can approve internally.
- **Growth and acquisition basics**: SEO, conversion paths and qualified inbound, applied to a small business with no marketing team.
- **Managing a stakeholder**: review rounds to align on brand, priorities and what to highlight, then delivery.
- **Automating the back office**: patient follow-up fed from bookings, built in an afternoon with Sheets and Apps Script.
- **Building for the client's autonomy**: a no-code stack she can run alone, rather than a dependency on me.
- **Using AI with judgment**: Claude to speed up structuring, a human to decide.

---

## Technical details

### Stack

| Layer | Tool | Why this choice |
|---|---|---|
| Website | Wix | Editable by the client, hosting and security included |
| Booking | Third-party practitioner booking platform | Already in place and trusted by patients, availability and reminders handled |
| Patient follow-up | Google Sheets + Google Apps Script | Free, owned by the client, automated from booking data |
| Forms | Wix Forms | Training requests land directly in the client's inbox |
| SEO | Wix SEO settings, XML sitemap | On-page and local SEO without code |
| Structure | Claude | Challenge the page hierarchy against search intent |

### Site map

```mermaid
flowchart TD
    H[Home] --> C[Consultations]
    H --> A[About]
    H --> F[FAQ]
    H --> T[Training]
    H --> K[Contact]
    C --> B[Online booking]
    T --> S1[Health and social care]
    T --> S2[Companies and works councils]
    T --> S3[Education]
    T --> S4[Associations and local authorities]
    T --> R[Training request form]
    T --> P[PDF catalogue]
```

### Data and privacy

- This repository contains no code and no data: a Wix site has no source code to publish, so this README documents the project.
- No patient data is shown or stored here. The patient follow-up tool is described, not published, because it runs on real patient records.
- The client agreed to her site being shown as a portfolio project.

## Limitations and next steps

- [ ] Measure SEO and conversions over time (Search Console, bookings and training requests per traffic source) to know which pages actually bring clients.
- [ ] Add a few articles answering frequent patient questions, to widen the SEO footprint beyond the main pages.

## Author

**Mathis Morand** · Chief of Staff, ops and AI · Paris, France
[LinkedIn](https://www.linkedin.com/in/mathis-morand/) · [morandmathis.pro@gmail.com](mailto:morandmathis.pro@gmail.com) · [More projects](https://github.com/mathismrnd)
