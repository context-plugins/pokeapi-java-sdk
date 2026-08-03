
# Move Meta Category Detail

*This model accepts additional fields of type Object.*

## Structure

`MoveMetaCategoryDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Descriptions` | [`List<MoveMetaCategoryDescription>`](../../doc/models/move-meta-category-description.md) | Required, Read-only | - | List<MoveMetaCategoryDescription> getDescriptions() | setDescriptions(List<MoveMetaCategoryDescription> descriptions) |
| `Moves` | [`List<Move>`](../../doc/models/move.md) | Required, Read-only | - | List<Move> getMoves() | setMoves(List<Move> moves) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.Move;
import co.pokeapi.models.MoveMetaCategoryDescription;
import co.pokeapi.models.MoveMetaCategoryDetail;
import java.io.IOException;
import java.util.Arrays;

MoveMetaCategoryDetail moveMetaCategoryDetail = new MoveMetaCategoryDetail.Builder(
    118,
    "name6",
    Arrays.asList(
        new MoveMetaCategoryDescription.Builder(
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
        new Move.Builder(
            "thunder-punch",
            "https://pokeapi.co/api/v2/move/9/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

