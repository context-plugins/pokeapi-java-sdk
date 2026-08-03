
# Berry

*This model accepts additional fields of type Object.*

## Structure

`Berry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Potency` | `int` | Required | - | int getPotency() | setPotency(int potency) |
| `Berry` | [`Berry1`](../../doc/models/berry-1.md) | Required | - | Berry1 getBerry() | setBerry(Berry1 berry) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Berry;
import co.pokeapi.models.Berry1;
import java.io.IOException;

Berry berry = new Berry.Builder(
    10,
    new Berry1.Builder()
        .name("rowap")
        .url("https://pokeapi.co/api/v2/berry/64/")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

