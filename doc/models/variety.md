
# Variety

*This model accepts additional fields of type Object.*

## Structure

`Variety`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IsDefault` | `boolean` | Required | - | boolean getIsDefault() | setIsDefault(boolean isDefault) |
| `Pokemon` | [`Pokemon1`](../../doc/models/pokemon-1.md) | Required | - | Pokemon1 getPokemon() | setPokemon(Pokemon1 pokemon) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Pokemon1;
import co.pokeapi.models.Variety;
import java.io.IOException;

Variety variety = new Variety.Builder(
    false,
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

