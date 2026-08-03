# Items

An item is an object in the games which the player can pick up, keep in their bag, and use in some manner. They have various uses, including healing, powering up, helping catch Pokémon, or to access a new area.

Find more info here: [https://bulbapedia.bulbagarden.net/wiki/Item](https://bulbapedia.bulbagarden.net/wiki/Item)

```java
ItemsApi itemsApi = client.getItemsApi();
```

## Class Name

`ItemsApi`

## Methods

* [Item List](../../doc/controllers/items.md#item-list)
* [Item Retrieve](../../doc/controllers/items.md#item-retrieve)
* [Item Category List](../../doc/controllers/items.md#item-category-list)
* [Item Category Retrieve](../../doc/controllers/items.md#item-category-retrieve)
* [Item Attribute List](../../doc/controllers/items.md#item-attribute-list)
* [Item Attribute Retrieve](../../doc/controllers/items.md#item-attribute-retrieve)
* [Item Fling Effect List](../../doc/controllers/items.md#item-fling-effect-list)
* [Item Fling Effect Retrieve](../../doc/controllers/items.md#item-fling-effect-retrieve)
* [Item Pocket List](../../doc/controllers/items.md#item-pocket-list)
* [Item Pocket Retrieve](../../doc/controllers/items.md#item-pocket-retrieve)


# Item List

An item is an object in the games which the player can pick up, keep in their bag, and use in some manner. They have various uses, including healing, powering up, helping catch Pokémon, or to access a new area.

```java
CompletableFuture<ApiResponse<PaginatedItemSummaryList>> itemListAsync(
    final Integer limit,
    final Integer offset,
    final String q)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `Integer` | Query, Optional | Number of results to return per page. |
| `offset` | `Integer` | Query, Optional | The initial index from which to return the results. |
| `q` | `String` | Query, Optional | > Only available locally and not at [pokeapi.co](https://pokeapi.co/docs/v2)<br>> Case-insensitive query applied on the `name` property. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedItemSummaryList`](../../doc/models/paginated-item-summary-list.md).

## Example Usage

```java
itemsApi.itemListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Item Retrieve

An item is an object in the games which the player can pick up, keep in their bag, and use in some manner. They have various uses, including healing, powering up, helping catch Pokémon, or to access a new area.

```java
CompletableFuture<ApiResponse<ItemDetail>> itemRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ItemDetail`](../../doc/models/item-detail.md).

## Example Usage

```java
String id = "id0";

itemsApi.itemRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Item Category List

Item categories determine where items will be placed in the players bag.

```java
CompletableFuture<ApiResponse<PaginatedItemCategorySummaryList>> itemCategoryListAsync(
    final Integer limit,
    final Integer offset,
    final String q)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `Integer` | Query, Optional | Number of results to return per page. |
| `offset` | `Integer` | Query, Optional | The initial index from which to return the results. |
| `q` | `String` | Query, Optional | > Only available locally and not at [pokeapi.co](https://pokeapi.co/docs/v2)<br>> Case-insensitive query applied on the `name` property. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedItemCategorySummaryList`](../../doc/models/paginated-item-category-summary-list.md).

## Example Usage

```java
itemsApi.itemCategoryListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Item Category Retrieve

Item categories determine where items will be placed in the players bag.

```java
CompletableFuture<ApiResponse<ItemCategoryDetail>> itemCategoryRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ItemCategoryDetail`](../../doc/models/item-category-detail.md).

## Example Usage

```java
String id = "id0";

itemsApi.itemCategoryRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Item Attribute List

Item attributes define particular aspects of items, e.g."usable in battle" or "consumable".

```java
CompletableFuture<ApiResponse<PaginatedItemAttributeSummaryList>> itemAttributeListAsync(
    final Integer limit,
    final Integer offset,
    final String q)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `Integer` | Query, Optional | Number of results to return per page. |
| `offset` | `Integer` | Query, Optional | The initial index from which to return the results. |
| `q` | `String` | Query, Optional | > Only available locally and not at [pokeapi.co](https://pokeapi.co/docs/v2)<br>> Case-insensitive query applied on the `name` property. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedItemAttributeSummaryList`](../../doc/models/paginated-item-attribute-summary-list.md).

## Example Usage

```java
itemsApi.itemAttributeListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Item Attribute Retrieve

Item attributes define particular aspects of items, e.g."usable in battle" or "consumable".

```java
CompletableFuture<ApiResponse<ItemAttributeDetail>> itemAttributeRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ItemAttributeDetail`](../../doc/models/item-attribute-detail.md).

## Example Usage

```java
String id = "id0";

itemsApi.itemAttributeRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Item Fling Effect List

The various effects of the move"Fling" when used with different items.

```java
CompletableFuture<ApiResponse<PaginatedItemFlingEffectSummaryList>> itemFlingEffectListAsync(
    final Integer limit,
    final Integer offset,
    final String q)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `Integer` | Query, Optional | Number of results to return per page. |
| `offset` | `Integer` | Query, Optional | The initial index from which to return the results. |
| `q` | `String` | Query, Optional | > Only available locally and not at [pokeapi.co](https://pokeapi.co/docs/v2)<br>> Case-insensitive query applied on the `name` property. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedItemFlingEffectSummaryList`](../../doc/models/paginated-item-fling-effect-summary-list.md).

## Example Usage

```java
itemsApi.itemFlingEffectListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Item Fling Effect Retrieve

The various effects of the move"Fling" when used with different items.

```java
CompletableFuture<ApiResponse<ItemFlingEffectDetail>> itemFlingEffectRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ItemFlingEffectDetail`](../../doc/models/item-fling-effect-detail.md).

## Example Usage

```java
String id = "id0";

itemsApi.itemFlingEffectRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Item Pocket List

Pockets within the players bag used for storing items by category.

```java
CompletableFuture<ApiResponse<PaginatedItemPocketSummaryList>> itemPocketListAsync(
    final Integer limit,
    final Integer offset,
    final String q)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `Integer` | Query, Optional | Number of results to return per page. |
| `offset` | `Integer` | Query, Optional | The initial index from which to return the results. |
| `q` | `String` | Query, Optional | > Only available locally and not at [pokeapi.co](https://pokeapi.co/docs/v2)<br>> Case-insensitive query applied on the `name` property. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedItemPocketSummaryList`](../../doc/models/paginated-item-pocket-summary-list.md).

## Example Usage

```java
itemsApi.itemPocketListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Item Pocket Retrieve

Pockets within the players bag used for storing items by category.

```java
CompletableFuture<ApiResponse<ItemPocketDetail>> itemPocketRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ItemPocketDetail`](../../doc/models/item-pocket-detail.md).

## Example Usage

```java
String id = "id0";

itemsApi.itemPocketRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

