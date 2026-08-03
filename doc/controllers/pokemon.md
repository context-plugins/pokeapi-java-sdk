# Pokemon

Pokémon are the creatures that inhabit the world of the Pokémon games. They can be caught using Pokéballs and trained by battling with other Pokémon. Each Pokémon belongs to a specific species but may take on a variant which makes it differ from other Pokémon of the same species, such as base stats, available abilities and typings. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9mon_(species)) for greater detail.

Find more info here: [https://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9mon](https://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9mon)

```java
PokemonApi pokemonApi = client.getPokemonApi();
```

## Class Name

`PokemonApi`

## Methods

* [Ability List](../../doc/controllers/pokemon.md#ability-list)
* [Ability Retrieve](../../doc/controllers/pokemon.md#ability-retrieve)
* [Characteristic List](../../doc/controllers/pokemon.md#characteristic-list)
* [Characteristic Retrieve](../../doc/controllers/pokemon.md#characteristic-retrieve)
* [Egg Group List](../../doc/controllers/pokemon.md#egg-group-list)
* [Egg Group Retrieve](../../doc/controllers/pokemon.md#egg-group-retrieve)
* [Gender List](../../doc/controllers/pokemon.md#gender-list)
* [Gender Retrieve](../../doc/controllers/pokemon.md#gender-retrieve)
* [Growth Rate List](../../doc/controllers/pokemon.md#growth-rate-list)
* [Growth Rate Retrieve](../../doc/controllers/pokemon.md#growth-rate-retrieve)
* [Move Damage Class List](../../doc/controllers/pokemon.md#move-damage-class-list)
* [Move Damage Class Retrieve](../../doc/controllers/pokemon.md#move-damage-class-retrieve)
* [Nature List](../../doc/controllers/pokemon.md#nature-list)
* [Nature Retrieve](../../doc/controllers/pokemon.md#nature-retrieve)
* [Pokemon List](../../doc/controllers/pokemon.md#pokemon-list)
* [Pokemon Retrieve](../../doc/controllers/pokemon.md#pokemon-retrieve)
* [Pokemon Color List](../../doc/controllers/pokemon.md#pokemon-color-list)
* [Pokemon Color Retrieve](../../doc/controllers/pokemon.md#pokemon-color-retrieve)
* [Pokemon Form List](../../doc/controllers/pokemon.md#pokemon-form-list)
* [Pokemon Form Retrieve](../../doc/controllers/pokemon.md#pokemon-form-retrieve)
* [Pokemon Habitat List](../../doc/controllers/pokemon.md#pokemon-habitat-list)
* [Pokemon Habitat Retrieve](../../doc/controllers/pokemon.md#pokemon-habitat-retrieve)
* [Pokemon Shape List](../../doc/controllers/pokemon.md#pokemon-shape-list)
* [Pokemon Shape Retrieve](../../doc/controllers/pokemon.md#pokemon-shape-retrieve)
* [Pokemon Species List](../../doc/controllers/pokemon.md#pokemon-species-list)
* [Pokemon Species Retrieve](../../doc/controllers/pokemon.md#pokemon-species-retrieve)
* [Pokeathlon Stat List](../../doc/controllers/pokemon.md#pokeathlon-stat-list)
* [Pokeathlon Stat Retrieve](../../doc/controllers/pokemon.md#pokeathlon-stat-retrieve)
* [Stat List](../../doc/controllers/pokemon.md#stat-list)
* [Stat Retrieve](../../doc/controllers/pokemon.md#stat-retrieve)
* [Type List](../../doc/controllers/pokemon.md#type-list)
* [Type Retrieve](../../doc/controllers/pokemon.md#type-retrieve)


# Ability List

Abilities provide passive effects for Pokémon in battle or in the overworld. Pokémon have multiple possible abilities but can have only one ability at a time. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Ability) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedAbilitySummaryList>> abilityListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedAbilitySummaryList`](../../doc/models/paginated-ability-summary-list.md).

## Example Usage

```java
pokemonApi.abilityListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Ability Retrieve

Abilities provide passive effects for Pokémon in battle or in the overworld. Pokémon have multiple possible abilities but can have only one ability at a time. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Ability) for greater detail.

```java
CompletableFuture<ApiResponse<AbilityDetail>> abilityRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AbilityDetail`](../../doc/models/ability-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.abilityRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Characteristic List

Characteristics indicate which stat contains a Pokémon's highest IV. A Pokémon's Characteristic is determined by the remainder of its highest IV divided by 5 (gene_modulo). Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Characteristic) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedCharacteristicSummaryList>> characteristicListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedCharacteristicSummaryList`](../../doc/models/paginated-characteristic-summary-list.md).

## Example Usage

```java
pokemonApi.characteristicListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Characteristic Retrieve

Characteristics indicate which stat contains a Pokémon's highest IV. A Pokémon's Characteristic is determined by the remainder of its highest IV divided by 5 (gene_modulo). Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Characteristic) for greater detail.

```java
CompletableFuture<ApiResponse<CharacteristicDetail>> characteristicRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CharacteristicDetail`](../../doc/models/characteristic-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.characteristicRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Egg Group List

Egg Groups are categories which determine which Pokémon are able to interbreed. Pokémon may belong to either one or two Egg Groups. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Egg_Group) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedEggGroupSummaryList>> eggGroupListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedEggGroupSummaryList`](../../doc/models/paginated-egg-group-summary-list.md).

## Example Usage

```java
pokemonApi.eggGroupListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Egg Group Retrieve

Egg Groups are categories which determine which Pokémon are able to interbreed. Pokémon may belong to either one or two Egg Groups. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Egg_Group) for greater detail.

```java
CompletableFuture<ApiResponse<EggGroupDetail>> eggGroupRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`EggGroupDetail`](../../doc/models/egg-group-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.eggGroupRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Gender List

Genders were introduced in Generation II for the purposes of breeding Pokémon but can also result in visual differences or even different evolutionary lines. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Gender) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedGenderSummaryList>> genderListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedGenderSummaryList`](../../doc/models/paginated-gender-summary-list.md).

## Example Usage

```java
pokemonApi.genderListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Gender Retrieve

Genders were introduced in Generation II for the purposes of breeding Pokémon but can also result in visual differences or even different evolutionary lines. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Gender) for greater detail.

```java
CompletableFuture<ApiResponse<GenderDetail>> genderRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GenderDetail`](../../doc/models/gender-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.genderRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Growth Rate List

Growth rates are the speed with which Pokémon gain levels through experience. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Experience) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedGrowthRateSummaryList>> growthRateListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedGrowthRateSummaryList`](../../doc/models/paginated-growth-rate-summary-list.md).

## Example Usage

```java
pokemonApi.growthRateListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Growth Rate Retrieve

Growth rates are the speed with which Pokémon gain levels through experience. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Experience) for greater detail.

```java
CompletableFuture<ApiResponse<GrowthRateDetail>> growthRateRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GrowthRateDetail`](../../doc/models/growth-rate-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.growthRateRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Damage Class List

Damage classes moves can have, e.g. physical, special, or non-damaging.

```java
CompletableFuture<ApiResponse<PaginatedMoveDamageClassSummaryList>> moveDamageClassListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedMoveDamageClassSummaryList`](../../doc/models/paginated-move-damage-class-summary-list.md).

## Example Usage

```java
pokemonApi.moveDamageClassListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Move Damage Class Retrieve

Damage classes moves can have, e.g. physical, special, or non-damaging.

```java
CompletableFuture<ApiResponse<MoveDamageClassDetail>> moveDamageClassRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MoveDamageClassDetail`](../../doc/models/move-damage-class-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.moveDamageClassRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Nature List

Natures influence how a Pokémon's stats grow. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Nature) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedNatureSummaryList>> natureListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedNatureSummaryList`](../../doc/models/paginated-nature-summary-list.md).

## Example Usage

```java
pokemonApi.natureListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Nature Retrieve

Natures influence how a Pokémon's stats grow. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Nature) for greater detail.

```java
CompletableFuture<ApiResponse<NatureDetail>> natureRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`NatureDetail`](../../doc/models/nature-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.natureRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon List

Pokémon are the creatures that inhabit the world of the Pokémon games. They can be caught using Pokéballs and trained by battling with other Pokémon. Each Pokémon belongs to a specific species but may take on a variant which makes it differ from other Pokémon of the same species, such as base stats, available abilities and typings. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9mon_(species)) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedPokemonSummaryList>> pokemonListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedPokemonSummaryList`](../../doc/models/paginated-pokemon-summary-list.md).

## Example Usage

```java
pokemonApi.pokemonListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Retrieve

Pokémon are the creatures that inhabit the world of the Pokémon games. They can be caught using Pokéballs and trained by battling with other Pokémon. Each Pokémon belongs to a specific species but may take on a variant which makes it differ from other Pokémon of the same species, such as base stats, available abilities and typings. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9mon_(species)) for greater detail.

```java
CompletableFuture<ApiResponse<PokemonDetail>> pokemonRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PokemonDetail`](../../doc/models/pokemon-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.pokemonRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Color List

Colors used for sorting Pokémon in a Pokédex. The color listed in the Pokédex is usually the color most apparent or covering each Pokémon's body. No orange category exists; Pokémon that are primarily orange are listed as red or brown.

```java
CompletableFuture<ApiResponse<PaginatedPokemonColorSummaryList>> pokemonColorListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedPokemonColorSummaryList`](../../doc/models/paginated-pokemon-color-summary-list.md).

## Example Usage

```java
pokemonApi.pokemonColorListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Color Retrieve

Colors used for sorting Pokémon in a Pokédex. The color listed in the Pokédex is usually the color most apparent or covering each Pokémon's body. No orange category exists; Pokémon that are primarily orange are listed as red or brown.

```java
CompletableFuture<ApiResponse<PokemonColorDetail>> pokemonColorRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PokemonColorDetail`](../../doc/models/pokemon-color-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.pokemonColorRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Form List

Some Pokémon may appear in one of multiple, visually different forms. These differences are purely cosmetic. For variations within a Pokémon species, which do differ in more than just visuals, the 'Pokémon' entity is used to represent such a variety.

```java
CompletableFuture<ApiResponse<PaginatedPokemonFormSummaryList>> pokemonFormListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedPokemonFormSummaryList`](../../doc/models/paginated-pokemon-form-summary-list.md).

## Example Usage

```java
pokemonApi.pokemonFormListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Form Retrieve

Some Pokémon may appear in one of multiple, visually different forms. These differences are purely cosmetic. For variations within a Pokémon species, which do differ in more than just visuals, the 'Pokémon' entity is used to represent such a variety.

```java
CompletableFuture<ApiResponse<PokemonFormDetail>> pokemonFormRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PokemonFormDetail`](../../doc/models/pokemon-form-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.pokemonFormRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Habitat List

Habitats are generally different terrain Pokémon can be found in but can also be areas designated for rare or legendary Pokémon.

```java
CompletableFuture<ApiResponse<PaginatedPokemonHabitatSummaryList>> pokemonHabitatListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedPokemonHabitatSummaryList`](../../doc/models/paginated-pokemon-habitat-summary-list.md).

## Example Usage

```java
pokemonApi.pokemonHabitatListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Habitat Retrieve

Habitats are generally different terrain Pokémon can be found in but can also be areas designated for rare or legendary Pokémon.

```java
CompletableFuture<ApiResponse<PokemonHabitatDetail>> pokemonHabitatRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PokemonHabitatDetail`](../../doc/models/pokemon-habitat-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.pokemonHabitatRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Shape List

Shapes used for sorting Pokémon in a Pokédex.

```java
CompletableFuture<ApiResponse<PaginatedPokemonShapeSummaryList>> pokemonShapeListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedPokemonShapeSummaryList`](../../doc/models/paginated-pokemon-shape-summary-list.md).

## Example Usage

```java
pokemonApi.pokemonShapeListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Shape Retrieve

Shapes used for sorting Pokémon in a Pokédex.

```java
CompletableFuture<ApiResponse<PokemonShapeDetail>> pokemonShapeRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PokemonShapeDetail`](../../doc/models/pokemon-shape-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.pokemonShapeRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Species List

A Pokémon Species forms the basis for at least one Pokémon. Attributes of a Pokémon species are shared across all varieties of Pokémon within the species. A good example is Wormadam; Wormadam is the species which can be found in three different varieties, Wormadam-Trash, Wormadam-Sandy and Wormadam-Plant.

```java
CompletableFuture<ApiResponse<PaginatedPokemonSpeciesSummaryList>> pokemonSpeciesListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedPokemonSpeciesSummaryList`](../../doc/models/paginated-pokemon-species-summary-list.md).

## Example Usage

```java
pokemonApi.pokemonSpeciesListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokemon Species Retrieve

A Pokémon Species forms the basis for at least one Pokémon. Attributes of a Pokémon species are shared across all varieties of Pokémon within the species. A good example is Wormadam; Wormadam is the species which can be found in three different varieties, Wormadam-Trash, Wormadam-Sandy and Wormadam-Plant.

```java
CompletableFuture<ApiResponse<PokemonSpeciesDetail>> pokemonSpeciesRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PokemonSpeciesDetail`](../../doc/models/pokemon-species-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.pokemonSpeciesRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokeathlon Stat List

Pokeathlon Stats are different attributes of a Pokémon's performance in Pokéathlons. In Pokéathlons, competitions happen on different courses; one for each of the different Pokéathlon stats. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9athlon) for greater detail.

```java
CompletableFuture<ApiResponse<PaginatedPokeathlonStatSummaryList>> pokeathlonStatListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedPokeathlonStatSummaryList`](../../doc/models/paginated-pokeathlon-stat-summary-list.md).

## Example Usage

```java
pokemonApi.pokeathlonStatListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Pokeathlon Stat Retrieve

Pokeathlon Stats are different attributes of a Pokémon's performance in Pokéathlons. In Pokéathlons, competitions happen on different courses; one for each of the different Pokéathlon stats. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9athlon) for greater detail.

```java
CompletableFuture<ApiResponse<PokeathlonStatDetail>> pokeathlonStatRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PokeathlonStatDetail`](../../doc/models/pokeathlon-stat-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.pokeathlonStatRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Stat List

Stats determine certain aspects of battles. Each Pokémon has a value for each stat which grows as they gain levels and can be altered momentarily by effects in battles.

```java
CompletableFuture<ApiResponse<PaginatedStatSummaryList>> statListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedStatSummaryList`](../../doc/models/paginated-stat-summary-list.md).

## Example Usage

```java
pokemonApi.statListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Stat Retrieve

Stats determine certain aspects of battles. Each Pokémon has a value for each stat which grows as they gain levels and can be altered momentarily by effects in battles.

```java
CompletableFuture<ApiResponse<StatDetail>> statRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`StatDetail`](../../doc/models/stat-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.statRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Type List

Types are properties for Pokémon and their moves. Each type has three properties: which types of Pokémon it is super effective against, which types of Pokémon it is not very effective against, and which types of Pokémon it is completely ineffective against.

```java
CompletableFuture<ApiResponse<PaginatedTypeSummaryList>> typeListAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaginatedTypeSummaryList`](../../doc/models/paginated-type-summary-list.md).

## Example Usage

```java
pokemonApi.typeListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Type Retrieve

Types are properties for Pokémon and their moves. Each type has three properties: which types of Pokémon it is super effective against, which types of Pokémon it is not very effective against, and which types of Pokémon it is completely ineffective against.

```java
CompletableFuture<ApiResponse<TypeDetail>> typeRetrieveAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | This parameter can be a string or an integer. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TypeDetail`](../../doc/models/type-detail.md).

## Example Usage

```java
String id = "id0";

pokemonApi.typeRetrieveAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

