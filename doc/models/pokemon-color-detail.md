
# Pokemon Color Detail

*This model accepts additional fields of type Object.*

## Structure

`PokemonColorDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Names` | [`List<PokemonColorName>`](../../doc/models/pokemon-color-name.md) | Required, Read-only | - | List<PokemonColorName> getNames() | setNames(List<PokemonColorName> names) |
| `PokemonSpecies` | [`List<PokemonSpeciesSummary>`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - | List<PokemonSpeciesSummary> getPokemonSpecies() | setPokemonSpecies(List<PokemonSpeciesSummary> pokemonSpecies) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.PokemonColorDetail;
import co.pokeapi.models.PokemonColorName;
import co.pokeapi.models.PokemonSpeciesSummary;
import java.io.IOException;
import java.util.Arrays;

PokemonColorDetail pokemonColorDetail = new PokemonColorDetail.Builder(
    124,
    "name4",
    Arrays.asList(
        new PokemonColorName.Builder(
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

