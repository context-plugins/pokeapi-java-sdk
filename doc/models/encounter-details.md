
# Encounter Details

*This model accepts additional fields of type Object.*

## Structure

`EncounterDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MinLevel` | `int` | Required | - | int getMinLevel() | setMinLevel(int minLevel) |
| `MaxLevel` | `int` | Required | - | int getMaxLevel() | setMaxLevel(int maxLevel) |
| `ConditionValues` | [`ConditionValues`](../../doc/models/condition-values.md) | Optional | - | ConditionValues getConditionValues() | setConditionValues(ConditionValues conditionValues) |
| `Chance` | `int` | Required | - | int getChance() | setChance(int chance) |
| `Method` | [`Method`](../../doc/models/method.md) | Required | - | Method getMethod() | setMethod(Method method) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ConditionValues;
import co.pokeapi.models.EncounterDetails;
import co.pokeapi.models.Method;
import java.io.IOException;

EncounterDetails encounterDetails = new EncounterDetails.Builder(
    20,
    30,
    60,
    new Method.Builder(
        "surf",
        "https://pokeapi.co/api/v2/encounter-method/5/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.conditionValues(new ConditionValues.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

