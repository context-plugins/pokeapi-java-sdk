
# Super Contest Effect Summary

*This model accepts additional fields of type Object.*

## Structure

`SuperContestEffectSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Url` | `String` | Required, Read-only | - | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.SuperContestEffectSummary;
import java.io.IOException;

SuperContestEffectSummary superContestEffectSummary = new SuperContestEffectSummary.Builder(
    "url4"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

