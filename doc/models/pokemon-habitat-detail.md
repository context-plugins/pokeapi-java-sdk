
# Pokemon Habitat Detail

*This model accepts additional fields of type Object.*

## Structure

`PokemonHabitatDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Names` | [`List<PokemonHabitatName>`](../../doc/models/pokemon-habitat-name.md) | Required, Read-only | - | List<PokemonHabitatName> getNames() | setNames(List<PokemonHabitatName> names) |
| `PokemonSpecies` | [`List<PokemonSpeciesSummary>`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - | List<PokemonSpeciesSummary> getPokemonSpecies() | setPokemonSpecies(List<PokemonSpeciesSummary> pokemonSpecies) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.PokemonHabitatDetail;
import co.pokeapi.models.PokemonHabitatName;
import co.pokeapi.models.PokemonSpeciesSummary;
import java.io.IOException;
import java.util.Arrays;

PokemonHabitatDetail pokemonHabitatDetail = new PokemonHabitatDetail.Builder(
    100,
    "name8",
    Arrays.asList(
        new PokemonHabitatName.Builder(
            "name0",
            new LanguageSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new PokemonSpeciesSummary.Builder(
            "name4",
            "url8"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

