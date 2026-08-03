
# Pokemon Stat

*This model accepts additional fields of type Object.*

## Structure

`PokemonStat`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BaseStat` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getBaseStat() | setBaseStat(int baseStat) |
| `Effort` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getEffort() | setEffort(int effort) |
| `Stat` | [`StatSummary`](../../doc/models/stat-summary.md) | Required | - | StatSummary getStat() | setStat(StatSummary stat) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.PokemonStat;
import co.pokeapi.models.StatSummary;
import java.io.IOException;

PokemonStat pokemonStat = new PokemonStat.Builder(
    0,
    248,
    new StatSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

