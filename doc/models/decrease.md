
# Decrease

*This model accepts additional fields of type Object.*

## Structure

`Decrease`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MaxChange` | `int` | Required | **Constraints**: `<= -1` | int getMaxChange() | setMaxChange(int maxChange) |
| `Nature` | [`Nature`](../../doc/models/nature.md) | Required | - | Nature getNature() | setNature(Nature nature) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Decrease;
import co.pokeapi.models.Nature;
import java.io.IOException;

Decrease decrease = new Decrease.Builder(
    -1,
    new Nature.Builder(
        "hardy",
        "https://pokeapi.co/api/v2/nature/1/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

