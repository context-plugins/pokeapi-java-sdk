
# Move Detail

*This model accepts additional fields of type Object.*

## Structure

`MoveDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Accuracy` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getAccuracy() | setAccuracy(Integer accuracy) |
| `EffectChance` | `int` | Required | - | int getEffectChance() | setEffectChance(int effectChance) |
| `Pp` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getPp() | setPp(Integer pp) |
| `Priority` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getPriority() | setPriority(Integer priority) |
| `Power` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getPower() | setPower(Integer power) |
| `ContestCombos` | [`ContestCombos`](../../doc/models/contest-combos.md) | Required, Read-only | - | ContestCombos getContestCombos() | setContestCombos(ContestCombos contestCombos) |
| `ContestType` | [`ContestTypeSummary`](../../doc/models/contest-type-summary.md) | Required | - | ContestTypeSummary getContestType() | setContestType(ContestTypeSummary contestType) |
| `ContestEffect` | [`ContestEffectSummary`](../../doc/models/contest-effect-summary.md) | Required | - | ContestEffectSummary getContestEffect() | setContestEffect(ContestEffectSummary contestEffect) |
| `DamageClass` | [`MoveDamageClassSummary`](../../doc/models/move-damage-class-summary.md) | Required | - | MoveDamageClassSummary getDamageClass() | setDamageClass(MoveDamageClassSummary damageClass) |
| `EffectEntries` | [`List<EffectEntry>`](../../doc/models/effect-entry.md) | Required, Read-only | - | List<EffectEntry> getEffectEntries() | setEffectEntries(List<EffectEntry> effectEntries) |
| `EffectChanges` | [`List<EffectChange>`](../../doc/models/effect-change.md) | Required, Read-only | - | List<EffectChange> getEffectChanges() | setEffectChanges(List<EffectChange> effectChanges) |
| `Generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - | GenerationSummary getGeneration() | setGeneration(GenerationSummary generation) |
| `Meta` | [`MoveMeta`](../../doc/models/move-meta.md) | Required, Read-only | - | MoveMeta getMeta() | setMeta(MoveMeta meta) |
| `Names` | [`List<MoveName>`](../../doc/models/move-name.md) | Required, Read-only | - | List<MoveName> getNames() | setNames(List<MoveName> names) |
| `PastValues` | [`List<MoveChange>`](../../doc/models/move-change.md) | Required, Read-only | - | List<MoveChange> getPastValues() | setPastValues(List<MoveChange> pastValues) |
| `StatChanges` | [`List<StatChange>`](../../doc/models/stat-change.md) | Required, Read-only | - | List<StatChange> getStatChanges() | setStatChanges(List<StatChange> statChanges) |
| `SuperContestEffect` | [`SuperContestEffectSummary`](../../doc/models/super-contest-effect-summary.md) | Required | - | SuperContestEffectSummary getSuperContestEffect() | setSuperContestEffect(SuperContestEffectSummary superContestEffect) |
| `Target` | [`MoveTargetSummary`](../../doc/models/move-target-summary.md) | Required | - | MoveTargetSummary getTarget() | setTarget(MoveTargetSummary target) |
| `Type` | [`TypeSummary`](../../doc/models/type-summary.md) | Required | - | TypeSummary getType() | setType(TypeSummary type) |
| `Machines` | [`List<Machine1>`](../../doc/models/machine-1.md) | Required, Read-only | - | List<Machine1> getMachines() | setMachines(List<Machine1> machines) |
| `FlavorTextEntries` | [`List<MoveFlavorText>`](../../doc/models/move-flavor-text.md) | Required, Read-only | - | List<MoveFlavorText> getFlavorTextEntries() | setFlavorTextEntries(List<MoveFlavorText> flavorTextEntries) |
| `LearnedByPokemon` | [`List<LearnedByPokemon>`](../../doc/models/learned-by-pokemon.md) | Required, Read-only | - | List<LearnedByPokemon> getLearnedByPokemon() | setLearnedByPokemon(List<LearnedByPokemon> learnedByPokemon) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ContestCombos;
import co.pokeapi.models.ContestEffectSummary;
import co.pokeapi.models.ContestTypeSummary;
import co.pokeapi.models.EffectChange;
import co.pokeapi.models.EffectEntry;
import co.pokeapi.models.EffectEntry2;
import co.pokeapi.models.GenerationSummary;
import co.pokeapi.models.Language;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.LearnedByPokemon;
import co.pokeapi.models.Machine1;
import co.pokeapi.models.Machine2;
import co.pokeapi.models.MoveChange;
import co.pokeapi.models.MoveDamageClassSummary;
import co.pokeapi.models.MoveDetail;
import co.pokeapi.models.MoveFlavorText;
import co.pokeapi.models.MoveMeta;
import co.pokeapi.models.MoveMetaAilmentSummary;
import co.pokeapi.models.MoveMetaCategorySummary;
import co.pokeapi.models.MoveName;
import co.pokeapi.models.MoveTargetSummary;
import co.pokeapi.models.Normal;
import co.pokeapi.models.Stat;
import co.pokeapi.models.StatChange;
import co.pokeapi.models.Super;
import co.pokeapi.models.SuperContestEffectSummary;
import co.pokeapi.models.TypeSummary;
import co.pokeapi.models.UseAfter;
import co.pokeapi.models.UseBefore;
import co.pokeapi.models.VersionGroup;
import co.pokeapi.models.VersionGroupSummary;
import java.io.IOException;
import java.util.Arrays;

MoveDetail moveDetail = new MoveDetail.Builder(
    54,
    "name4",
    138,
    new ContestCombos.Builder(
        new Normal.Builder(
            Arrays.asList(
                new UseBefore.Builder(
                    "fire-punch",
                    "https://pokeapi.co/api/v2/move/7/"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            ),
            Arrays.asList(
                new UseAfter.Builder(
                    "ice-punch",
                    "https://pokeapi.co/api/v2/move/8/"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        new Super.Builder(
            Arrays.asList(
                new UseBefore.Builder(
                    "fire-punch",
                    "https://pokeapi.co/api/v2/move/7/"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            ),
            Arrays.asList(
                new UseAfter.Builder(
                    "ice-punch",
                    "https://pokeapi.co/api/v2/move/8/"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new ContestTypeSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new ContestEffectSummary.Builder(
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new MoveDamageClassSummary.Builder(
        "name8",
        "url2"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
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
    Arrays.asList(
        new EffectChange.Builder(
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
        .build()
    ),
    new GenerationSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new MoveMeta.Builder(
        new MoveMetaAilmentSummary.Builder(
            "name2",
            "url6"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        new MoveMetaCategorySummary.Builder(
            "name2",
            "url6"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
    .minHits(38)
    .maxHits(176)
    .minTurns(142)
    .maxTurns(142)
    .drain(170)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new MoveName.Builder(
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
        new MoveChange.Builder(
            28,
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
        .accuracy(18)
        .power(28)
        .pp(32)
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new StatChange.Builder(
            2,
            new Stat.Builder(
                "attack",
                "https://pokeapi.co/api/v2/stat/1/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new SuperContestEffectSummary.Builder(
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new MoveTargetSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new TypeSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new Machine1.Builder(
            new Machine2.Builder(
                "https://pokeapi.co/api/v2/machine/1/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            new VersionGroup.Builder(
                "1",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new MoveFlavorText.Builder(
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
        new LearnedByPokemon.Builder(
            "clefairy",
            "https://pokeapi.co/api/v2/pokemon/35/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.accuracy(128)
.pp(178)
.priority(200)
.power(118)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

