
# Pokemon 5

*This model accepts additional fields of type Object.*

## Structure

`Pokemon5`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Slot` | `Integer` | Optional | - | Integer getSlot() | setSlot(Integer slot) |
| `Pokemon` | [`Pokemon6`](../../doc/models/pokemon-6.md) | Optional | - | Pokemon6 getPokemon() | setPokemon(Pokemon6 pokemon) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Pokemon5;
import co.pokeapi.models.Pokemon6;
import java.io.IOException;

Pokemon5 pokemon5 = new Pokemon5.Builder()
    .slot(1)
    .pokemon(new Pokemon6.Builder()
        .name("name0")
        .url("url4")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

