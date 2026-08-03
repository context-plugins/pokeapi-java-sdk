
# Language Detail

*This model accepts additional fields of type Object.*

## Structure

`LanguageDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Official` | `Boolean` | Optional | - | Boolean getOfficial() | setOfficial(Boolean official) |
| `Iso639` | `String` | Required | **Constraints**: *Maximum Length*: `10` | String getIso639() | setIso639(String iso639) |
| `Iso3166` | `String` | Required | **Constraints**: *Maximum Length*: `2` | String getIso3166() | setIso3166(String iso3166) |
| `Names` | [`List<LanguageName>`](../../doc/models/language-name.md) | Required, Read-only | - | List<LanguageName> getNames() | setNames(List<LanguageName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageDetail;
import co.pokeapi.models.LanguageName;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

LanguageDetail languageDetail = new LanguageDetail.Builder(
    20,
    "name4",
    "iso6396",
    "iso31664",
    Arrays.asList(
        new LanguageName.Builder(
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
    )
)
.official(false)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

