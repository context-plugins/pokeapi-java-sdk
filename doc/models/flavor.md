
# Flavor

*This model accepts additional fields of type Object.*

## Structure

`Flavor`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Potency` | `int` | Required | - | int getPotency() | setPotency(int potency) |
| `Flavor` | [`Flavor1`](../../doc/models/flavor-1.md) | Required | - | Flavor1 getFlavor() | setFlavor(Flavor1 flavor) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Flavor;
import co.pokeapi.models.Flavor1;
import java.io.IOException;

Flavor flavor = new Flavor.Builder(
    10,
    new Flavor1.Builder()
        .name("spicy")
        .url("https://pokeapi.co/api/v2/berry-flavor/1/")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

