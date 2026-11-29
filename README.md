# ShopiQue Prime Store — v1

The v1 storefront of **ShopiQue Prime Store**, a Bangladesh-based store selling premium streaming, music, AI, editing and software subscriptions with instant delivery.

> "Buy Netflix, YouTube Premium, Hoichoi & More – Instant Delivery"

## What the store sells

Prices are as listed on the homepage (`index.html`):

| Product | Price |
| --- | --- |
| Netflix Subscription | ৳350/month |
| Youtube Premium | ৳49/month |
| Youtube Premium (Renewal) | ৳130/month |
| Gemini + 2TB Storage | ৳100/month |
| Capcut Pro | ৳400/month |
| ChatGPT Plus | ৳400/month |
| Hoichoi Premium | ৳130/month |
| Sony Liv Premium | ৳200/month |
| Chorki Premium | ৳160/month |
| Spotify Premium | ৳220 (2 month) |
| Crunchyroll Premium | ৳180/month |
| Windows 10/11 Pro Key | ৳400 (one time) |

## Features (on the homepage)

- **Search** — a search box to find a product by name.
- **Category filters** — All Categories, Streaming, Music, AI, Editing, Software.
- **Product cards** — image, name, price, a "More Details" popup and an **Order now** button that goes to a ZiniPay payment link.
- **How to Order** — a 3-step guide in Bangla: pick a product and click "Order now", fill in name / email / phone / WhatsApp number / product name, then complete payment.
- **Payment options** — bKash, Nagad, Upay and Rocket.
- **Customer reviews** — a reviews section (124 reviews shown on the page) with a WhatsApp review-submission link.
- **Contact** — shopiqueprimestore@gmail.com, 01614661421, and WhatsApp chat.

## Pages

- `index.html` — homepage with the full product grid
- `about.html` — about page
- `netflix.html` — Netflix product page
- `youtube.html` — YouTube Premium product page
- `spotify.html` — Spotify product page
- `hoichoi.html` — Hoichoi product page

Other files in the repo: `logo.png`, `2.png`, `favicon.ico` and `img.css`. (The homepage itself does not link to the product pages above — they are standalone pages in the repository.)

## Tech stack

- HTML pages with inline CSS and JavaScript — no framework, no build step
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- Font Awesome 6.4.0 icons via CDN
- Payments via ZiniPay payment links

## How to run

No build step or server is needed — just open the page in a browser:

1. Clone or download this repository.
2. Open `index.html` in your browser.

An internet connection is needed for the Tailwind and Font Awesome CDNs, the product images and the ZiniPay payment links.
