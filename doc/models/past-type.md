
# Past Type

*This model accepts additional fields of type Object.*

## Structure

`PastType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Generation` | [`Generation`](../../doc/models/generation.md) | Required | - | Generation getGeneration() | setGeneration(Generation generation) |
| `Types` | [`List<Type>`](../../doc/models/type.md) | Required | - | List<Type> getTypes() | setTypes(List<Type> types) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Generation;
import co.pokeapi.models.PastType;
import co.pokeapi.models.Type;
import co.pokeapi.models.Type1;
import java.io.IOException;
import java.util.Arrays;

PastType pastType = new PastType.Builder(
    new Generation.Builder(
        "generation-vi",
        "https://pokeapi.co/api/v2/generation/6/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new Type.Builder(
            1,
            new Type1.Builder(
                "ghost",
                "https://pokeapi.co/api/v2/type/8/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

