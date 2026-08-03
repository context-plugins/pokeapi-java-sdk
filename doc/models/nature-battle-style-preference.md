
# Nature Battle Style Preference

*This model accepts additional fields of type Object.*

## Structure

`NatureBattleStylePreference`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LowHpPreference` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getLowHpPreference() | setLowHpPreference(int lowHpPreference) |
| `HighHpPreference` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getHighHpPreference() | setHighHpPreference(int highHpPreference) |
| `MoveBattleStyle` | [`MoveBattleStyleSummary`](../../doc/models/move-battle-style-summary.md) | Required | - | MoveBattleStyleSummary getMoveBattleStyle() | setMoveBattleStyle(MoveBattleStyleSummary moveBattleStyle) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.MoveBattleStyleSummary;
import co.pokeapi.models.NatureBattleStylePreference;
import java.io.IOException;

NatureBattleStylePreference natureBattleStylePreference = new NatureBattleStylePreference.Builder(
    112,
    80,
    new MoveBattleStyleSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

