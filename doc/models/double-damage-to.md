
# Double Damage To

*This model accepts additional fields of type Object.*

## Structure

`DoubleDamageTo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Url` | `String` | Required | - | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.DoubleDamageTo;
import java.io.IOException;

DoubleDamageTo doubleDamageTo = new DoubleDamageTo.Builder(
    "poison",
    "https://pokeapi.co/api/v2/type/4/"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

