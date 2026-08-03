
# Move Target Detail

*This model accepts additional fields of type Object.*

## Structure

`MoveTargetDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Descriptions` | [`List<MoveTargetDescription>`](../../doc/models/move-target-description.md) | Required, Read-only | - | List<MoveTargetDescription> getDescriptions() | setDescriptions(List<MoveTargetDescription> descriptions) |
| `Moves` | [`List<MoveSummary>`](../../doc/models/move-summary.md) | Required, Read-only | - | List<MoveSummary> getMoves() | setMoves(List<MoveSummary> moves) |
| `Names` | [`List<MoveTargetName>`](../../doc/models/move-target-name.md) | Required, Read-only | - | List<MoveTargetName> getNames() | setNames(List<MoveTargetName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.MoveSummary;
import co.pokeapi.models.MoveTargetDescription;
import co.pokeapi.models.MoveTargetDetail;
import co.pokeapi.models.MoveTargetName;
import java.io.IOException;
import java.util.Arrays;

MoveTargetDetail moveTargetDetail = new MoveTargetDetail.Builder(
    164,
    "name4",
    Arrays.asList(
        new MoveTargetDescription.Builder(
            new LanguageSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .description("description8")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new MoveSummary.Builder(
            "name4",
            "url8"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new MoveTargetName.Builder(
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

