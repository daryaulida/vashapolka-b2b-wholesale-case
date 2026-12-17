# Vasha Polka — B2B Wholesale Portal on 1C-Bitrix

**Case study.** A B2B upgrade for an online store of furniture hardware in Belarus: wholesale prices from 1C, a new customer cabinet, quick ordering, several baskets, admin analytics, SEO and Yandex Direct.

**Live site:** [vashapolka.by](https://vashapolka.by/) · **Stack:** 1C-Bitrix · Aspro Max · PHP · JavaScript · 1C exchange · **Period:** autumn 2026

![Vasha Polka — B2B wholesale portal](images/00-cover.jpg)

> This repository is a case study only. The source code belongs to the client and is not published. Screenshots were taken as a test wholesale customer, and personal data is replaced with placeholders.

## The client and the task

Vasha Polka sells furniture hardware, with more than 4,500 products in the catalog. The goal was to add a full wholesale (B2B) mode to the retail store: a wholesale customer logs in, sees their own prices and orders large lists quickly, while retail customers keep the familiar store.

## What I did

### 1. Wholesale prices synced from 1C
![Wholesale price](images/01-wholesale-price.jpg)
- Wholesale price tiers come from 1C and are assigned to each customer.
- The product card shows the customer's price with the «Профессионал» label, the crossed-out retail price and the discount.
- Fixed the 1C price import: wholesale price types were sent twice, in USD and BYN. The USD rate is taken from the National Bank of Belarus every 6 hours.

### 2. Catalog with the customer's prices
![Catalog](images/02-catalog.jpg)
The whole catalog, search and filters show the logged-in customer's prices, not retail.

### 3. New customer cabinet
![Customer cabinet](images/03-cabinet.jpg)
- Dashboard with orders, «Покупали ранее» (bought before), the personal price list and company details.
- Saved delivery addresses; 154 addresses were migrated from the old system.

### 4. Quick order
![Quick order](images/04-quick-order.jpg)
A customer pastes a list or uploads an Excel, Word or TXT file, or uses their price list, and gets a filled basket in one step.

### 5. Several baskets
![Baskets](images/05-basket.jpg)
- Up to 5 baskets at once, for example one per project or per client.
- Export to Excel and PDF, «Поделиться корзиной» share link.
- Progress bar to free delivery.
- Checkout for companies, with «Доставка транспортом компании» for wholesale customers.

### 6. SEO landing pages
![SEO landing](images/06-seo-landing.jpg)
- SEO audit of the store.
- Landing pages for popular searches: handles 96 / 128 / 160 / 192 / 320 mm, Boyard, railing handles.
- Meta title and description templates for 108 catalog sections.

### 7. Mobile
![Mobile](images/07-mobile-showcase.jpg)
Cabinet, catalog and basket are adapted for phones.

### 8. Behind the scenes
![Admin, 1C, SEO, ads](images/08-admin-1c-seo-ads.jpg)
- **Wholesale requests** in the admin panel: one-click approval, assigned managers, e-mail notifications, change history.
- **Analytics** retail vs wholesale with Excel export.
- **reCAPTCHA** on forms.
- **Yandex Direct:** launch plan and 4 campaigns (search in Grodno, Minsk, Brest + a product campaign).

## Result

- Wholesale mode was launched on the live site on 23 November 2026.
- Wholesale customers get their prices, cabinet, quick order and baskets in self-service.
- Managers see and approve wholesale requests in one place.

## Skills

`1C-Bitrix` `Aspro Max` `PHP` `JavaScript` `1C integration` `B2B e-commerce` `SEO` `Yandex Direct`

---

Made by [Daria Ulida](https://github.com/daryaulida) · [Otido](https://otido.dev) — websites, SEO and automation.
