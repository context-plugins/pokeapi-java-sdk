
# Pokemon Encounter 1

*This model accepts additional fields of type Object.*

## Structure

`PokemonEncounter1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BaseScore` | `int` | Required | - | int getBaseScore() | setBaseScore(int baseScore) |
| `PokemonSpecies` | [`PokemonSpecies`](../../doc/models/pokemon-species.md) | Required | - | PokemonSpecies getPokemonSpecies() | setPokemonSpecies(PokemonSpecies pokemonSpecies) |
| `Rate` | `int` | Required | - | int getRate() | setRate(int rate) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.PokemonEncounter1;
import co.pokeapi.models.PokemonSpecies;
import java.io.IOException;

PokemonEncounter1 pokemonEncounter1 = new PokemonEncounter1.Builder(
    50,
    new PokemonSpecies.Builder(
        "bulbasaur",
        "https://pokeapi.co/api/v2/pokemon-species/1/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    30
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

