
# Growth Rate Detail

*This model accepts additional fields of type Object.*

## Structure

`GrowthRateDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Formula` | `String` | Required | **Constraints**: *Maximum Length*: `500` | String getFormula() | setFormula(String formula) |
| `Descriptions` | [`List<GrowthRateDescription>`](../../doc/models/growth-rate-description.md) | Required, Read-only | - | List<GrowthRateDescription> getDescriptions() | setDescriptions(List<GrowthRateDescription> descriptions) |
| `Levels` | [`List<Experience>`](../../doc/models/experience.md) | Required, Read-only | - | List<Experience> getLevels() | setLevels(List<Experience> levels) |
| `PokemonSpecies` | [`List<PokemonSpeciesSummary>`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - | List<PokemonSpeciesSummary> getPokemonSpecies() | setPokemonSpecies(List<PokemonSpeciesSummary> pokemonSpecies) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Experience;
import co.pokeapi.models.GrowthRateDescription;
import co.pokeapi.models.GrowthRateDetail;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.PokemonSpeciesSummary;
import java.io.IOException;
import java.util.Arrays;

GrowthRateDetail growthRateDetail = new GrowthRateDetail.Builder(
    0,
    "name0",
    "formula6",
    Arrays.asList(
        new GrowthRateDescription.Builder(
            new LanguageSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .description("description8")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Experience.Builder(
            152,
            178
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

