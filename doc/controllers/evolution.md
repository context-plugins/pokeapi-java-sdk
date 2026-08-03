# Evolution

Evolution is a process in which a Pokémon changes into a different species of Pokémon.

Find more info here: [https://bulbapedia.bulbagarden.net/wiki/Evolution](https://bulbapedia.bulbagarden.net/wiki/Evolution)

```java
EvolutionApi evolutionApi = client.getEvolutionApi();
```

## Class Name

`EvolutionApi`

## Methods

* [Evolution Chain List](../../doc/controllers/evolution.md#evolution-chain-list)
* [Evolution Chain Retrieve](../../doc/controllers/evolution.md#evolution-chain-retrieve)
* [Evolution Trigger List](../../doc/controllers/evolution.md#evolution-trigger-list)
* [Evolution Trigger Retrieve](../../doc/controllers/evolution.md#evolution-trigger-retrieve)


# Evolution Chain List

Evolution chains are essentially family trees. They start with the lowest stage within a family and detail evolution conditions for each as well as Pokémon they can evolve into up through the hierarchy.

```java
CompletableFuture<ApiResponse<PaginatedEvolutionChainSummaryList>> evolutionChainListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedEvolutionChainSummaryList`](../../doc/models/paginated-evolution-chain-summary-list.md).

## Example Usage

```java
evolutionApi.evolutionChainListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Evolution Chain Retrieve

Evolution chains are essentially family trees. They start with the lowest stage within a family and detail evolution conditions for each as well as Pokémon they can evolve into up through the hierarchy.

```java
CompletableFuture<ApiResponse<EvolutionChainDetail>> evolutionChainRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`EvolutionChainDetail`](../../doc/models/evolution-chain-detail.md).

## Example Usage

```java
String id = "id0";

evolutionApi.evolutionChainRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Evolution Trigger List

Evolution triggers are the events and conditions that cause a Pokémon to evolve. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Methods_of_evolution) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedEvolutionTriggerSummaryList>> evolutionTriggerListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedEvolutionTriggerSummaryList`](../../doc/models/paginated-evolution-trigger-summary-list.md).

## Example Usage

```java
evolutionApi.evolutionTriggerListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Evolution Trigger Retrieve

Evolution triggers are the events and conditions that cause a Pokémon to evolve. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Methods_of_evolution) for greater detail.

```java
CompletableFuture<ApiResponse<EvolutionTriggerDetail>> evolutionTriggerRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`EvolutionTriggerDetail`](../../doc/models/evolution-trigger-detail.md).

## Example Usage

```java
String id = "id0";

evolutionApi.evolutionTriggerRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

