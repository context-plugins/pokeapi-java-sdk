
# Past Ability

*This model accepts additional fields of type Object.*

## Structure

`PastAbility`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Abilities` | [`List<Ability>`](../../doc/models/ability.md) | Required | - | List<Ability> getAbilities() | setAbilities(List<Ability> abilities) |
| `Generation` | [`Generation`](../../doc/models/generation.md) | Required | - | Generation getGeneration() | setGeneration(Generation generation) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Ability;
import co.pokeapi.models.Ability1;
import co.pokeapi.models.Generation;
import co.pokeapi.models.PastAbility;
import java.io.IOException;
import java.util.Arrays;

PastAbility pastAbility = new PastAbility.Builder(
    Arrays.asList(
        new Ability.Builder(
            new Ability1.Builder(
                "sand-veil",
                "https://pokeapi.co/api/v2/ability/8/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            false,
            1
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new Generation.Builder(
        "generation-vi",
        "https://pokeapi.co/api/v2/generation/6/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

