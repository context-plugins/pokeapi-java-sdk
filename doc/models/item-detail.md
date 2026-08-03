
# Item Detail

*This model accepts additional fields of type Object.*

## Structure

`ItemDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Cost` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getCost() | setCost(Integer cost) |
| `FlingPower` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getFlingPower() | setFlingPower(Integer flingPower) |
| `FlingEffect` | [`ItemFlingEffectSummary`](../../doc/models/item-fling-effect-summary.md) | Required | - | ItemFlingEffectSummary getFlingEffect() | setFlingEffect(ItemFlingEffectSummary flingEffect) |
| `Attributes` | [`List<Attribute>`](../../doc/models/attribute.md) | Required, Read-only | - | List<Attribute> getAttributes() | setAttributes(List<Attribute> attributes) |
| `Category` | [`ItemCategorySummary`](../../doc/models/item-category-summary.md) | Required | - | ItemCategorySummary getCategory() | setCategory(ItemCategorySummary category) |
| `EffectEntries` | [`List<ItemEffectText>`](../../doc/models/item-effect-text.md) | Required, Read-only | - | List<ItemEffectText> getEffectEntries() | setEffectEntries(List<ItemEffectText> effectEntries) |
| `FlavorTextEntries` | [`List<ItemFlavorText>`](../../doc/models/item-flavor-text.md) | Required, Read-only | - | List<ItemFlavorText> getFlavorTextEntries() | setFlavorTextEntries(List<ItemFlavorText> flavorTextEntries) |
| `GameIndices` | [`List<ItemGameIndex>`](../../doc/models/item-game-index.md) | Required, Read-only | - | List<ItemGameIndex> getGameIndices() | setGameIndices(List<ItemGameIndex> gameIndices) |
| `Names` | [`List<ItemName>`](../../doc/models/item-name.md) | Required, Read-only | - | List<ItemName> getNames() | setNames(List<ItemName> names) |
| `HeldByPokemon` | [`List<HeldByPokemon>`](../../doc/models/held-by-pokemon.md) | Required, Read-only | - | List<HeldByPokemon> getHeldByPokemon() | setHeldByPokemon(List<HeldByPokemon> heldByPokemon) |
| `Sprites` | [`Sprites`](../../doc/models/sprites.md) | Required, Read-only | - | Sprites getSprites() | setSprites(Sprites sprites) |
| `BabyTriggerFor` | [`BabyTriggerFor`](../../doc/models/baby-trigger-for.md) | Required, Read-only | - | BabyTriggerFor getBabyTriggerFor() | setBabyTriggerFor(BabyTriggerFor babyTriggerFor) |
| `Machines` | [`List<Machine>`](../../doc/models/machine.md) | Required, Read-only | - | List<Machine> getMachines() | setMachines(List<Machine> machines) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Attribute;
import co.pokeapi.models.BabyTriggerFor;
import co.pokeapi.models.GenerationSummary;
import co.pokeapi.models.HeldByPokemon;
import co.pokeapi.models.ItemCategorySummary;
import co.pokeapi.models.ItemDetail;
import co.pokeapi.models.ItemEffectText;
import co.pokeapi.models.ItemFlavorText;
import co.pokeapi.models.ItemFlingEffectSummary;
import co.pokeapi.models.ItemGameIndex;
import co.pokeapi.models.ItemName;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.Machine;
import co.pokeapi.models.Pokemon1;
import co.pokeapi.models.Sprites;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail3;
import co.pokeapi.models.VersionGroup;
import co.pokeapi.models.VersionGroupSummary;
import java.io.IOException;
import java.util.Arrays;

ItemDetail itemDetail = new ItemDetail.Builder(
    246,
    "name4",
    new ItemFlingEffectSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new Attribute.Builder(
            "countable",
            "https://pokeapi.co/api/v2/item-attribute/1/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new ItemCategorySummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new ItemEffectText.Builder(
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
        new ItemFlavorText.Builder(
            "text2",
            new VersionGroupSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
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
        new ItemGameIndex.Builder(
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
    Arrays.asList(
        new ItemName.Builder(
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
        new HeldByPokemon.Builder(
            new Pokemon1.Builder(
                "gloom",
                "https://pokeapi.co/api/v2/pokemon/44/"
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
    new Sprites.Builder(
        "https://pokeapi.co/media/sprites/items/master-ball.png"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new BabyTriggerFor.Builder(
        "https://pokeapi.co/api/v2/evolution-chain/51/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new Machine.Builder(
            "https://pokeapi.co/api/v2/machine/1/",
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
.cost(34)
.flingPower(222)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

