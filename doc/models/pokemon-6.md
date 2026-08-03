
# Pokemon 6

*This model accepts additional fields of type Object.*

## Structure

`Pokemon6`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | The name of the pokemon | String getName() | setName(String name) |
| `Url` | `String` | Optional | The URL to get more information about the pokemon | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Pokemon6;
import java.io.IOException;

Pokemon6 pokemon6 = new Pokemon6.Builder()
    .name("sandshrew")
    .url("https://pokeapi.co/api/v2/pokemon/27/")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

