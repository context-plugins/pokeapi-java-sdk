
# Move Battle Style Detail

*This model accepts additional fields of type Object.*

## Structure

`MoveBattleStyleDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Names` | [`List<MoveBattleStyleName>`](../../doc/models/move-battle-style-name.md) | Required, Read-only | - | List<MoveBattleStyleName> getNames() | setNames(List<MoveBattleStyleName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.MoveBattleStyleDetail;
import co.pokeapi.models.MoveBattleStyleName;
import java.io.IOException;
import java.util.Arrays;

MoveBattleStyleDetail moveBattleStyleDetail = new MoveBattleStyleDetail.Builder(
    72,
    "name0",
    Arrays.asList(
        new MoveBattleStyleName.Builder(
            "name0",
            new LanguageSummary.Builder(
                "name2",
                "url6"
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

