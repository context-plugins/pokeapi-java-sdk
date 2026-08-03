
# Move Damage Class Detail

*This model accepts additional fields of type Object.*

## Structure

`MoveDamageClassDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Descriptions` | [`List<MoveDamageClassDescription>`](../../doc/models/move-damage-class-description.md) | Required, Read-only | - | List<MoveDamageClassDescription> getDescriptions() | setDescriptions(List<MoveDamageClassDescription> descriptions) |
| `Moves` | [`List<MoveSummary>`](../../doc/models/move-summary.md) | Required, Read-only | - | List<MoveSummary> getMoves() | setMoves(List<MoveSummary> moves) |
| `Names` | [`List<MoveDamageClassName>`](../../doc/models/move-damage-class-name.md) | Required, Read-only | - | List<MoveDamageClassName> getNames() | setNames(List<MoveDamageClassName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.MoveDamageClassDescription;
import co.pokeapi.models.MoveDamageClassDetail;
import co.pokeapi.models.MoveDamageClassName;
import co.pokeapi.models.MoveSummary;
import java.io.IOException;
import java.util.Arrays;

MoveDamageClassDetail moveDamageClassDetail = new MoveDamageClassDetail.Builder(
    196,
    "name2",
    Arrays.asList(
        new MoveDamageClassDescription.Builder(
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
        new MoveDamageClassName.Builder(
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

