# Mage2Expert Customer Group Minimum Order – Hyvä Compatibility

Makes [Mage2Expert Customer Group Minimum Order](https://magentoexpert.co.in/extensions/group-min-order.html) work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: minimum order amounts per customer group and store,
the amount calculation, the checkout and order placement checks, the messages, the admin and the APIs.
This module only adds Hyvä storefront output for what the base module shows with Luma (KnockoutJS / LESS):

- the "Minimum Order Amount Not Reached" notice with progress bar on the cart page, styled with Tailwind,
- the minimum order notice in the Hyvä cart drawer (the base module's KnockoutJS mini cart component is not
  used by Hyvä); it reads the base module's `m2e_group_min_order` cart section data and updates live,
- the base module's "Disable Checkout Buttons" setting on Hyvä: the drawer "Checkout" button and the cart page
  "Proceed to Checkout" button are shown disabled while the minimum is not reached. Checkout itself stays
  blocked server-side by the base module, as on Luma.

No RequireJS is loaded on Hyvä pages; the theme's own cart templates are not replaced, so other modules that
customise the cart checkout button keep working.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Customer Group Minimum Order](https://magentoexpert.co.in/extensions/group-min-order.html) (`mage2expert/module-group-min-order`) 1.x
- Hyvä Theme 1.3 or later with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-group-min-order
bin/magento setup:upgrade
bin/magento hyva:config:generate
cd app/design/frontend/<Vendor>/<theme>/web/tailwind && npm run build
bin/magento cache:flush
```

## Notes

- The "Show Alert on Shopping Cart Page", "Show Alert in Mini Cart" and "Disable Checkout Buttons" settings of the base module apply on Hyvä too.
- Checkout: Hyvä's default Luma checkout fallback (`checkout/index`) is supported unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
