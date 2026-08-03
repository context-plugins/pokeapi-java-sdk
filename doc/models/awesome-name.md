
# Awesome Name

*This model accepts additional fields of type Object.*

## Structure

`AwesomeName`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AwesomeName` | `String` | Required | - | String getAwesomeName() | setAwesomeName(String awesomeName) |
| `Language` | [`Language`](../../doc/models/language.md) | Required | - | Language getLanguage() | setLanguage(Language language) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AwesomeName;
import co.pokeapi.models.Language;
import java.io.IOException;

AwesomeName awesomeName = new AwesomeName.Builder(
    "Pomaceous",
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

