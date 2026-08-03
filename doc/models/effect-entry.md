
# Effect Entry

*This model accepts additional fields of type Object.*

## Structure

`EffectEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Effect` | `String` | Required | - | String getEffect() | setEffect(String effect) |
| `ShortEffect` | `String` | Required | - | String getShortEffect() | setShortEffect(String shortEffect) |
| `Language` | [`Language`](../../doc/models/language.md) | Required | - | Language getLanguage() | setLanguage(Language language) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EffectEntry;
import co.pokeapi.models.Language;
import java.io.IOException;

EffectEntry effectEntry = new EffectEntry.Builder(
    "Inflicts regular damage.",
    "Inflicts regular damage with no additional effect.",
    new Language.Builder(
        "en",
        "https://pokeapi.co/api/v2/language/9/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

