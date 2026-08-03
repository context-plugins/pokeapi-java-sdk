
# Item Game Index

*This model accepts additional fields of type Object.*

## Structure

`ItemGameIndex`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GameIndex` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getGameIndex() | setGameIndex(int gameIndex) |
| `Generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - | GenerationSummary getGeneration() | setGeneration(GenerationSummary generation) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.GenerationSummary;
import co.pokeapi.models.ItemGameIndex;
import java.io.IOException;

ItemGameIndex itemGameIndex = new ItemGameIndex.Builder(
    12,
    new GenerationSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

