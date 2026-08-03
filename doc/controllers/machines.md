# Machines

Machines are the representation of items that teach moves to Pokémon. They vary from version to version, so it is not certain that one specific TM or HM corresponds to a single Machine.

Find more info here: [https://bulbapedia.bulbagarden.net/wiki/TM](https://bulbapedia.bulbagarden.net/wiki/TM)

```java
MachinesApi machinesApi = client.getMachinesApi();
```

## Class Name

`MachinesApi`

## Methods

* [Machine List](../../doc/controllers/machines.md#machine-list)
* [Machine Retrieve](../../doc/controllers/machines.md#machine-retrieve)


# Machine List

Machines are the representation of items that teach moves to Pokémon. They vary from version to version, so it is not certain that one specific TM or HM corresponds to a single Machine.

```java
CompletableFuture<ApiResponse<PaginatedMachineSummaryList>> machineListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedMachineSummaryList`](../../doc/models/paginated-machine-summary-list.md).

## Example Usage

```java
machinesApi.machineListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Machine Retrieve

Machines are the representation of items that teach moves to Pokémon. They vary from version to version, so it is not certain that one specific TM or HM corresponds to a single Machine.

```java
CompletableFuture<ApiResponse<MachineDetail>> machineRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MachineDetail`](../../doc/models/machine-detail.md).

## Example Usage

```java
String id = "id0";

machinesApi.machineRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

