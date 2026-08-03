
# Machine

*This model accepts additional fields of type Object.*

## Structure

`Machine`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Machine` | `String` | Required | - | String getMachine() | setMachine(String machine) |
| `VersionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - | VersionGroup getVersionGroup() | setVersionGroup(VersionGroup versionGroup) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Machine;
import co.pokeapi.models.VersionGroup;
import java.io.IOException;

Machine machine = new Machine.Builder(
    "https://pokeapi.co/api/v2/machine/1/",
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

