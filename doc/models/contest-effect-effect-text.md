
# Contest Effect Effect Text

*This model accepts additional fields of type Object.*

## Structure

`ContestEffectEffectText`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Effect` | `String` | Required | **Constraints**: *Maximum Length*: `6000` | String getEffect() | setEffect(String effect) |
| `Language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - | LanguageSummary getLanguage() | setLanguage(LanguageSummary language) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ContestEffectEffectText;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;

ContestEffectEffectText contestEffectEffectText = new ContestEffectEffectText.Builder(
    "effect0",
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

