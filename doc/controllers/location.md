# Location

Locations that can be visited within the games. Locations make up sizable portions of regions, like cities or routes.

Find more info here: [https://bulbapedia.bulbagarden.net/wiki/List_of_locations_by_index_number](https://bulbapedia.bulbagarden.net/wiki/List_of_locations_by_index_number)

```java
LocationApi locationApi = client.getLocationApi();
```

## Class Name

`LocationApi`

## Methods

* [Location List](../../doc/controllers/location.md#location-list)
* [Location Retrieve](../../doc/controllers/location.md#location-retrieve)
* [Location Area List](../../doc/controllers/location.md#location-area-list)
* [Location Area Retrieve](../../doc/controllers/location.md#location-area-retrieve)
* [Pal Park Area List](../../doc/controllers/location.md#pal-park-area-list)
* [Pal Park Area Retrieve](../../doc/controllers/location.md#pal-park-area-retrieve)
* [Region List](../../doc/controllers/location.md#region-list)
* [Region Retrieve](../../doc/controllers/location.md#region-retrieve)


# Location List

Locations that can be visited within the games. Locations make up sizable portions of regions, like cities or routes.

```java
CompletableFuture<ApiResponse<PaginatedLocationSummaryList>> locationListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedLocationSummaryList`](../../doc/models/paginated-location-summary-list.md).

## Example Usage

```java
locationApi.locationListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Location Retrieve

Locations that can be visited within the games. Locations make up sizable portions of regions, like cities or routes.

```java
CompletableFuture<ApiResponse<LocationDetail>> locationRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`LocationDetail`](../../doc/models/location-detail.md).

## Example Usage

```java
String id = "id0";

locationApi.locationRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Location Area List

Location areas are sections of areas, such as floors in a building or cave. Each area has its own set of possible Pokémon encounters.

```java
CompletableFuture<ApiResponse<PaginatedLocationAreaSummaryList>> locationAreaListAsync(
    final Integer limit,
    final Integer offset)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `Integer` | Query, Optional | Number of results to return per page. |
| `offset` | `Integer` | Query, Optional | The initial index from which to return the results. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedLocationAreaSummaryList`](../../doc/models/paginated-location-area-summary-list.md).

## Example Usage

```java
locationApi.locationAreaListAsync(null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Location Area Retrieve

Location areas are sections of areas, such as floors in a building or cave. Each area has its own set of possible Pokémon encounters.

```java
CompletableFuture<ApiResponse<LocationAreaDetail>> locationAreaRetrieveAsync(
    final int id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `int` | Template, Required | A unique integer value identifying this location area. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`LocationAreaDetail`](../../doc/models/location-area-detail.md).

## Example Usage

```java
int id = 112;

locationApi.locationAreaRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pal Park Area List

Areas used for grouping Pokémon encounters in Pal Park. They're like habitats that are specific to Pal Park.

```java
CompletableFuture<ApiResponse<PaginatedPalParkAreaSummaryList>> palParkAreaListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedPalParkAreaSummaryList`](../../doc/models/paginated-pal-park-area-summary-list.md).

## Example Usage

```java
locationApi.palParkAreaListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pal Park Area Retrieve

Areas used for grouping Pokémon encounters in Pal Park. They're like habitats that are specific to Pal Park.

```java
CompletableFuture<ApiResponse<PalParkAreaDetail>> palParkAreaRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PalParkAreaDetail`](../../doc/models/pal-park-area-detail.md).

## Example Usage

```java
String id = "id0";

locationApi.palParkAreaRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Region List

A region is an organized area of the Pokémon world. Most often, the main difference between regions is the species of Pokémon that can be encountered within them.

```java
CompletableFuture<ApiResponse<PaginatedRegionSummaryList>> regionListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedRegionSummaryList`](../../doc/models/paginated-region-summary-list.md).

## Example Usage

```java
locationApi.regionListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Region Retrieve

A region is an organized area of the Pokémon world. Most often, the main difference between regions is the species of Pokémon that can be encountered within them.

```java
CompletableFuture<ApiResponse<RegionDetail>> regionRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RegionDetail`](../../doc/models/region-detail.md).

## Example Usage

```java
String id = "id0";

locationApi.regionRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

