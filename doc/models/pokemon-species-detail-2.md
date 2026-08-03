
# Pokemon Species Detail 2

*This model accepts additional fields of type Object.*

## Structure

`PokemonSpeciesDetail2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Rate` | `int` | Required | - | int getRate() | setRate(int rate) |
| `PokemonSpecies` | [`PokemonSpecies`](../../doc/models/pokemon-species.md) | Required | - | PokemonSpecies getPokemonSpecies() | setPokemonSpecies(PokemonSpecies pokemonSpecies) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.PokemonSpecies;
import co.pokeapi.models.PokemonSpeciesDetail2;
import java.io.IOException;

PokemonSpeciesDetail2 pokemonSpeciesDetail2 = new PokemonSpeciesDetail2.Builder(
    1,
    new PokemonSpecies.Builder(
        "bulbasaur",
        "https://pokeapi.co/api/v2/pokemon-species/1/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

