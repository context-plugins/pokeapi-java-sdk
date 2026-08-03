
# Move 2

*This model accepts additional fields of type Object.*

## Structure

`Move2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Move` | [`Move`](../../doc/models/move.md) | Required | - | Move getMove() | setMove(Move move) |
| `VersionGroupDetails` | [`List<VersionGroupDetail2>`](../../doc/models/version-group-detail-2.md) | Required | - | List<VersionGroupDetail2> getVersionGroupDetails() | setVersionGroupDetails(List<VersionGroupDetail2> versionGroupDetails) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Move;
import co.pokeapi.models.Move2;
import co.pokeapi.models.MoveLearnMethod;
import co.pokeapi.models.VersionGroup;
import co.pokeapi.models.VersionGroupDetail2;
import java.io.IOException;
import java.util.Arrays;

Move2 move2 = new Move2.Builder(
    new Move.Builder(
        "thunder-punch",
        "https://pokeapi.co/api/v2/move/9/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new VersionGroupDetail2.Builder(
            1,
            new MoveLearnMethod.Builder(
                "level-up",
                "https://pokeapi.co/api/v2/move-learn-method/1/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            new VersionGroup.Builder(
                "1",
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

