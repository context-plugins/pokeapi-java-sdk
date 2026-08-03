
# Pokemon Species Flavor Text

*This model accepts additional fields of type Object.*

## Structure

`PokemonSpeciesFlavorText`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FlavorText` | `String` | Required | - | String getFlavorText() | setFlavorText(String flavorText) |
| `Language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - | LanguageSummary getLanguage() | setLanguage(LanguageSummary language) |
| `Version` | [`VersionSummary`](../../doc/models/version-summary.md) | Required | - | VersionSummary getVersion() | setVersion(VersionSummary version) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.PokemonSpeciesFlavorText;
import co.pokeapi.models.VersionSummary;
import java.io.IOException;

PokemonSpeciesFlavorText pokemonSpeciesFlavorText = new PokemonSpeciesFlavorText.Builder(
    "flavor_text0",
    new LanguageSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new VersionSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

