
# Experience

*This model accepts additional fields of type Object.*

## Structure

`Experience`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Level` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getLevel() | setLevel(int level) |
| `Experience` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getExperience() | setExperience(int experience) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Experience;
import java.io.IOException;

Experience experience = new Experience.Builder(
    230,
    0
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

