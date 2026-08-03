
# Machine 1

*This model accepts additional fields of type Object.*

## Structure

`Machine1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Machine` | [`Machine2`](../../doc/models/machine-2.md) | Required | - | Machine2 getMachine() | setMachine(Machine2 machine) |
| `VersionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - | VersionGroup getVersionGroup() | setVersionGroup(VersionGroup versionGroup) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Machine1;
import co.pokeapi.models.Machine2;
import co.pokeapi.models.VersionGroup;
import java.io.IOException;

Machine1 machine1 = new Machine1.Builder(
    new Machine2.Builder(
        "https://pokeapi.co/api/v2/machine/1/"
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

