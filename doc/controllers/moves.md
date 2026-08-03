# Moves

Moves are the skills of Pokémon in battle. In battle, a Pokémon uses one move each turn. Some moves (including those learned by Hidden Machine) can be used outside of battle as well, usually for the purpose of removing obstacles or exploring new areas.

Find more info here: [https://bulbapedia.bulbagarden.net/wiki/List_of_locations_by_name](https://bulbapedia.bulbagarden.net/wiki/List_of_locations_by_name)

```java
MovesApi movesApi = client.getMovesApi();
```

## Class Name

`MovesApi`

## Methods

* [Move List](../../doc/controllers/moves.md#move-list)
* [Move Retrieve](../../doc/controllers/moves.md#move-retrieve)
* [Move Ailment List](../../doc/controllers/moves.md#move-ailment-list)
* [Move Ailment Retrieve](../../doc/controllers/moves.md#move-ailment-retrieve)
* [Move Battle Style List](../../doc/controllers/moves.md#move-battle-style-list)
* [Move Battle Style Retrieve](../../doc/controllers/moves.md#move-battle-style-retrieve)
* [Move Category List](../../doc/controllers/moves.md#move-category-list)
* [Move Category Retrieve](../../doc/controllers/moves.md#move-category-retrieve)
* [Move Learn Method List](../../doc/controllers/moves.md#move-learn-method-list)
* [Move Learn Method Retrieve](../../doc/controllers/moves.md#move-learn-method-retrieve)
* [Move Target List](../../doc/controllers/moves.md#move-target-list)
* [Move Target Retrieve](../../doc/controllers/moves.md#move-target-retrieve)


# Move List

Moves are the skills of Pokémon in battle. In battle, a Pokémon uses one move each turn. Some moves (including those learned by Hidden Machine) can be used outside of battle as well, usually for the purpose of removing obstacles or exploring new areas.

```java
CompletableFuture<ApiResponse<PaginatedMoveSummaryList>> moveListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedMoveSummaryList`](../../doc/models/paginated-move-summary-list.md).

## Example Usage

```java
movesApi.moveListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Retrieve

Moves are the skills of Pokémon in battle. In battle, a Pokémon uses one move each turn. Some moves (including those learned by Hidden Machine) can be used outside of battle as well, usually for the purpose of removing obstacles or exploring new areas.

```java
CompletableFuture<ApiResponse<MoveDetail>> moveRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MoveDetail`](../../doc/models/move-detail.md).

## Example Usage

```java
String id = "id0";

movesApi.moveRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Ailment List

Move Ailments are status conditions caused by moves used during battle. See [Bulbapedia](https://bulbapedia.bulbagarden.net/wiki/Status_condition) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedMoveMetaAilmentSummaryList>> moveAilmentListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedMoveMetaAilmentSummaryList`](../../doc/models/paginated-move-meta-ailment-summary-list.md).

## Example Usage

```java
movesApi.moveAilmentListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Ailment Retrieve

Move Ailments are status conditions caused by moves used during battle. See [Bulbapedia](https://bulbapedia.bulbagarden.net/wiki/Status_condition) for greater detail.

```java
CompletableFuture<ApiResponse<MoveMetaAilmentDetail>> moveAilmentRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MoveMetaAilmentDetail`](../../doc/models/move-meta-ailment-detail.md).

## Example Usage

```java
String id = "id0";

movesApi.moveAilmentRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Battle Style List

Styles of moves when used in the Battle Palace. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Battle_Frontier_(Generation_III)) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedMoveBattleStyleSummaryList>> moveBattleStyleListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedMoveBattleStyleSummaryList`](../../doc/models/paginated-move-battle-style-summary-list.md).

## Example Usage

```java
movesApi.moveBattleStyleListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Battle Style Retrieve

Styles of moves when used in the Battle Palace. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Battle_Frontier_(Generation_III)) for greater detail.

```java
CompletableFuture<ApiResponse<MoveBattleStyleDetail>> moveBattleStyleRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MoveBattleStyleDetail`](../../doc/models/move-battle-style-detail.md).

## Example Usage

```java
String id = "id0";

movesApi.moveBattleStyleRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Category List

Very general categories that loosely group move effects.

```java
CompletableFuture<ApiResponse<PaginatedMoveMetaCategorySummaryList>> moveCategoryListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedMoveMetaCategorySummaryList`](../../doc/models/paginated-move-meta-category-summary-list.md).

## Example Usage

```java
movesApi.moveCategoryListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Category Retrieve

Very general categories that loosely group move effects.

```java
CompletableFuture<ApiResponse<MoveMetaCategoryDetail>> moveCategoryRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MoveMetaCategoryDetail`](../../doc/models/move-meta-category-detail.md).

## Example Usage

```java
String id = "id0";

movesApi.moveCategoryRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Learn Method List

Methods by which Pokémon can learn moves.

```java
CompletableFuture<ApiResponse<PaginatedMoveLearnMethodSummaryList>> moveLearnMethodListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedMoveLearnMethodSummaryList`](../../doc/models/paginated-move-learn-method-summary-list.md).

## Example Usage

```java
movesApi.moveLearnMethodListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Learn Method Retrieve

Methods by which Pokémon can learn moves.

```java
CompletableFuture<ApiResponse<MoveLearnMethodDetail>> moveLearnMethodRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MoveLearnMethodDetail`](../../doc/models/move-learn-method-detail.md).

## Example Usage

```java
String id = "id0";

movesApi.moveLearnMethodRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Target List

Targets moves can be directed at during battle. Targets can be Pokémon, environments or even other moves.

```java
CompletableFuture<ApiResponse<PaginatedMoveTargetSummaryList>> moveTargetListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedMoveTargetSummaryList`](../../doc/models/paginated-move-target-summary-list.md).

## Example Usage

```java
movesApi.moveTargetListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Target Retrieve

Targets moves can be directed at during battle. Targets can be Pokémon, environments or even other moves.

```java
CompletableFuture<ApiResponse<MoveTargetDetail>> moveTargetRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MoveTargetDetail`](../../doc/models/move-target-detail.md).

## Example Usage

```java
String id = "id0";

movesApi.moveTargetRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

