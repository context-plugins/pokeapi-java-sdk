
# Version Detail

Should have a link to Version Group info but the Circular
dependency and compilation order fight eachother and I'm
not sure how to add anything other than a hyperlink

*This model accepts additional fields of type Object.*

## Structure

`VersionDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Names` | [`List<VersionName>`](../../doc/models/version-name.md) | Required, Read-only | - | List<VersionName> getNames() | setNames(List<VersionName> names) |
| `VersionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - | VersionGroupSummary getVersionGroup() | setVersionGroup(VersionGroupSummary versionGroup) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.VersionDetail;
import co.pokeapi.models.VersionGroupSummary;
import co.pokeapi.models.VersionName;
import java.io.IOException;
import java.util.Arrays;

VersionDetail versionDetail = new VersionDetail.Builder(
    232,
    "name2",
    Arrays.asList(
        new VersionName.Builder(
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
    new VersionGroupSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

