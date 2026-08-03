
# Baby Trigger For

*This model accepts additional fields of type Object.*

## Structure

`BabyTriggerFor`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Url` | `String` | Required | - | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.BabyTriggerFor;
import java.io.IOException;

BabyTriggerFor babyTriggerFor = new BabyTriggerFor.Builder(
    "https://pokeapi.co/api/v2/evolution-chain/51/"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

