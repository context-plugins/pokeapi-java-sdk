# Utility

```java
UtilityApi utilityApi = client.getUtilityApi();
```

## Class Name

`UtilityApi`

## Methods

* [Meta Retrieve](../../doc/controllers/utility.md#meta-retrieve)
* [Language List](../../doc/controllers/utility.md#language-list)
* [Language Retrieve](../../doc/controllers/utility.md#language-retrieve)


# Meta Retrieve

Returns metadata about the current deployed version of the API, including the git commit hash, deploy date, and tag (if any).

```java
CompletableFuture<ApiResponse<ApiV2MetaResponse>> metaRetrieveAsync()
```

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ApiV2MetaResponse`](../../doc/models/api-v2-meta-response.md).

## Example Usage

```java
utilityApi.metaRetrieveAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Language List

Languages for translations of API resource information.

```java
CompletableFuture<ApiResponse<PaginatedLanguageSummaryList>> languageListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedLanguageSummaryList`](../../doc/models/paginated-language-summary-list.md).

## Example Usage

```java
utilityApi.languageListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Language Retrieve

Languages for translations of API resource information.

```java
CompletableFuture<ApiResponse<LanguageDetail>> languageRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`LanguageDetail`](../../doc/models/language-detail.md).

## Example Usage

```java
String id = "id0";

utilityApi.languageRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

