
# Contest Effect Flavor Text

*This model accepts additional fields of type Object.*

## Structure

`ContestEffectFlavorText`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FlavorText` | `String` | Required | **Constraints**: *Maximum Length*: `500` | String getFlavorText() | setFlavorText(String flavorText) |
| `Language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - | LanguageSummary getLanguage() | setLanguage(LanguageSummary language) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ContestEffectFlavorText;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;

ContestEffectFlavorText contestEffectFlavorText = new ContestEffectFlavorText.Builder(
    "flavor_text0",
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

