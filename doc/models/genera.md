
# Genera

*This model accepts additional fields of type Object.*

## Structure

`Genera`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Genus` | `String` | Required | - | String getGenus() | setGenus(String genus) |
| `Language` | [`Language`](../../doc/models/language.md) | Required | - | Language getLanguage() | setLanguage(Language language) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Genera;
import co.pokeapi.models.Language;
import java.io.IOException;

Genera genera = new Genera.Builder(
    "Seed Pokémon",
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

