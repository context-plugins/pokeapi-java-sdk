
# Stat Change

*This model accepts additional fields of type Object.*

## Structure

`StatChange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Change` | `int` | Required | - | int getChange() | setChange(int change) |
| `Stat` | [`Stat`](../../doc/models/stat.md) | Required | - | Stat getStat() | setStat(Stat stat) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Stat;
import co.pokeapi.models.StatChange;
import java.io.IOException;

StatChange statChange = new StatChange.Builder(
    2,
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

