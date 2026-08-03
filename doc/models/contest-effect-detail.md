
# Contest Effect Detail

*This model accepts additional fields of type Object.*

## Structure

`ContestEffectDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Appeal` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getAppeal() | setAppeal(int appeal) |
| `Jam` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getJam() | setJam(int jam) |
| `EffectEntries` | [`List<ContestEffectEffectText>`](../../doc/models/contest-effect-effect-text.md) | Required, Read-only | - | List<ContestEffectEffectText> getEffectEntries() | setEffectEntries(List<ContestEffectEffectText> effectEntries) |
| `FlavorTextEntries` | [`List<ContestEffectFlavorText>`](../../doc/models/contest-effect-flavor-text.md) | Required, Read-only | - | List<ContestEffectFlavorText> getFlavorTextEntries() | setFlavorTextEntries(List<ContestEffectFlavorText> flavorTextEntries) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ContestEffectDetail;
import co.pokeapi.models.ContestEffectEffectText;
import co.pokeapi.models.ContestEffectFlavorText;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

ContestEffectDetail contestEffectDetail = new ContestEffectDetail.Builder(
    164,
    12,
    216,
    Arrays.asList(
        new ContestEffectEffectText.Builder(
            "effect8",
            new LanguageSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new ContestEffectFlavorText.Builder(
            "flavor_text8",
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
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

