# E-commerce storefront

This repository contains a static storefront built with HTML, CSS and JavaScript. Start at [the home page](index.html) or go directly to [the shop](shop.html).

## Preview locally

From the repository root, run the following command with Python 3 installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ in a browser. Press Ctrl+C in the terminal to stop the server.

## Where to make changes

- Edit `shop.html`, `product.html` and `cart.html` for the shopping flow.
- Edit `about.html` and `contact.html` for store information.
- Look in `css/` for styles, `js/` for browser scripts and `assets/` for site resources.
- Review `netlify.toml` before changing deployment settings.

## Before publishing

Check the home page and shop on both mobile and desktop. Open a product from the shop, add it to the cart and verify the quantity and total. Check the About and Contact links and look for missing images or script errors in the browser console.
