
# Sprites 3

*This model accepts additional fields of type Object.*

## Structure

`Sprites3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `NameIcon` | `String` | Optional | - | String getNameIcon() | setNameIcon(String nameIcon) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Sprites3;
import java.io.IOException;

Sprites3 sprites3 = new Sprites3.Builder()
    .nameIcon("name-icon6")
.additionalProperty("colosseum", ApiHelper.deserialize("{\"name_icon\":\"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/colosseum/1.png\"}"))
    .build();
```

