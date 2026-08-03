
# Normal

*This model accepts additional fields of type Object.*

## Structure

`Normal`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `UseBefore` | [`List<UseBefore>`](../../doc/models/use-before.md) | Required | - | List<UseBefore> getUseBefore() | setUseBefore(List<UseBefore> useBefore) |
| `UseAfter` | [`List<UseAfter>`](../../doc/models/use-after.md) | Required | - | List<UseAfter> getUseAfter() | setUseAfter(List<UseAfter> useAfter) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Normal;
import co.pokeapi.models.UseAfter;
import co.pokeapi.models.UseBefore;
import java.io.IOException;
import java.util.Arrays;

Normal normal = new Normal.Builder(
    Arrays.asList(
        new UseBefore.Builder(
            "fire-punch",
            "https://pokeapi.co/api/v2/move/7/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new UseAfter.Builder(
            "ice-punch",
            "https://pokeapi.co/api/v2/move/8/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

