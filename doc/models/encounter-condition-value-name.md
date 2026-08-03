
# Encounter Condition Value Name

*This model accepts additional fields of type Object.*

## Structure

`EncounterConditionValueName`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - | LanguageSummary getLanguage() | setLanguage(LanguageSummary language) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EncounterConditionValueName;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;

EncounterConditionValueName encounterConditionValueName = new EncounterConditionValueName.Builder(
    "name6",
    new LanguageSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

