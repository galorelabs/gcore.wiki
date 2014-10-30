# /stores

The Stores API allows connectivity of online store fronts to GCore. These store fronts are the customer facing aspects of the GCore system. The idea is to allow integration to a very broad set of store front technologies, such as Magento, Drupal, WordPress, ImpressPages, among others.

For this to be used properly, you must have a Store Front ID (`store_front`), which you can obtain from your friendly neighborhood GCore Administrators.


* `/stores/[store_front]/catalog_products` 
 * GET `/stores/[store_front]/catalog_products`
 * POST `/stores/[store_front]/catalog_products`
 * GET `/stores/[store_front]/catalog_products/[uid]`
 * GET `/stores/[store_front]/catalog_products/[mode]?mode=sku`
 * PUT `/stores/[store_front]/catalog_products/[uid]`
 * PUT `/stores/[store_front]/catalog_products/[mode]?mode=sku`
 * DELETE `/stores/[store_front]/catalog_products/[uid]`
 * DELETE `/stores/[store_front]/catalog_products/[mode]?mode=sku`
* `/stores/[store_front]/products`
 * GET `/stores/[store_front]/products`
 * POST `/stores/[store_front]/products`
 * GET `/stores/[store_front]/products/[uid]`
 * GET `/stores/[store_front]/products/[mode]?mode=sku`
 * PUT `/stores/[store_front]/products/[uid]`
 * PUT `/stores/[store_front]/products/[mode]?mode=sku`
 * DELETE `/stores/[store_front]/catalog_products/[uid]`
 * DELETE `/stores/[store_front]/catalog_products/[mode]?mode=sku`
* `/stores/[store_front]/sales_orders`
 * [GET `/stores/[store_front]/sales_orders`](#get-storesstore_frontsales_orders)
 * POST `/stores/[store_front]/sales_orders`
 * GET `/stores/[store_front]/sales_orders/[order_number]` 
 * PUT `/stores/[store_front]/sales_orders/[order_number]`

### GET `/stores/[store_front]/sales_orders`

***URL Parameters***
* ***store_front*** - Store Front ID.

***Query Parameters***
* ***limit*** - The maximum number of entries that the API will return. You may use -1 to remove this limit, but use this at your own risk, as this may be prone to timeout on large data sets. Optional. Default: 100
* ***page*** - Used in pagination to group the result set in groups of limit. If page exceeded the available pagination, the API will return an empty array. Optional. Default: 1