
# Stat 1

*This model accepts additional fields of type Object.*

## Structure

`Stat1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BaseStat` | `int` | Required | - | int getBaseStat() | setBaseStat(int baseStat) |
| `Effort` | `int` | Required | - | int getEffort() | setEffort(int effort) |
| `Stat` | [`Stat`](../../doc/models/stat.md) | Required | - | Stat getStat() | setStat(Stat stat) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Stat;
import co.pokeapi.models.Stat1;
import java.io.IOException;

Stat1 stat1 = new Stat1.Builder(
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
.build();
```

