
# Form Name

*This model accepts additional fields of type Object.*

## Structure

`FormName`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Language` | [`Language`](../../doc/models/language.md) | Required | - | Language getLanguage() | setLanguage(Language language) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.FormName;
import co.pokeapi.models.Language;
import java.io.IOException;

FormName formName = new FormName.Builder(
    new Language.Builder(
        "en",
        "https://pokeapi.co/api/v2/language/9/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    "Plant Cloak"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

