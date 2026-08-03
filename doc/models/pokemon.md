
# Pokemon

*This model accepts additional fields of type Object.*

## Structure

`Pokemon`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IsHidden` | `boolean` | Required | - | boolean getIsHidden() | setIsHidden(boolean isHidden) |
| `Slot` | `int` | Required | - | int getSlot() | setSlot(int slot) |
| `Pokemon` | [`Pokemon1`](../../doc/models/pokemon-1.md) | Required | - | Pokemon1 getPokemon() | setPokemon(Pokemon1 pokemon) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Pokemon;
import co.pokeapi.models.Pokemon1;
import java.io.IOException;

Pokemon pokemon = new Pokemon.Builder(
    false,
    3,
    new Pokemon1.Builder(
        "gloom",
        "https://pokeapi.co/api/v2/pokemon/44/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

