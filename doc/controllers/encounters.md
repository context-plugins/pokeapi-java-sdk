# Encounters

```java
EncountersApi encountersApi = client.getEncountersApi();
```

## Class Name

`EncountersApi`

## Methods

* [Encounter Method List](../../doc/controllers/encounters.md#encounter-method-list)
* [Encounter Method Retrieve](../../doc/controllers/encounters.md#encounter-method-retrieve)
* [Encounter Condition List](../../doc/controllers/encounters.md#encounter-condition-list)
* [Encounter Condition Retrieve](../../doc/controllers/encounters.md#encounter-condition-retrieve)
* [Encounter Condition Value List](../../doc/controllers/encounters.md#encounter-condition-value-list)
* [Encounter Condition Value Retrieve](../../doc/controllers/encounters.md#encounter-condition-value-retrieve)
* [Pokemon Encounters Retrieve](../../doc/controllers/encounters.md#pokemon-encounters-retrieve)


# Encounter Method List

Methods by which the player might can encounter Pokémon in the wild, e.g., walking in tall grass. Check out Bulbapedia for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedEncounterMethodSummaryList>> encounterMethodListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedEncounterMethodSummaryList`](../../doc/models/paginated-encounter-method-summary-list.md).

## Example Usage

```java
encountersApi.encounterMethodListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Encounter Method Retrieve

Methods by which the player might can encounter Pokémon in the wild, e.g., walking in tall grass. Check out Bulbapedia for greater detail.

```java
CompletableFuture<ApiResponse<EncounterMethodDetail>> encounterMethodRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`EncounterMethodDetail`](../../doc/models/encounter-method-detail.md).

## Example Usage

```java
String id = "id0";

encountersApi.encounterMethodRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Encounter Condition List

Conditions which affect what pokemon might appear in the wild, e.g., day or night.

```java
CompletableFuture<ApiResponse<PaginatedEncounterConditionSummaryList>> encounterConditionListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedEncounterConditionSummaryList`](../../doc/models/paginated-encounter-condition-summary-list.md).

## Example Usage

```java
encountersApi.encounterConditionListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Encounter Condition Retrieve

Conditions which affect what pokemon might appear in the wild, e.g., day or night.

```java
CompletableFuture<ApiResponse<EncounterConditionDetail>> encounterConditionRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`EncounterConditionDetail`](../../doc/models/encounter-condition-detail.md).

## Example Usage

```java
String id = "id0";

encountersApi.encounterConditionRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Encounter Condition Value List

Encounter condition values are the various states that an encounter condition can have, i.e., time of day can be either day or night.

```java
CompletableFuture<ApiResponse<PaginatedEncounterConditionValueSummaryList>> encounterConditionValueListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedEncounterConditionValueSummaryList`](../../doc/models/paginated-encounter-condition-value-summary-list.md).

## Example Usage

```java
encountersApi.encounterConditionValueListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Encounter Condition Value Retrieve

Encounter condition values are the various states that an encounter condition can have, i.e., time of day can be either day or night.

```java
CompletableFuture<ApiResponse<EncounterConditionValueDetail>> encounterConditionValueRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`EncounterConditionValueDetail`](../../doc/models/encounter-condition-value-detail.md).

## Example Usage

```java
String id = "id0";

encountersApi.encounterConditionValueRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Encounters Retrieve

Handles Pokemon Encounters as a sub-resource.

```java
CompletableFuture<ApiResponse<List<ApiV2PokemonEncountersResponse>>> pokemonEncountersRetrieveAsync(
    final String pokemonId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pokemonId` | `String` | Template, Required | **Constraints**: *Pattern*: `^\d+$` |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`List<ApiV2PokemonEncountersResponse>`](../../doc/models/api-v2-pokemon-encounters-response.md).

## Example Usage

```java
String pokemonId = "pokemon_id6";

encountersApi.pokemonEncountersRetrieveAsync(pokemonId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

