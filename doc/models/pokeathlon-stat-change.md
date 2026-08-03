
# Pokeathlon Stat Change

*This model accepts additional fields of type Object.*

## Structure

`PokeathlonStatChange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MaxChange` | `int` | Required | - | int getMaxChange() | setMaxChange(int maxChange) |
| `PokeathlonStat` | [`PokeathlonStat`](../../doc/models/pokeathlon-stat.md) | Required | - | PokeathlonStat getPokeathlonStat() | setPokeathlonStat(PokeathlonStat pokeathlonStat) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.PokeathlonStat;
import co.pokeapi.models.PokeathlonStatChange;
import java.io.IOException;

PokeathlonStatChange pokeathlonStatChange = new PokeathlonStatChange.Builder(
    1,
    new PokeathlonStat.Builder(
        "power",
        "https://pokeapi.co/api/v2/pokeathlon-stat/2/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

