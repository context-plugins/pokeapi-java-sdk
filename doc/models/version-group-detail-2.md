
# Version Group Detail 2

*This model accepts additional fields of type Object.*

## Structure

`VersionGroupDetail2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LevelLearnedAt` | `int` | Required | - | int getLevelLearnedAt() | setLevelLearnedAt(int levelLearnedAt) |
| `MoveLearnMethod` | [`MoveLearnMethod`](../../doc/models/move-learn-method.md) | Required | - | MoveLearnMethod getMoveLearnMethod() | setMoveLearnMethod(MoveLearnMethod moveLearnMethod) |
| `VersionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - | VersionGroup getVersionGroup() | setVersionGroup(VersionGroup versionGroup) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.MoveLearnMethod;
import co.pokeapi.models.VersionGroup;
import co.pokeapi.models.VersionGroupDetail2;
import java.io.IOException;

VersionGroupDetail2 versionGroupDetail2 = new VersionGroupDetail2.Builder(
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
.build();
```

