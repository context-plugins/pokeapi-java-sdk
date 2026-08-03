
# Move Change

*This model accepts additional fields of type Object.*

## Structure

`MoveChange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Accuracy` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getAccuracy() | setAccuracy(Integer accuracy) |
| `Power` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getPower() | setPower(Integer power) |
| `Pp` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getPp() | setPp(Integer pp) |
| `EffectChance` | `int` | Required | - | int getEffectChance() | setEffectChance(int effectChance) |
| `EffectEntries` | [`List<EffectEntry>`](../../doc/models/effect-entry.md) | Required, Read-only | - | List<EffectEntry> getEffectEntries() | setEffectEntries(List<EffectEntry> effectEntries) |
| `Type` | [`TypeSummary`](../../doc/models/type-summary.md) | Required | - | TypeSummary getType() | setType(TypeSummary type) |
| `VersionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - | VersionGroupSummary getVersionGroup() | setVersionGroup(VersionGroupSummary versionGroup) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EffectEntry;
import co.pokeapi.models.Language;
import co.pokeapi.models.MoveChange;
import co.pokeapi.models.TypeSummary;
import co.pokeapi.models.VersionGroupSummary;
import java.io.IOException;
import java.util.Arrays;

MoveChange moveChange = new MoveChange.Builder(
    122,
    Arrays.asList(
        new EffectEntry.Builder(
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
        .build()
    ),
    new TypeSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new VersionGroupSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.accuracy(112)
.power(122)
.pp(194)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

