
# Pokeathlon Stat Detail

*This model accepts additional fields of type Object.*

## Structure

`PokeathlonStatDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `AffectingNatures` | [`AffectingNatures`](../../doc/models/affecting-natures.md) | Required, Read-only | - | AffectingNatures getAffectingNatures() | setAffectingNatures(AffectingNatures affectingNatures) |
| `Names` | [`List<PokeathlonStatName>`](../../doc/models/pokeathlon-stat-name.md) | Required, Read-only | - | List<PokeathlonStatName> getNames() | setNames(List<PokeathlonStatName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AffectingNatures;
import co.pokeapi.models.Decrease;
import co.pokeapi.models.Increase;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.Nature;
import co.pokeapi.models.PokeathlonStatDetail;
import co.pokeapi.models.PokeathlonStatName;
import java.io.IOException;
import java.util.Arrays;

PokeathlonStatDetail pokeathlonStatDetail = new PokeathlonStatDetail.Builder(
    76,
    "name4",
    new AffectingNatures.Builder(
        Arrays.asList(
            new Decrease.Builder(
                -1,
                new Nature.Builder(
                    "hardy",
                    "https://pokeapi.co/api/v2/nature/1/"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new Increase.Builder(
                2,
                new Nature.Builder(
                    "hardy",
                    "https://pokeapi.co/api/v2/nature/1/"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new PokeathlonStatName.Builder(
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
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

