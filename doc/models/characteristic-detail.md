
# Characteristic Detail

*This model accepts additional fields of type Object.*

## Structure

`CharacteristicDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `GeneModulo` | `int` | Required | - | int getGeneModulo() | setGeneModulo(int geneModulo) |
| `PossibleValues` | `List<Integer>` | Required, Read-only | - | List<Integer> getPossibleValues() | setPossibleValues(List<Integer> possibleValues) |
| `HighestStat` | [`StatSummary`](../../doc/models/stat-summary.md) | Required | - | StatSummary getHighestStat() | setHighestStat(StatSummary highestStat) |
| `Descriptions` | [`List<CharacteristicDescription>`](../../doc/models/characteristic-description.md) | Required, Read-only | - | List<CharacteristicDescription> getDescriptions() | setDescriptions(List<CharacteristicDescription> descriptions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.CharacteristicDescription;
import co.pokeapi.models.CharacteristicDetail;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.StatSummary;
import java.io.IOException;
import java.util.Arrays;

CharacteristicDetail characteristicDetail = new CharacteristicDetail.Builder(
    248,
    92,
    Arrays.asList(
        0,
        5,
        10,
        15,
        20,
        25,
        30
    ),
    new StatSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new CharacteristicDescription.Builder(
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
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

