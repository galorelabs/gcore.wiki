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
* `/stores/[store_front]/sales_orders`. This is equivalent to the [Orders API](#), but with access limited only to the particular store front.
 * [GET `/stores/[store_front]/sales_orders`](#get-storesstore_frontsales_orders)
 * [POST `/stores/[store_front]/sales_orders`](#post-storesstore_frontsales_orders)
 * [GET `/stores/[store_front]/sales_orders/[order_number]`](#get-storesstore_frontsales_ordersorder_number) 
 * [PUT `/stores/[store_front]/sales_orders/[order_number]`](#put-storesstore_frontsales_ordersorder_number)
 * [POST `/stores/[store_front]/sales_orders/[order_number]/pull`](#post-storesstore_frontsales_ordersorder_numberpull)
 * GET `/stores/[store_front]/sales_orders/[order_number]/invoices`
 * POST `/stores/[store_front]/sales_orders/[order_number]/invoices`
* `/stores/[store_front]/invoices`. Allows users to access invoices relating to a particular store front.
 * GET `/stores/[store_front]/invoices/[invoice_number]`
 * GET `/stores/[store_front]/invoices/[invoice_number].pdf`

### GET `/stores/[store_front]/products/[sku]`
Gets the simple products for a particular Store.

***URL Parameters***
* ***store_front*** - Store Front ID.
* ***sku*** - SKU of particular item.

***Query Parameters***
* ***inventory_type*** - Optional. Returns either "virtual" or "physical". If null, then the SKU is physical. 

### GET `/stores/[store_front]/sales_orders`

***URL Parameters***
* ***store_front*** - Store Front ID.

***Query Parameters***
* ***limit*** - The maximum number of entries that the API will return. You may use -1 to remove this limit, but use this at your own risk, as this may be prone to timeout on large data sets. Optional. Default: 100
* ***page*** - Used in pagination to group the result set in groups of limit. If page exceeded the available pagination, the API will return an empty array. Optional. Default: 1

***Request***
```
GET /stores/cudsly/sales_orders?page=2&limit=3 HTTP/1.1
Host: api.gcore.galoretv.com
Accept: application/json
Authorization: AUTHORIZATION_STRING
```

***Response***
```
HTTP/1.1 200 OK
Content-Type: application/json
X-GCore-Version: 0.99

    {
        "_id": {
            "$oid": "544495d069702d7cdb000000"
        },
        "order_number": "100002632",
        "store_id": "cudsly",
        "updated_at": "2014-10-20T05:24:01.500Z",
        "created_at": "2014-10-20T04:55:38.000Z",
        "status": "picklisted",
        "entity_id": "2538",
        "base_discount_amount": "0.0000",
        "base_grand_total": "3569.2500",
        "base_shipping_amount": "0.0000",
        "base_shipping_tax_amount": "0.0000",
        "base_subtotal": "3569.2500",
        "base_tax_amount": "0.0000",
        "discount_amount": "0.0000",
        "grand_total": "3569.2500",
        "shipping_amount": "0.0000",
        "shipping_tax_amount": "0.0000",
        "store_to_order_rate": "1.0000",
        "subtotal": "3569.2500",
        "tax_amount": "0.0000",
        "base_shipping_discount_amount": "0.0000",
        "base_subtotal_incl_tax": "3569.2500",
        "shipping_discount_amount": "0.0000",
        "subtotal_incl_tax": "3569.2500",
        "base_currency_code": "PHP",
        "store_currency_code": "PHP",
        "shipping_incl_tax": "0.0000",
        "remote_ip": "172.31.4.59",
        "store_name": "Main Website\nMain Website Store\nDefault Store View",
        "payment_method": "cashondelivery",
        "shipping_description": "Standard",
        "order_items": [
            {
                "_id": {
                    "$oid": "544495d069702d7cdb010000"
                },
                "item_id": "13205",
                "sku": "CUAV01NCEBMMX-3Z7",
                "name": "Soothing Relief Diaper Rash Cream (Fragrance Free) ",
                "original_price": "440.0000",
                "qty_canceled": 0,
                "qty_invoiced": 3,
                "qty_ordered": 3,
                "qty_refunded": 0,
                "qty_shipped": 0,
                "price": "440.0000",
                "base_price": "440.0000",
                "base_original_price": "440.0000",
                "tax_percent": "0.0000",
                "tax_amount": "0.0000",
                "base_tax_amount": "0.0000",
                "discount_amount": "0.0000",
                "base_discount_amount": "0.0000",
                "row_total": "1320.0000",
                "base_row_total": "1320.0000",
                "price_incl_tax": "440.0000",
                "base_price_incl_tax": "440.0000",
                "row_total_incl_tax": "1320.0000",
                "base_row_total_incl_tax": "1320.0000"
            },
            {
                "_id": {
                    "$oid": "544495d069702d7cdb020000"
                },
                "item_id": "13206",
                "parent_item_id": "13205",
                "sku": "CUAV01NCEBMMX-3Z7",
                "name": "Soothing Relief Diaper Rash Cream (Fragrance Free) ",
                "original_price": "0.0000",
                "qty_canceled": 0,
                "qty_invoiced": 12,
                "qty_ordered": 3,
                "qty_refunded": 0,
                "qty_shipped": 0,
                "price": "0.0000",
                "base_price": "0.0000",
                "tax_percent": "0.0000",
                "tax_amount": "0.0000",
                "base_tax_amount": "0.0000",
                "discount_amount": "0.0000",
                "base_discount_amount": "0.0000",
                "row_total": "0.0000",
                "base_row_total": "0.0000"
            },
            {
                "_id": {
                    "$oid": "544495d069702d7cdb030000"
                },
                "item_id": "13207",
                "sku": "CUBO01NC4AKBS-ONE",
                "name": "Gentle Saline Wipes Grape Scent Canister (90 count) ",
                "original_price": "749.7500",
                "qty_canceled": 0,
                "qty_invoiced": 2,
                "qty_ordered": 3,
                "qty_refunded": 0,
                "qty_shipped": 0,
                "price": "749.7500",
                "base_price": "749.7500",
                "base_original_price": "749.7500",
                "tax_percent": "0.0000",
                "tax_amount": "0.0000",
                "base_tax_amount": "0.0000",
                "discount_amount": "0.0000",
                "base_discount_amount": "0.0000",
                "row_total": "2249.2500",
                "base_row_total": "2249.2500",
                "price_incl_tax": "749.7500",
                "base_price_incl_tax": "749.7500",
                "row_total_incl_tax": "2249.2500",
                "base_row_total_incl_tax": "2249.2500"
            },
            {
                "_id": {
                    "$oid": "544495d069702d7cdb040000"
                },
                "item_id": "13208",
                "parent_item_id": "13207",
                "sku": "CUBO01NC4AKBS-ONE",
                "name": "Gentle Saline Wipes, 90-count, Fresh Scent Canister",
                "original_price": "0.0000",
                "qty_canceled": 0,
                "qty_invoiced": 12,
                "qty_ordered": 3,
                "qty_refunded": 0,
                "qty_shipped": 0,
                "price": "0.0000",
                "base_price": "0.0000",
                "tax_percent": "0.0000",
                "tax_amount": "0.0000",
                "base_tax_amount": "0.0000",
                "discount_amount": "0.0000",
                "base_discount_amount": "0.0000",
                "row_total": "0.0000",
                "base_row_total": "0.0000"
            }
        ],
        "addresses": [
            {
                "_id": {
                    "$oid": "544495d069702d7cdb050000"
                },
                "address_type": "billing",
                "firstname": "Test",
                "lastname": "GCore",
                "city": "Binan City",
                "region": "Laguna",
                "postcode": "4024",
                "street": "121",
                "email": "maica.albarando@galoretv.com",
                "telephone": "09274164141",
                "country_id": "PH"
            },
            {
                "_id": {
                    "$oid": "544495d069702d7cdb060000"
                },
                "address_type": "shipping",
                "firstname": "Test",
                "lastname": "GCore",
                "city": "Binan City",
                "region": "Laguna",
                "postcode": "4024",
                "street": "121",
                "email": "maica.albarando@galoretv.com",
                "telephone": "09274164141",
                "country_id": "PH"
            }
        ],
        "order_comments": [
            {
                "_id": {
                    "$oid": "544495d069702d7cdb070000"
                },
                "created_at": "2014-10-20T04:55:39.000Z",
                "is_customer_notified": "1",
                "is_visible_on_front": "0",
                "status": "pending"
            },
            {
                "_id": {
                    "$oid": "544495f169702d7d71000000"
                },
                "created_at": "2014-10-20T04:56:16.000Z",
                "is_customer_notified": "1",
                "is_visible_on_front": "0",
                "status": "pending"
            },
            {
                "_id": {
                    "$oid": "5444b3a969702d2821000000"
                },
                "created_at": "2014-10-20T07:03:00.000Z",
                "is_visible_on_front": "0",
                "comment": "[Galore/Extapi]:",
                "status": "picklisted"
            }
        ],
        "base_total_paid": "2819.5000",
        "total_paid": "2819.5000",
        "base_total_due": "749.7500",
        "total_due": "749.7500"
    },
...
]
```

### POST `/stores/[store_front]/sales_orders`
Create sales order.

***URL Parameters***
* ***store_front*** - Store Front ID.

***Body Parameters***
* "created_at": "2014-06-10 06:54:31 UTC",
* "flagged": false,
* "order_comments_attributes": (Array)
 * "avatar": null,
 * "comment": "your comment",
 * "created_at": "2014-06-11 06:54:36 UTC",
 * "email": "me@email.com",
 * "is_customer_notified": "2",
 * "is_visible_on_front": "0",
 * "name": "me",
 * "status": "invoiced"
* "order_number": "10101010101",
* "order_total_attributes": 
 * "discount_total": 0.00,
 * "grand_total": 444.00,
 * "subtotal": 440.00,
 * "tax_total": 4.00
* "payment_attributes"
  * "amount": 444.00,
  * "method": "paypal_express"
* "status": "verified",
* "store_id": "store ID",
* "order_items_attributes": (Array)
  * "gift_wrap": null,
  * "name": "product name",
  * "original_price": 165.00,
  * "product_id": "600",
  * "qty_canceled": 0,
  * "qty_invoiced": 0,
  * "qty_ordered": 1,
  * "qty_refunded": 0,
  * "qty_shipped": 0,
  * "sale_price": null,
  * "sku": "SKU",
  * "status": null,
  * "tax": 0.00,
  * "variant": null
* "addresses_attributes": (Array) This attribute contains two objects only. The first object describes the billing address, while the second object describes the shipping address.
  * "address_type": "billing",
  * "city": "Manila",
  * "company": null,
        "country_id": "PH",
        "email": "you@email.com",
        "firstname": "John",
        "lastname": "Doe",
        "middlename": null,
        "postcode": "1004",
        "prefix": null,
        "region": "Metro Manila",
        "street": "Street",
        "suffix": null,
        "telephone": "87001010"
      },
      {
        "address_type": "shipping",
        "city": "Manila",
        "company": null,
        "country_id": "PH",
        "email": "you@email.com",
        "firstname": "John",
        "lastname": "Doe",
        "middlename": null,
        "postcode": "1004",
        "prefix": null,
        "region": "Metro Manila",
        "street": "Street",
        "suffix": null,
        "telephone": "87001010"
      }
    ]

### POST `/stores/[store_front]/sales_orders/[order_number]/pull`
Retrieves an order from the store front to GCore. Note that the retrieval is done asynchronously, i.e., the request to pull will be placed in a queue until request is serviceable. 

***URL Parameters***
* ***store_front*** - Store Front ID.

***Body Parameters***
* ***entity_id*** - An ID in which the order is uniquely identified by the Store Front.

***Request***
```
POST /stores/plainsandprints/sales_orders/PP00002071/pull HTTP/1.1
Host: api.gcore.galoretv.com
Accept: application/json
Authorization: AUTHORIZATION_STRING

{"entity_id":"1918"}
```

***Response***
```
HTTP/1.1 200 OK
Content-Type: application/json
X-GCore-Version: 0.99

{"message": "Sales order pushed to queue"}
```