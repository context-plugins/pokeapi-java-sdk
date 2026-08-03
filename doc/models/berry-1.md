
# Berry 1

*This model accepts additional fields of type Object.*

## Structure

`Berry1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | The name of the berry | String getName() | setName(String name) |
| `Url` | `String` | Optional | The URL to get more information about the berry | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Berry1;
import java.io.IOException;

Berry1 berry1 = new Berry1.Builder()
    .name("rowap")
    .url("https://pokeapi.co/api/v2/berry/64/")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

