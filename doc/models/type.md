
# Type

*This model accepts additional fields of type Object.*

## Structure

`Type`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Slot` | `int` | Required | - | int getSlot() | setSlot(int slot) |
| `Type` | [`Type1`](../../doc/models/type-1.md) | Required | - | Type1 getType() | setType(Type1 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Type;
import co.pokeapi.models.Type1;
import java.io.IOException;

Type type = new Type.Builder(
    1,
    new Type1.Builder(
        "ghost",
        "https://pokeapi.co/api/v2/type/8/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

