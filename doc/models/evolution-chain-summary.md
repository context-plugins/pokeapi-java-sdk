
# Evolution Chain Summary

*This model accepts additional fields of type Object.*

## Structure

`EvolutionChainSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Url` | `String` | Required, Read-only | - | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EvolutionChainSummary;
import java.io.IOException;

EvolutionChainSummary evolutionChainSummary = new EvolutionChainSummary.Builder(
    "url6"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

