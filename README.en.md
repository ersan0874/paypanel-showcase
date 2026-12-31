<h1 align="center">Central Payment Panel</h1>

<p align="center"><b>Several websites, one bank account — every payment reaches its owning site automatically.</b></p>

![Payments dashboard](assets/dashboard.jpg)

<p align="center"><b>English</b> · <a href="README.md">فارسی</a></p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-live%20%C2%B7%20private%20code-green">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="By Toraj Mohseni" src="https://img.shields.io/badge/by-Toraj%20Mohseni-blue">
</p>

This panel was built for businesses that run several websites while all the money lands in one bank account. Before it, every site claimed every incoming transfer as its own and payments got mixed up. Now each site reserves a unique coded amount from the panel before checkout; when the bank SMS arrives, the panel reads the code in the amount, knows which site owns the money, and forwards the confirmation only to that site.

Built by [Toraj Mohseni](https://torajmohseni.ir) — I design, develop and maintain the panel.

## Table of contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Features](#features)
- [What the admin panel can do](#what-the-admin-panel-can-do)
- [Gallery](#gallery)
- [Architecture and technology](#architecture-and-technology)
- [Status and roadmap](#status-and-roadmap)
- [FAQ](#faq)
- [Why the code is not public](#why-the-code-is-not-public)
- [Order a similar system](#order-a-similar-system)

## The problem

- Several websites, one bank account: an incoming transfer does not say which site it belongs to.
- Each site reads the bank SMS on its own and claims other sites' payments as its own.
- Personal transfers and customer payments mix together; tracking is manual and error-prone.
- If a confirmation never reaches the site, the customer has paid but the order stays unconfirmed.

## How it works

1. **The site reserves a coded amount** — before checkout, the site reserves a unique amount from the panel; the last digits encode the site, and the customer transfers exactly that amount card-to-card.

2. **The bank SMS reaches the panel** — an SMS-reader app on the phone forwards bank deposit messages only to the panel, not to every site.

3. **The panel finds the owner** — the amount code identifies the reservation and its site. Round, personal amounts are never routed to any site.

4. **Confirmation goes to that site only** — the panel forwards the confirmation to the owning site; if the site is briefly unreachable, delivery stays in a retry queue until it lands.

5. **Money is held until details are complete** — a matched payment is not shown as confirmed until the customer submits their information on the site; unclaimed payments wait for manual review.

## Features

| Feature | Benefit |
|---|---|
| Unique coded amount per payment | The amount itself says which site and which order the money belongs to |
| One path for bank SMS | The SMS app connects only to the panel; a new site is added without touching the app |
| Routing only to the owning site | No site ever claims another site's payment |
| Retry queue | If a site is briefly down, the confirmation is not lost and is resent automatically |
| Personal payments separated | Round, uncoded amounts are stored but never sent to any site |
| Local fallback on each site | If the panel is briefly unreachable, the site mints its own coded amount and sales do not stop |
| Secure admin sign-in | Password plus Google Authenticator two-factor code; a fully pasted code is accepted |

## What the admin panel can do

| Admin capability | What it does |
|---|---|
| Per-site dashboard | Payment and reservation stats for each site, separately |
| Payments and reservations list | Every deposit and reserved amount with its status, traceable |
| Resend confirmation | If a confirmation did not reach a site, the admin resends it in one click |
| Re-route a payment | A payment sent the wrong way is manually forwarded to the right site |
| Mark as personal | Personal deposits are separated from customer payments |
| Unclaimed payment review | A payment whose customer never completed their details waits for a manual decision |
| Connected sites management | Sites and their amount codes are managed from the panel |
| Persian RTL interface | Works on phone and desktop, no special training needed |

## Gallery

Screenshots from a full local run with demo data; no real bank data appears in them.

![Payments dashboard with per-site stats](assets/dashboard.jpg)

![Reserved coded amounts](assets/payments.jpg)

![Connected websites](assets/sites.jpg)

![Mobile view](assets/mobile.jpg)

## Architecture and technology

A lightweight Node.js app with zero extra dependencies, an SQLite database and a Persian RTL interface. Deliberately kept simple so it stays up on a small server and costs little to maintain.

```mermaid
flowchart LR
    A[Site 1] -->|Reserve coded amount| P[Central payment panel]
    B[Site 2] -->|Reserve coded amount| P
    C[Customer] -->|Card-to-card exact amount| D[Bank account]
    D -->|Deposit SMS| E[SMS reader app]
    E --> P
    P -->|Confirmation to owner only| A
    P -->|Retry queue| B
```

## Status and roadmap

- ✅ Live and in daily use for several sites since December 2026
- ✅ Reserve, cancel and bank-SMS ingest tested in production; automatic confirmation works
- ✅ An automatic watch checks panel health and stuck payments every two hours
- 🔜 Extending amount coding for more sites
- 🔜 A bank payment gateway alongside card-to-card, once its permits are ready

## FAQ

**Why not a payment gateway?**
For small and new businesses, gateway permits take time. This panel gives automatic confirmation on ordinary card-to-card transfers, with no manual tracking.

**What if the customer transfers the wrong amount?**
An uncoded or mismatched payment goes to no site and waits in the panel for manual review; the money is not lost.

**What if the panel or a site goes down?**
Sites have a local fallback for minting coded amounts, and confirmations stay in the retry queue until delivered.

**How secure is admin access?**
Password plus two-factor code; API endpoints reject requests without a key.

## Why the code is not public

This panel works with real money and a real bank account; its code and data stay private. This page only introduces the system and my role in building it. For the same reason, panel screenshots with real data are not published.

## Order a similar system

If you run several websites or brands and all the money lands in one account, I can build this system for you too, fitted to your own workflow.

Built by [Toraj Mohseni](https://torajmohseni.ir) — to order, message me from my personal site: [torajmohseni.ir](https://torajmohseni.ir)
