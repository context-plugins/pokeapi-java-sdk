
# Move Meta Ailment Detail

*This model accepts additional fields of type Object.*

## Structure

`MoveMetaAilmentDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Moves` | [`List<Move>`](../../doc/models/move.md) | Required, Read-only | - | List<Move> getMoves() | setMoves(List<Move> moves) |
| `Names` | [`List<MoveMetaAilmentName>`](../../doc/models/move-meta-ailment-name.md) | Required, Read-only | - | List<MoveMetaAilmentName> getNames() | setNames(List<MoveMetaAilmentName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.Move;
import co.pokeapi.models.MoveMetaAilmentDetail;
import co.pokeapi.models.MoveMetaAilmentName;
import java.io.IOException;
import java.util.Arrays;

MoveMetaAilmentDetail moveMetaAilmentDetail = new MoveMetaAilmentDetail.Builder(
    76,
    "name6",
    Arrays.asList(
        new Move.Builder(
            "thunder-punch",
            "https://pokeapi.co/api/v2/move/9/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new MoveMetaAilmentName.Builder(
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

