
# Move Learn Method Detail

*This model accepts additional fields of type Object.*

## Structure

`MoveLearnMethodDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Names` | [`List<MoveLearnMethodName>`](../../doc/models/move-learn-method-name.md) | Required, Read-only | - | List<MoveLearnMethodName> getNames() | setNames(List<MoveLearnMethodName> names) |
| `Descriptions` | [`List<MoveLearnMethodDescription>`](../../doc/models/move-learn-method-description.md) | Required, Read-only | - | List<MoveLearnMethodDescription> getDescriptions() | setDescriptions(List<MoveLearnMethodDescription> descriptions) |
| `VersionGroups` | [`List<VersionGroup>`](../../doc/models/version-group.md) | Required, Read-only | - | List<VersionGroup> getVersionGroups() | setVersionGroups(List<VersionGroup> versionGroups) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.MoveLearnMethodDescription;
import co.pokeapi.models.MoveLearnMethodDetail;
import co.pokeapi.models.MoveLearnMethodName;
import co.pokeapi.models.VersionGroup;
import java.io.IOException;
import java.util.Arrays;

MoveLearnMethodDetail moveLearnMethodDetail = new MoveLearnMethodDetail.Builder(
    248,
    "name0",
    Arrays.asList(
        new MoveLearnMethodName.Builder(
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
    ),
    Arrays.asList(
        new MoveLearnMethodDescription.Builder(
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
        new VersionGroup.Builder(
            "1",
            "url0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

