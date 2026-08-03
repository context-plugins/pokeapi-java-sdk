
# Sprites

*This model accepts additional fields of type Object.*

## Structure

`Sprites`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Default` | `String` | Required | - | String getDefault() | setDefault(String mDefault) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Sprites;
import java.io.IOException;

Sprites sprites = new Sprites.Builder(
    "https://pokeapi.co/media/sprites/items/master-ball.png"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

