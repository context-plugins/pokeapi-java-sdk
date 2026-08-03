
# Flavor 1

*This model accepts additional fields of type Object.*

## Structure

`Flavor1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | The name of the flavor | String getName() | setName(String name) |
| `Url` | `String` | Optional | The URL to get more information about the flavor | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Flavor1;
import java.io.IOException;

Flavor1 flavor1 = new Flavor1.Builder()
    .name("spicy")
    .url("https://pokeapi.co/api/v2/berry-flavor/1/")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

