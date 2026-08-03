
# Contest Type Name

*This model accepts additional fields of type Object.*

## Structure

`ContestTypeName`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Color` | `String` | Required | **Constraints**: *Maximum Length*: `10` | String getColor() | setColor(String color) |
| `Language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - | LanguageSummary getLanguage() | setLanguage(LanguageSummary language) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ContestTypeName;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;

ContestTypeName contestTypeName = new ContestTypeName.Builder(
    "name8",
    "color2",
    new LanguageSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

