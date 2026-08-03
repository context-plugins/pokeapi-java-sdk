
# Trigger Condition

*This model accepts additional fields of type Object.*

## Structure

`TriggerCondition`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Trigger` | `String` | Required | - | String getTrigger() | setTrigger(String trigger) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Url` | `String` | Required | - | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.TriggerCondition;
import java.io.IOException;

TriggerCondition triggerCondition = new TriggerCondition.Builder(
    "held-item",
    "venusaurite",
    "https://pokeapi.co/api/v2/item/698/"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

