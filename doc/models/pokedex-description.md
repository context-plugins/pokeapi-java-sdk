
# Pokedex Description

*This model accepts additional fields of type Object.*

## Structure

`PokedexDescription`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Optional | **Constraints**: *Maximum Length*: `2000` | String getDescription() | setDescription(String description) |
| `Language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - | LanguageSummary getLanguage() | setLanguage(LanguageSummary language) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.PokedexDescription;
import java.io.IOException;

PokedexDescription pokedexDescription = new PokedexDescription.Builder(
    new LanguageSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.description("description8")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

