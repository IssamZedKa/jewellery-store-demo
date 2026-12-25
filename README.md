# Lumière Jewellery — Concept Store

**Live demo:** https://issamzedka.github.io/jewellery-store-demo/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Jewellery buyers in the Gulf search by karat, budget and occasion; most store listings ignore that.

## Solution

Concept e-commerce store for gold jewellery in Dubai with SEO collection pages (18K/21K/22K, under 1000 AED, zero making charge), product pages and Arabic descriptions.

## Features

- SEO collection pages by karat and budget
- Individual product pages with specs
- Arabic product descriptions
- Sitemap and robots.txt for indexing

## How it works

1. Buyer searches by karat/budget
2. Lands on matching collection
3. Opens product page and orders

## Tech stack

HTML, CSS, JavaScript, GitHub Pages

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
