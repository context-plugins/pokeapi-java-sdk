
# Pokemon Detail

*This model accepts additional fields of type Object.*

## Structure

`PokemonDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `BaseExperience` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getBaseExperience() | setBaseExperience(Integer baseExperience) |
| `Height` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getHeight() | setHeight(Integer height) |
| `IsDefault` | `Boolean` | Optional | - | Boolean getIsDefault() | setIsDefault(Boolean isDefault) |
| `Order` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getOrder() | setOrder(Integer order) |
| `Weight` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getWeight() | setWeight(Integer weight) |
| `Abilities` | [`List<Ability>`](../../doc/models/ability.md) | Required, Read-only | - | List<Ability> getAbilities() | setAbilities(List<Ability> abilities) |
| `PastAbilities` | [`List<PastAbility>`](../../doc/models/past-ability.md) | Required, Read-only | - | List<PastAbility> getPastAbilities() | setPastAbilities(List<PastAbility> pastAbilities) |
| `Forms` | [`List<PokemonFormSummary>`](../../doc/models/pokemon-form-summary.md) | Required, Read-only | - | List<PokemonFormSummary> getForms() | setForms(List<PokemonFormSummary> forms) |
| `GameIndices` | [`List<PokemonGameIndex>`](../../doc/models/pokemon-game-index.md) | Required, Read-only | - | List<PokemonGameIndex> getGameIndices() | setGameIndices(List<PokemonGameIndex> gameIndices) |
| `HeldItems` | [`List<HeldItem1>`](../../doc/models/held-item-1.md) | Required, Read-only | - | List<HeldItem1> getHeldItems() | setHeldItems(List<HeldItem1> heldItems) |
| `LocationAreaEncounters` | `String` | Required, Read-only | - | String getLocationAreaEncounters() | setLocationAreaEncounters(String locationAreaEncounters) |
| `Moves` | [`List<Move2>`](../../doc/models/move-2.md) | Required, Read-only | - | List<Move2> getMoves() | setMoves(List<Move2> moves) |
| `Species` | [`PokemonSpeciesSummary`](../../doc/models/pokemon-species-summary.md) | Required | - | PokemonSpeciesSummary getSpecies() | setSpecies(PokemonSpeciesSummary species) |
| `Sprites` | [`Sprites1`](../../doc/models/sprites-1.md) | Required, Read-only | - | Sprites1 getSprites() | setSprites(Sprites1 sprites) |
| `Cries` | [`Cries`](../../doc/models/cries.md) | Required, Read-only | - | Cries getCries() | setCries(Cries cries) |
| `Stats` | [`List<PokemonStat>`](../../doc/models/pokemon-stat.md) | Required, Read-only | - | List<PokemonStat> getStats() | setStats(List<PokemonStat> stats) |
| `PastStats` | [`List<PastStat>`](../../doc/models/past-stat.md) | Required, Read-only | - | List<PastStat> getPastStats() | setPastStats(List<PastStat> pastStats) |
| `Types` | [`List<Type>`](../../doc/models/type.md) | Required, Read-only | - | List<Type> getTypes() | setTypes(List<Type> types) |
| `PastTypes` | [`List<PastType>`](../../doc/models/past-type.md) | Required, Read-only | - | List<PastType> getPastTypes() | setPastTypes(List<PastType> pastTypes) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Ability;
import co.pokeapi.models.Ability1;
import co.pokeapi.models.Cries;
import co.pokeapi.models.Generation;
import co.pokeapi.models.HeldItem1;
import co.pokeapi.models.Item;
import co.pokeapi.models.Move;
import co.pokeapi.models.Move2;
import co.pokeapi.models.MoveLearnMethod;
import co.pokeapi.models.PastAbility;
import co.pokeapi.models.PastStat;
import co.pokeapi.models.PastType;
import co.pokeapi.models.PokemonDetail;
import co.pokeapi.models.PokemonFormSummary;
import co.pokeapi.models.PokemonGameIndex;
import co.pokeapi.models.PokemonSpeciesSummary;
import co.pokeapi.models.PokemonStat;
import co.pokeapi.models.Sprites1;
import co.pokeapi.models.Stat;
import co.pokeapi.models.Stat1;
import co.pokeapi.models.StatSummary;
import co.pokeapi.models.Type;
import co.pokeapi.models.Type1;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail3;
import co.pokeapi.models.VersionGroup;
import co.pokeapi.models.VersionGroupDetail2;
import co.pokeapi.models.VersionSummary;
import java.io.IOException;
import java.util.Arrays;

PokemonDetail pokemonDetail = new PokemonDetail.Builder(
    248,
    "name0",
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
    Arrays.asList(
        new PastAbility.Builder(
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
        .build()
    ),
    Arrays.asList(
        new PokemonFormSummary.Builder(
            "name2",
            "url6"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new PokemonGameIndex.Builder(
            32,
            new VersionSummary.Builder(
                "name4",
                "url8"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new HeldItem1.Builder(
            new Item.Builder(
                "1",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            Arrays.asList(
                new VersionDetail3.Builder(
                    5,
                    new Version.Builder(
                        "ruby",
                        "https://pokeapi.co/api/v2/version/7/"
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
    "https://pokeapi.co/api/v2/pokemon/1/encounters",
    Arrays.asList(
        new Move2.Builder(
            new Move.Builder(
                "thunder-punch",
                "https://pokeapi.co/api/v2/move/9/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            Arrays.asList(
                new VersionGroupDetail2.Builder(
                    1,
                    new MoveLearnMethod.Builder(
                        "level-up",
                        "https://pokeapi.co/api/v2/move-learn-method/1/"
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
            )
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new PokemonSpeciesSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new Sprites1.Builder()
        .frontDefault("https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png")
    .additionalProperty("back_default", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/1.png")
    .additionalProperty("back_female", "Sprites1_additionalProperties9")
    .additionalProperty("back_shiny", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/shiny/1.png")
    .additionalProperty("back_shiny_female", "Sprites1_additionalProperties1")
    .additionalProperty("front_female", "Sprites1_additionalProperties2")
    .additionalProperty("front_shiny", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/shiny/1.png")
    .additionalProperty("front_shiny_female", "Sprites1_additionalProperties4")
        .build(),
    new Cries.Builder(
        "https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/latest/50.ogg",
        "https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/legacy/50.ogg"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new PokemonStat.Builder(
            120,
            112,
            new StatSummary.Builder(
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
        new PastStat.Builder(
            new Generation.Builder(
                "generation-vi",
                "https://pokeapi.co/api/v2/generation/6/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            Arrays.asList(
                new Stat1.Builder(
                    45,
                    0,
                    new Stat.Builder(
                        "attack",
                        "https://pokeapi.co/api/v2/stat/1/"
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
        new Type.Builder(
            1,
            new Type1.Builder(
                "ghost",
                "https://pokeapi.co/api/v2/type/8/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new PastType.Builder(
            new Generation.Builder(
                "generation-vi",
                "https://pokeapi.co/api/v2/generation/6/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            Arrays.asList(
                new Type.Builder(
                    1,
                    new Type1.Builder(
                        "ghost",
                        "https://pokeapi.co/api/v2/type/8/"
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
    )
)
.baseExperience(42)
.height(240)
.isDefault(false)
.order(152)
.weight(124)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

