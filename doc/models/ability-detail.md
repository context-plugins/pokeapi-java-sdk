
# Ability Detail

*This model accepts additional fields of type Object.*

## Structure

`AbilityDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `IsMainSeries` | `Boolean` | Optional | - | Boolean getIsMainSeries() | setIsMainSeries(Boolean isMainSeries) |
| `Generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - | GenerationSummary getGeneration() | setGeneration(GenerationSummary generation) |
| `Names` | [`List<AbilityName>`](../../doc/models/ability-name.md) | Required, Read-only | - | List<AbilityName> getNames() | setNames(List<AbilityName> names) |
| `EffectEntries` | [`List<AbilityEffectText>`](../../doc/models/ability-effect-text.md) | Required, Read-only | - | List<AbilityEffectText> getEffectEntries() | setEffectEntries(List<AbilityEffectText> effectEntries) |
| `EffectChanges` | [`List<AbilityChange>`](../../doc/models/ability-change.md) | Required, Read-only | - | List<AbilityChange> getEffectChanges() | setEffectChanges(List<AbilityChange> effectChanges) |
| `FlavorTextEntries` | [`List<AbilityFlavorText>`](../../doc/models/ability-flavor-text.md) | Required, Read-only | - | List<AbilityFlavorText> getFlavorTextEntries() | setFlavorTextEntries(List<AbilityFlavorText> flavorTextEntries) |
| `Pokemon` | [`List<Pokemon>`](../../doc/models/pokemon.md) | Required, Read-only | - | List<Pokemon> getPokemon() | setPokemon(List<Pokemon> pokemon) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AbilityChange;
import co.pokeapi.models.AbilityChangeEffectText;
import co.pokeapi.models.AbilityDetail;
import co.pokeapi.models.AbilityEffectText;
import co.pokeapi.models.AbilityFlavorText;
import co.pokeapi.models.AbilityName;
import co.pokeapi.models.GenerationSummary;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.Pokemon;
import co.pokeapi.models.Pokemon1;
import co.pokeapi.models.VersionGroupSummary;
import java.io.IOException;
import java.util.Arrays;

AbilityDetail abilityDetail = new AbilityDetail.Builder(
    82,
    "name8",
    new GenerationSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new AbilityName.Builder(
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
    ),
    Arrays.asList(
        new AbilityEffectText.Builder(
            "effect8",
            "short_effect8",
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
        new AbilityChange.Builder(
            new VersionGroupSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            Arrays.asList(
                new AbilityChangeEffectText.Builder(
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
            )
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new AbilityFlavorText.Builder(
            "flavor_text8",
            new LanguageSummary.Builder(
                "name2",
                "url6"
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
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Pokemon.Builder(
            false,
            3,
            new Pokemon1.Builder(
                "gloom",
                "https://pokeapi.co/api/v2/pokemon/44/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.isMainSeries(false)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

