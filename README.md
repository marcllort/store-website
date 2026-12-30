# Store Website

Demo storefront built with HTML, CSS, and JavaScript. It shows a product catalogue and a shopping cart. Stock lookups use the project's original private API, which is not included in this repository.

## Preview

Serve the repository over HTTP and open [home.html](home.html). For example:

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Open `http://127.0.0.1:8080/home.html`. The cart is in [cart.html](cart.html), and [api_list.js](api_list.js) documents the frontend integration. Expect stock features that depend on the private backend to be unavailable without that service.

![Storefront and shopping cart demo](WebShop.gif)
