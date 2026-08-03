
# Machine Detail

*This model accepts additional fields of type Object.*

## Structure

`MachineDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Item` | [`ItemSummary`](../../doc/models/item-summary.md) | Required | - | ItemSummary getItem() | setItem(ItemSummary item) |
| `VersionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - | VersionGroupSummary getVersionGroup() | setVersionGroup(VersionGroupSummary versionGroup) |
| `Move` | [`MoveSummary`](../../doc/models/move-summary.md) | Required | - | MoveSummary getMove() | setMove(MoveSummary move) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ItemSummary;
import co.pokeapi.models.MachineDetail;
import co.pokeapi.models.MoveSummary;
import co.pokeapi.models.VersionGroupSummary;
import java.io.IOException;

MachineDetail machineDetail = new MachineDetail.Builder(
    188,
    new ItemSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new VersionGroupSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new MoveSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

