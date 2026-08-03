
# Encounter Details 1

*This model accepts additional fields of type Object.*

## Structure

`EncounterDetails1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Chance` | `double` | Required | - | double getChance() | setChance(double chance) |
| `ConditionValues` | [`List<ConditionValues>`](../../doc/models/condition-values.md) | Required | - | List<ConditionValues> getConditionValues() | setConditionValues(List<ConditionValues> conditionValues) |
| `MaxLevel` | `double` | Required | - | double getMaxLevel() | setMaxLevel(double maxLevel) |
| `Method` | [`Method`](../../doc/models/method.md) | Required | - | Method getMethod() | setMethod(Method method) |
| `MinLevel` | `double` | Required | - | double getMinLevel() | setMinLevel(double minLevel) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ConditionValues;
import co.pokeapi.models.EncounterDetails1;
import co.pokeapi.models.Method;
import java.io.IOException;
import java.util.Arrays;

EncounterDetails1 encounterDetails1 = new EncounterDetails1.Builder(
    100D,
    Arrays.asList(
        new ConditionValues.Builder(
            "slot2-sapphire",
            "https://pokeapi.co/api/v2/encounter-condition-value/10/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    10D,
    new Method.Builder(
        "surf",
        "https://pokeapi.co/api/v2/encounter-method/5/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    10D
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

