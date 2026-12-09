# Naadil — QR menu and WhatsApp ordering for restaurants

**Live:** https://naadil.com

## The problem

A printed menu is out of date the day it is printed. Every price change or sold-out item means a
reprint. Orders arrive by phone and lose their details: which size, which extras, which address.
The restaurant ends up calling the customer back to ask what they meant.

## What I built

A digital menu a restaurant runs itself, with two sides: the dashboard the owner works in, and the
menu the guest sees. Below that, the site that sells it.

### The owner's side

![Naadil owner dashboard](dashboard.png)

- Change a price, hide an item, or mark it sold out and it appears on the menu immediately.
- Delivery zones with fees and minimums, so an order that is too far or too small is caught before
  it is sent.
- A permanent QR code per table and per branch that never changes when the menu does.
- Best-sellers and peak-time reports, exportable to Excel.
- The restaurant's own logo, colours and template, so the menu looks like the restaurant and not
  like a generic product.

### The guest's side

![Naadil digital menu](menu.png)

- Scan the QR code on the table and browse the menu in Arabic or English, each item in both
  languages.
- Offers and bundles, a cart, and a group order where everyone adds from their own phone and one
  order goes out in each person's name.
- No app to download, and the order arrives on the restaurant's WhatsApp as one structured
  message: order number, items, sizes, add-ons, customer name, phone and delivery address.

### The product's own site

![Naadil site](naadil-site.jpg)

The site a restaurant lands on before it signs up: what Naadil does, the demo menu anyone can open
without an account, and the plans.

## How it works

1. The restaurant sends its current menu, in any format: a photo, a PDF, a spreadsheet or text.
2. The menu is built for them, in their branding.
3. They approve, print the QR codes, and start taking orders.

## Stack

Laravel, PHP, MySQL, installable web app (PWA), WhatsApp order handoff.

## About the screenshots

The screenshots are from a demo restaurant with sample data. No real customer names, phone numbers
or orders appear in them.

## Why the source is not here

Naadil is a commercial product I am building and selling. The code stays private. This repo is the
public record of what it does; a walkthrough or a code review can be arranged directly.

## Contact

abraham0azzam@gmail.com · [Behance](https://www.behance.net/abraham-a-design)
