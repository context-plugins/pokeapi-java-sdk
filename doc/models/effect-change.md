
# Effect Change

*This model accepts additional fields of type Object.*

## Structure

`EffectChange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EffectEntries` | [`List<EffectEntry2>`](../../doc/models/effect-entry-2.md) | Required | - | List<EffectEntry2> getEffectEntries() | setEffectEntries(List<EffectEntry2> effectEntries) |
| `VersionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - | VersionGroup getVersionGroup() | setVersionGroup(VersionGroup versionGroup) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EffectChange;
import co.pokeapi.models.EffectEntry2;
import co.pokeapi.models.Language;
import co.pokeapi.models.VersionGroup;
import java.io.IOException;
import java.util.Arrays;

EffectChange effectChange = new EffectChange.Builder(
    Arrays.asList(
        new EffectEntry2.Builder(
            "Hits Pokémon under the effects of dig and fly.",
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
    new VersionGroup.Builder(
        "1",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

