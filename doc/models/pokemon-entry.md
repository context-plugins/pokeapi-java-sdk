
# Pokemon Entry

*This model accepts additional fields of type Object.*

## Structure

`PokemonEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EntryNumber` | `int` | Required | - | int getEntryNumber() | setEntryNumber(int entryNumber) |
| `PokemonSpecies` | [`PokemonSpecies`](../../doc/models/pokemon-species.md) | Required | - | PokemonSpecies getPokemonSpecies() | setPokemonSpecies(PokemonSpecies pokemonSpecies) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.PokemonEntry;
import co.pokeapi.models.PokemonSpecies;
import java.io.IOException;

PokemonEntry pokemonEntry = new PokemonEntry.Builder(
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

