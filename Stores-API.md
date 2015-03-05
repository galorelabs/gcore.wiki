# /stores

The Stores API allows connectivity of online store fronts to GCore. These store fronts are the customer facing aspects of the GCore system. The idea is to allow integration to a very broad set of store front technologies, such as [Magento](http://magento.com/), [Drupal](https://www.drupal.org/), [WordPress](https://wordpress.com/), [ImpressPages](https://www.impresspages.org/), and [PrestaShop](http://www.prestashop.com/) among others.

For this to be used properly, you must have a Store Front ID (`store_front`), which you can obtain from your friendly neighborhood GCore Administrators.


* `/stores/[store_front]/catalog_products`. This is equivalent to the [Products API](#), but with access limited only to the particular store front. 
 * GET `/stores/[store_front]/catalog_products`
 * POST `/stores/[store_front]/catalog_products`
 * GET `/stores/[store_front]/catalog_products/[uid]`
 * GET `/stores/[store_front]/catalog_products/[mode]?mode=sku`
 * PUT `/stores/[store_front]/catalog_products/[uid]`
 * PUT `/stores/[store_front]/catalog_products/[mode]?mode=sku`
 * DELETE `/stores/[store_front]/catalog_products/[uid]`
 * DELETE `/stores/[store_front]/catalog_products/[mode]?mode=sku`
* `/stores/[store_front]/products`. This is equivalent to the [Products API](#), but with access limited only to the particular store front.
 * GET `/stores/[store_front]/products`
 * POST `/stores/[store_front]/products`
 * [GET `/stores/[store_front]/products/[sku]`](#get-storesstore_frontproductssku)
 * PUT `/stores/[store_front]/products/[sku]`
 * DELETE `/stores/[store_front]/catalog_products/[sku]`
* `/stores/[store_front]/sales_orders`. See [Stores::SalesOrders API](https://github.com/galorelabs/gcore/wiki/Stores::SalesOrders-API)
* `/stores/[store_front]/invoices`. Allows users to access invoices relating to a particular store front.
 * GET `/stores/[store_front]/invoices/[invoice_number]`
 * GET `/stores/[store_front]/invoices/[invoice_number].pdf`

### GET `/stores/[store_front]/products/[sku]`
Gets the simple products for a particular Store.

***URL Parameters***
* ***store_front*** - Store Front ID.
* ***sku*** - SKU of particular item.

***Query Parameters***
* ***limit***
* ***page***