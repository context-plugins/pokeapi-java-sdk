# Contests

```java
ContestsApi contestsApi = client.getContestsApi();
```

## Class Name

`ContestsApi`

## Methods

* [Contest Type List](../../doc/controllers/contests.md#contest-type-list)
* [Contest Type Retrieve](../../doc/controllers/contests.md#contest-type-retrieve)
* [Contest Effect List](../../doc/controllers/contests.md#contest-effect-list)
* [Contest Effect Retrieve](../../doc/controllers/contests.md#contest-effect-retrieve)
* [Super Contest Effect List](../../doc/controllers/contests.md#super-contest-effect-list)
* [Super Contest Effect Retrieve](../../doc/controllers/contests.md#super-contest-effect-retrieve)


# Contest Type List

Contest types are categories judges used to weigh a Pokémon's condition in Pokémon contests. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Contest_condition) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedContestTypeSummaryList>> contestTypeListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedContestTypeSummaryList`](../../doc/models/paginated-contest-type-summary-list.md).

## Example Usage

```java
contestsApi.contestTypeListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Contest Type Retrieve

Contest types are categories judges used to weigh a Pokémon's condition in Pokémon contests. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Contest_condition) for greater detail.

```java
CompletableFuture<ApiResponse<ContestTypeDetail>> contestTypeRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ContestTypeDetail`](../../doc/models/contest-type-detail.md).

## Example Usage

```java
String id = "id0";

contestsApi.contestTypeRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Contest Effect List

Contest effects refer to the effects of moves when used in contests.

```java
CompletableFuture<ApiResponse<PaginatedContestEffectSummaryList>> contestEffectListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedContestEffectSummaryList`](../../doc/models/paginated-contest-effect-summary-list.md).

## Example Usage

```java
contestsApi.contestEffectListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Contest Effect Retrieve

Contest effects refer to the effects of moves when used in contests.

```java
CompletableFuture<ApiResponse<ContestEffectDetail>> contestEffectRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ContestEffectDetail`](../../doc/models/contest-effect-detail.md).

## Example Usage

```java
String id = "id0";

contestsApi.contestEffectRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Super Contest Effect List

Super contest effects refer to the effects of moves when used in super contests.

```java
CompletableFuture<ApiResponse<PaginatedSuperContestEffectSummaryList>> superContestEffectListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedSuperContestEffectSummaryList`](../../doc/models/paginated-super-contest-effect-summary-list.md).

## Example Usage

```java
contestsApi.superContestEffectListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Super Contest Effect Retrieve

Super contest effects refer to the effects of moves when used in super contests.

```java
CompletableFuture<ApiResponse<SuperContestEffectDetail>> superContestEffectRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SuperContestEffectDetail`](../../doc/models/super-contest-effect-detail.md).

## Example Usage

```java
String id = "id0";

contestsApi.superContestEffectRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

