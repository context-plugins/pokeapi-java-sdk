
# Encounter Condition Value Detail

*This model accepts additional fields of type Object.*

## Structure

`EncounterConditionValueDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Condition` | [`EncounterConditionSummary`](../../doc/models/encounter-condition-summary.md) | Required | - | EncounterConditionSummary getCondition() | setCondition(EncounterConditionSummary condition) |
| `Names` | [`List<EncounterConditionValueName>`](../../doc/models/encounter-condition-value-name.md) | Required, Read-only | - | List<EncounterConditionValueName> getNames() | setNames(List<EncounterConditionValueName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EncounterConditionSummary;
import co.pokeapi.models.EncounterConditionValueDetail;
import co.pokeapi.models.EncounterConditionValueName;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

EncounterConditionValueDetail encounterConditionValueDetail = new EncounterConditionValueDetail.Builder(
    130,
    "name2",
    new EncounterConditionSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new EncounterConditionValueName.Builder(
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

