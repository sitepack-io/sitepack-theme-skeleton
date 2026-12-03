# Template Hooks

This file documents the available `app_block` hooks in the theme. These hooks allow developers to inject custom functionality at specific positions in the rendering process.

A hook renders, in this order: the platform's own fragments (the CSRF token in `product_form_before`, the merchant's body code in `body_start`), the installed apps, and the blocks merchants build under **Theme > Blocks** and place on a hook.

Rules:

- **Use a literal name**: `{% app_block 'footer_before' %}`. SitePack reads the hook names out of the templates on sync and publish; a name built from a variable is not picked up, so merchants cannot place blocks on it.
- **The hooks below are required** unless marked otherwise. `sitepack theme:verify` checks them offline, and `sitepack theme:publish` refuses a theme that misses one. A hook may live in a snippet, as long as the page renders it.
- Add your own hooks with clear names (`home_hero_after`) and in `_before` / `_after` pairs: merchants pick from them by name.

## Global Hooks (layouts/base.twig)

- `head_after`: Just before the closing `</head>` tag.
- `body_start`: Immediately after the opening `<body>` tag.
- `body_end`: Just before the closing `</body>` tag.

## Header Hooks (snippets/header.twig)

- `header_before`: Immediately before the `<header>` element.
- `header_after`: Immediately after the `</header>` element.

## Footer Hooks (snippets/footer.twig)

- `footer_before`: Immediately before the `<footer>` element.
- `footer_after`: Immediately after the `</footer>` element.

## Home Page Hooks (templates/index.twig)

- `index_before`: At the start of the home page content.
- `index_after`: At the end of the home page content.

## Product Page Hooks (templates/product.twig)

- `product_details_before`: At the start of the product details content.
- `product_details_after`: At the end of the product details content.
- `product_gallery_before`: Before the product gallery.
- `product_gallery_after`: After the product gallery.
- `product_image_before`: Before the main product image.
- `product_image_after`: After the main product image.
- `product_price_before`: Before the product price.
- `product_price_after`: After the product price.
- `product_meta_before`: Before the product meta information (brand, SKU).
- `product_meta_after`: After the product meta information.
- `product_stock_before`: Before the product stock information.
- `product_stock_after`: After the product stock information.
- `product_short_description_before`: Before the product short description.
- `product_short_description_after`: After the product short description.
- `product_usps`: For displaying product Unique Selling Points.
- `product_description_before`: Before the product description.
- `product_description_after`: After the product description.
- `product_specifications_before`: Before the product specifications accordion.
- `product_specifications_after`: After the product specifications accordion.
- `product_downloads_before`: Before the product downloads accordion.
- `product_downloads_after`: After the product downloads accordion.
- `product_form_before`: Inside the add-to-cart form, before the inputs.
- `product_form_after`: Inside the add-to-cart form, after the button.
- `product_secondary_actions`: Under the add-to-cart form, outside it, for a second call to action from an app (e.g. book a test ride).
- `product_recommendations_before`: Before the product recommendations section (cross-sells, related).
- `product_recommendations_after`: After the product recommendations section.

## Category Page Hooks (templates/category.twig)

- `category_before`: At the start of the category page content.
- `category_grid_promo`: Inside the product grid after the third card (after the last when there are fewer); meant to span the full row (e.g. a promo band from an app).
- `category_after`: At the end of the category page content.

## Product Overview Hooks (templates/products.twig)

- `products_before`: At the start of the product overview content.
- `products_after`: At the end of the product overview content.

## Search Page Hooks (templates/search.twig)

- `search_before`: At the start of the search results content.
- `search_after`: At the end of the search results content.

## Cart Page Hooks (templates/cart.twig)

- `cart_before`: At the start of the cart page content.
- `cart_after`: At the end of the cart page content.

The cart table itself is rendered by `sitepack_cart()`, not by the theme, so the theme
cannot expose per-line-item hooks (`cart_item_*`, `cart_buttons_after`). Wrap the whole
cart with `cart_before` / `cart_after` instead.

## Blog Card Hooks (snippets/blog-card.twig)

- `blog_article_image_before`: Before the post image in a blog card.
- `blog_article_image_after`: After the post image in a blog card.

## Blog Post Hooks (templates/blog.twig)

`templates/blog.twig` renders a single blog post at `/blog/<slug>`. There is no separate article template.

- `blog_before`: At the start of the blog post page.
- `blog_after`: At the end of the blog post page.
- `article_image_before`: Before the main article image.
- `article_image_after`: After the main article image.
- `article_content_before`: Before the main article content.
- `article_content_after`: After the main article content.
- `article_tag_before`: Before each tag in the article.
- `article_tag_after`: After each tag in the article.

## Account Page Hooks (rendered by sitepack_account())

`templates/account.twig` only calls `{{ sitepack_account() }}`, which renders these hooks itself. Do not add them to the theme; they are not part of the required check.

- `account_before`: At the start of the account page content.
- `account_after`: At the end of the account page content.
- `account_dashboard_start`: At the start of the account dashboard container.
- `account_dashboard_end`: At the end of the account dashboard container.
- `account_order_before`: Before each order item in the history.
- `account_order_after`: After each order item in the history.
- `account_address_before`: Before each address item.
- `account_address_after`: After each address item.

## Static Page Hooks (templates/page.twig)

- `page_before`: At the start of the static page content.
- `page_after`: At the end of the static page content.

## Legal Page Hooks (templates/legal.twig)

- `legal_page_before`: At the start of the legal page content.
- `legal_page_after`: At the end of the legal page content.

## Tag Page Hooks (templates/tag.twig)

- `tag_before`: At the start of the tag listing page content.
- `tag_after`: At the end of the tag listing page content.
- `tag_article_before`: Before each article summary in the tag listing.
- `tag_article_after`: After each article summary in the tag listing.

## Landing Page Hooks (templates/landing-page.twig, optional)

Only for a theme that ships the landing page template; not part of the required check.

- `landing_before`: At the start of the landing page content, before the hero section.
- `landing_after`: At the end of the landing page content, after the features section.

## 404 Error Page Hooks (templates/404.twig)

- `error_404_before`: At the start of the 404 page content.
- `error_404_after`: At the end of the 404 page content.

## Product Card Snippet Hooks (snippets/product-card.twig)

- `product_card_before`: Before the product card container.
- `product_card_after`: After the product card container.
- `product_card_image_before`: Before the product image in the card.
- `product_card_info_before`: Before the product title and price in the card.
- `product_card_info_after`: After the product title and price in the card.
