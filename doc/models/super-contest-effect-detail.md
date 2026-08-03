
# Super Contest Effect Detail

*This model accepts additional fields of type Object.*

## Structure

`SuperContestEffectDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Appeal` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getAppeal() | setAppeal(int appeal) |
| `FlavorTextEntries` | [`List<SuperContestEffectFlavorText>`](../../doc/models/super-contest-effect-flavor-text.md) | Required, Read-only | - | List<SuperContestEffectFlavorText> getFlavorTextEntries() | setFlavorTextEntries(List<SuperContestEffectFlavorText> flavorTextEntries) |
| `Moves` | [`List<MoveSummary>`](../../doc/models/move-summary.md) | Required, Read-only | - | List<MoveSummary> getMoves() | setMoves(List<MoveSummary> moves) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.MoveSummary;
import co.pokeapi.models.SuperContestEffectDetail;
import co.pokeapi.models.SuperContestEffectFlavorText;
import java.io.IOException;
import java.util.Arrays;

SuperContestEffectDetail superContestEffectDetail = new SuperContestEffectDetail.Builder(
    72,
    176,
    Arrays.asList(
        new SuperContestEffectFlavorText.Builder(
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
    ),
    Arrays.asList(
        new MoveSummary.Builder(
            "name4",
            "url8"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

