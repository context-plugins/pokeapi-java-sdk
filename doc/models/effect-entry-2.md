
# Effect Entry 2

*This model accepts additional fields of type Object.*

## Structure

`EffectEntry2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Effect` | `String` | Required | - | String getEffect() | setEffect(String effect) |
| `Language` | [`Language`](../../doc/models/language.md) | Required | - | Language getLanguage() | setLanguage(Language language) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EffectEntry2;
import co.pokeapi.models.Language;
import java.io.IOException;

EffectEntry2 effectEntry2 = new EffectEntry2.Builder(
    "Hits Pokémon under the effects of dig and fly.",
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

