Smart Café Menu & Loyalty System (`smart_cafe`)

A full-stack, QR-based smart café menu, order management, and automated SMS customer retention platform built with **React**, **Vite**, **Cloudflare Pages Functions**, **Cloudflare D1**, and **SMSEthiopia**.

## Key Features

- **Table-Specific QR Ordering (`/api/scan`):** Each table (`1–10+`) has a unique secret QR link that binds a signed session cookie so orders are automatically tagged with the exact table number.
- **Bilingual Customer Menu (`/`):** Fast, mobile-first menu interface supporting **Amharic** and **English** with cart management and instant order submission.
- **Staff Order Dashboard (`/staff`):** Real-time order queue for kitchen, baristas, and cashiers to track and update order statuses.
- **Owner & Table Management (`/admin`):** PIN-protected dashboard to generate/manage tables (`1–10+`), toggle table availability, copy or regenerate table QR links, and test SMS delivery.
- **Automated Loyalty & Comeback SMS:**
  - Customers who meet the minimum spend threshold (`300 ETB`) receive an instant on-screen **15% discount promo code** valid for **6 days** (capped at 2 codes per customer lifetime, with a 10-day cooldown).
  - Unused codes automatically trigger a concise, single-segment (<70 character) **Amharic SMS reminder** on **Day 4** via the SMSEthiopia API.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend / API:** Cloudflare Pages Functions (`functions/api/[[route]].ts`)
- **Database:** Cloudflare D1 (SQLite at the edge)
- **SMS Gateway:** SMSEthiopia REST API (`https://smsethiopia.com/api/sms/send`)
