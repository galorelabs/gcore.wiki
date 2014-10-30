# /stores

The Stores API allows connectivity of online store fronts to GCore. These store fronts are the customer facing aspects of the GCore system. The idea is to allow integration to a very broad set of store front technologies, such as Magento, Drupal, WordPress, ImpressPages, among others.

For this to be used properly, you must have a Store Front ID, which you can obtain from your friendly neighborhood GCore Administrators.


* `/stores/[store_front]/catalog_products` 
* `/stores/[store_front]/products`
* `/stores/[store_front]/sales_orders`
 * GET `/stores/[store_front]/sales_orders`
 * POST `/stores/[store_front]/sales_orders`
 * GET `/stores/[store_front]/sales_orders/[order_number]` 
 * PUT `/stores/[store_front]/sales_orders/[order_number]`
 