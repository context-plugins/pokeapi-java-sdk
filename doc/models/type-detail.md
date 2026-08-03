
# Type Detail

Serializer for the Type resource

*This model accepts additional fields of type Object.*

## Structure

`TypeDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `DamageRelations` | [`DamageRelations`](../../doc/models/damage-relations.md) | Required, Read-only | - | DamageRelations getDamageRelations() | setDamageRelations(DamageRelations damageRelations) |
| `PastDamageRelations` | [`List<PastDamageRelation>`](../../doc/models/past-damage-relation.md) | Required, Read-only | - | List<PastDamageRelation> getPastDamageRelations() | setPastDamageRelations(List<PastDamageRelation> pastDamageRelations) |
| `GameIndices` | [`List<TypeGameIndex>`](../../doc/models/type-game-index.md) | Required, Read-only | - | List<TypeGameIndex> getGameIndices() | setGameIndices(List<TypeGameIndex> gameIndices) |
| `Generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - | GenerationSummary getGeneration() | setGeneration(GenerationSummary generation) |
| `MoveDamageClass` | [`MoveDamageClassSummary`](../../doc/models/move-damage-class-summary.md) | Required | - | MoveDamageClassSummary getMoveDamageClass() | setMoveDamageClass(MoveDamageClassSummary moveDamageClass) |
| `Names` | [`List<AbilityName>`](../../doc/models/ability-name.md) | Required, Read-only | - | List<AbilityName> getNames() | setNames(List<AbilityName> names) |
| `Pokemon` | [`List<Pokemon5>`](../../doc/models/pokemon-5.md) | Required, Read-only | - | List<Pokemon5> getPokemon() | setPokemon(List<Pokemon5> pokemon) |
| `Moves` | [`List<MoveSummary>`](../../doc/models/move-summary.md) | Required, Read-only | - | List<MoveSummary> getMoves() | setMoves(List<MoveSummary> moves) |
| `Sprites` | [`Map<String, Sprites3>`](../../doc/models/sprites-3.md) | Required, Read-only | - | Map<String, Sprites3> getSprites() | setSprites(Map<String, Sprites3> sprites) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AbilityName;
import co.pokeapi.models.DamageRelations;
import co.pokeapi.models.DoubleDamageFrom;
import co.pokeapi.models.DoubleDamageTo;
import co.pokeapi.models.Generation;
import co.pokeapi.models.GenerationSummary;
import co.pokeapi.models.HalfDamageFrom;
import co.pokeapi.models.HalfDamageTo;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.MoveDamageClassSummary;
import co.pokeapi.models.MoveSummary;
import co.pokeapi.models.NoDamageFrom;
import co.pokeapi.models.NoDamageTo;
import co.pokeapi.models.PastDamageRelation;
import co.pokeapi.models.Pokemon5;
import co.pokeapi.models.Pokemon6;
import co.pokeapi.models.Sprites3;
import co.pokeapi.models.TypeDetail;
import co.pokeapi.models.TypeGameIndex;
import java.io.IOException;
import java.util.Arrays;
import java.util.LinkedHashMap;

TypeDetail typeDetail = new TypeDetail.Builder(
    124,
    "name0",
    new DamageRelations.Builder(
        Arrays.asList(
            new NoDamageTo.Builder(
                "flying",
                "https://pokeapi.co/api/v2/type/3/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new HalfDamageTo.Builder(
                "bug",
                "https://pokeapi.co/api/v2/type/7/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new DoubleDamageTo.Builder(
                "poison",
                "https://pokeapi.co/api/v2/type/4/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new NoDamageFrom.Builder(
                "electric",
                "https://pokeapi.co/api/v2/type/13/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new HalfDamageFrom.Builder(
                "poison",
                "https://pokeapi.co/api/v2/type/4/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new DoubleDamageFrom.Builder(
                "water",
                "https://pokeapi.co/api/v2/type/11/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new PastDamageRelation.Builder(
            new Generation.Builder(
                "generation-vi",
                "https://pokeapi.co/api/v2/generation/6/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            new DamageRelations.Builder(
                Arrays.asList(
                    new NoDamageTo.Builder(
                        "flying",
                        "https://pokeapi.co/api/v2/type/3/"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                Arrays.asList(
                    new HalfDamageTo.Builder(
                        "bug",
                        "https://pokeapi.co/api/v2/type/7/"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                Arrays.asList(
                    new DoubleDamageTo.Builder(
                        "poison",
                        "https://pokeapi.co/api/v2/type/4/"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                Arrays.asList(
                    new NoDamageFrom.Builder(
                        "electric",
                        "https://pokeapi.co/api/v2/type/13/"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                Arrays.asList(
                    new HalfDamageFrom.Builder(
                        "poison",
                        "https://pokeapi.co/api/v2/type/4/"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                Arrays.asList(
                    new DoubleDamageFrom.Builder(
                        "water",
                        "https://pokeapi.co/api/v2/type/11/"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new TypeGameIndex.Builder(
            32,
            new GenerationSummary.Builder(
                "name0",
                "url4"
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
    new MoveDamageClassSummary.Builder(
        "name6",
        "url0"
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
        new Pokemon5.Builder()
            .slot(1)
            .pokemon(new Pokemon6.Builder()
                .name("name0")
                .url("url4")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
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
    ),
    new LinkedHashMap<String, Sprites3>() {{
        put("sprites", new Sprites3.Builder()
            .nameIcon("name-icon0")
        .additionalProperty("generation-iii", ApiHelper.deserialize("{\"colosseum\":{\"name_icon\":\"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/colosseum/1.png\"},\"emerald\":{\"name_icon\":\"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/emerald/1.png\"},\"firered-leafgreen\":{\"name_icon\":\"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/firered-leafgreen/1.png\"},\"ruby-sapphire\":{\"name_icon\":\"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/ruby-sapphire/1.png\"},\"xd\":{\"name_icon\":\"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/xd/1.png\"}}"))
            .build());
    }}
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

