
# Encounter Condition Detail

*This model accepts additional fields of type Object.*

## Structure

`EncounterConditionDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Values` | [`List<EncounterConditionValueSummary>`](../../doc/models/encounter-condition-value-summary.md) | Required, Read-only | - | List<EncounterConditionValueSummary> getValues() | setValues(List<EncounterConditionValueSummary> values) |
| `Names` | [`List<EncounterConditionName>`](../../doc/models/encounter-condition-name.md) | Required, Read-only | - | List<EncounterConditionName> getNames() | setNames(List<EncounterConditionName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EncounterConditionDetail;
import co.pokeapi.models.EncounterConditionName;
import co.pokeapi.models.EncounterConditionValueSummary;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

EncounterConditionDetail encounterConditionDetail = new EncounterConditionDetail.Builder(
    240,
    "name6",
    Arrays.asList(
        new EncounterConditionValueSummary.Builder(
            "name0",
            "url4"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new EncounterConditionName.Builder(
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

