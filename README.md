# Matjar

The PHP system behind my clothing stores. One admin panel and one codebase, with a separate front end for each store: its own products, colours, sizes, orders and shipping.

One of the stores running on it: [PARES A&Z](https://pares-a-z.com).

## The admin panel

- Dashboard. Orders, revenue, products and subscribers at a glance, with the best sellers and the latest orders.
- Orders. Filter by status, payment and governorate, open one to see the customer, the items with size, colour and quantity, the shipping and the total, and print it.
- Products. Sizes, colours and a colour x size stock matrix, several images with a primary one, price before and after the discount, and offers.
- Categories, customers and reviews. Each with its own list, and customers export to CSV.
- Shipping per governorate. One price for each governorate, set in the settings.
- Facebook pixel and Conversions API. A pixel per store, with a live log of the events sent and the HTTP status of each.
- Arabic throughout, built for the shop owner rather than a developer.

![Admin dashboard: orders, revenue, products and subscribers at a glance](screenshots/nf-01-dashboard.png)

![Orders list with filters by status, payment and governorate](screenshots/nf-02-orders.png)

![Order details: customer, items with size and colour, shipping and total](screenshots/nf-03-order-details.png)

![Products list with prices, discounts, colours and images](screenshots/nf-04-products.png)

![Add or edit product form with sizes, colours, images and the stock matrix](screenshots/nf-05-product-form.png)

![Product image gallery](screenshots/nf-06-product-images.png)

![Categories list](screenshots/nf-07-categories.png)

![Customers list with CSV export](screenshots/nf-08-customers.png)

![Facebook pixel settings and the Conversions API event log](screenshots/nf-09-settings-pixels.png)

![Shipping price for each governorate](screenshots/nf-10-settings-shipping.png)

## The store front

- A shop per brand. Its own home page, a shop grid with filters and sorting, and product pages.
- Product pages that answer the question. Colour swatches, sizes with a fit hint, the discount against the old price, and payment and shipping notes under the buy buttons.
- Cart and buy now, with shipping set per governorate.

![Store front home page](screenshots/pares-01-home.png)

![Shop grid with filters, sorting and discounts](screenshots/pares-02-shop.png)

![Product page with colour swatches, sizes and buy buttons](screenshots/pares-03-product.png)

![Full product page with description, shipping notes and related products](screenshots/pares-04-product-full.png)

> This repository documents the system. The source code and the stores' data stay private and are not published here.
