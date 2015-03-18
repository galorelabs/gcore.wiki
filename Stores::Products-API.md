# /stores/[store_front]/products

* `/stores/[store_front]/products`
 * [GET `/stores/[store_front]/products`](#)
 * [POST `/stores/[store_front]/products`](#)
 * [GET `/stores/[store_front]/products/[sku]`](#get-storesstore_frontproductssku)
 * [PUT `/stores/[store_front]/products/[sku]`](#)
 * [DELETE `/stores/[store_front]/products/[sku]`](#)
* `/stores/[store_front]/products/skus` - Get a list of all SKU's in the store. Mainly used for indexing and iteration.
 * [GET `/stores/[store_front]/products/skus`](#)
* `/stores/[store_fronts]/products/quantity` - Stock item quantity records for products.
 * [PUT `/stores/[store_fronts]/products/quantity?delta=true`](#put-storesstore_frontsproductsquantitydeltatrue)
 * [GET `/stores/[store_fronts]/products/quantity/[batch]`](#)

### GET `/stores/[store_front]/products/[sku]`
Gets the simple products for a particular Store.

***URL Parameters***
* ***store_front*** - Store Front ID.
* ***sku*** - SKU of particular item.

***Query Parameters***
* ***limit***
* ***page***

### PUT `/stores/[store_fronts]/products/quantity?delta=true`
Mass update for `quantity` and `apparent_quantity` fields.

***URL Parameters***
* ***store_front*** - Store Front ID.

***Query Parameters***
* ***delta*** - If "true", it will cache initial quantity values. On succeeding calls, only those that changed values of either `quantity` and/or `apparent_quantity` will be updated, and the rest of the items will be ignored.