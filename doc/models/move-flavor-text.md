
# Move Flavor Text

*This model accepts additional fields of type Object.*

## Structure

`MoveFlavorText`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FlavorText` | `String` | Required | - | String getFlavorText() | setFlavorText(String flavorText) |
| `Language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - | LanguageSummary getLanguage() | setLanguage(LanguageSummary language) |
| `VersionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - | VersionGroupSummary getVersionGroup() | setVersionGroup(VersionGroupSummary versionGroup) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.MoveFlavorText;
import co.pokeapi.models.VersionGroupSummary;
import java.io.IOException;

MoveFlavorText moveFlavorText = new MoveFlavorText.Builder(
    "flavor_text2",
    new LanguageSummary.Builder(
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
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

