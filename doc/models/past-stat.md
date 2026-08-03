
# Past Stat

*This model accepts additional fields of type Object.*

## Structure

`PastStat`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Generation` | [`Generation`](../../doc/models/generation.md) | Required | - | Generation getGeneration() | setGeneration(Generation generation) |
| `Stats` | [`List<Stat1>`](../../doc/models/stat-1.md) | Required | - | List<Stat1> getStats() | setStats(List<Stat1> stats) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Generation;
import co.pokeapi.models.PastStat;
import co.pokeapi.models.Stat;
import co.pokeapi.models.Stat1;
import java.io.IOException;
import java.util.Arrays;

PastStat pastStat = new PastStat.Builder(
    new Generation.Builder(
        "generation-vi",
        "https://pokeapi.co/api/v2/generation/6/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new Stat1.Builder(
            45,
            0,
            new Stat.Builder(
                "attack",
                "https://pokeapi.co/api/v2/stat/1/"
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

