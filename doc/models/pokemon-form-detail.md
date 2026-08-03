
# Pokemon Form Detail

*This model accepts additional fields of type Object.*

## Structure

`PokemonFormDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Order` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getOrder() | setOrder(Integer order) |
| `FormOrder` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getFormOrder() | setFormOrder(Integer formOrder) |
| `IsDefault` | `Boolean` | Optional | - | Boolean getIsDefault() | setIsDefault(Boolean isDefault) |
| `IsBattleOnly` | `Boolean` | Optional | - | Boolean getIsBattleOnly() | setIsBattleOnly(Boolean isBattleOnly) |
| `IsMega` | `Boolean` | Optional | - | Boolean getIsMega() | setIsMega(Boolean isMega) |
| `FormName` | `String` | Required | **Constraints**: *Maximum Length*: `30` | String getFormName() | setFormName(String formName) |
| `Pokemon` | [`PokemonSummary`](../../doc/models/pokemon-summary.md) | Required | - | PokemonSummary getPokemon() | setPokemon(PokemonSummary pokemon) |
| `Sprites` | [`Sprites2`](../../doc/models/sprites-2.md) | Required, Read-only | - | Sprites2 getSprites() | setSprites(Sprites2 sprites) |
| `VersionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - | VersionGroupSummary getVersionGroup() | setVersionGroup(VersionGroupSummary versionGroup) |
| `FormNames` | [`List<FormName>`](../../doc/models/form-name.md) | Required, Read-only | - | List<FormName> getFormNames() | setFormNames(List<FormName> formNames) |
| `Names` | [`List<Name>`](../../doc/models/name.md) | Required, Read-only | - | List<Name> getNames() | setNames(List<Name> names) |
| `Types` | [`List<Type>`](../../doc/models/type.md) | Required, Read-only | - | List<Type> getTypes() | setTypes(List<Type> types) |
| `TriggerConditions` | [`List<TriggerCondition>`](../../doc/models/trigger-condition.md) | Required, Read-only | - | List<TriggerCondition> getTriggerConditions() | setTriggerConditions(List<TriggerCondition> triggerConditions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.FormName;
import co.pokeapi.models.Language;
import co.pokeapi.models.Name;
import co.pokeapi.models.PokemonFormDetail;
import co.pokeapi.models.PokemonSummary;
import co.pokeapi.models.Sprites2;
import co.pokeapi.models.TriggerCondition;
import co.pokeapi.models.Type;
import co.pokeapi.models.Type1;
import co.pokeapi.models.VersionGroupSummary;
import java.io.IOException;
import java.util.Arrays;

PokemonFormDetail pokemonFormDetail = new PokemonFormDetail.Builder(
    8,
    "name4",
    "form_name4",
    new PokemonSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new Sprites2.Builder()
        .mDefault("default6")
    .additionalProperty("back_default", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/412.png")
    .additionalProperty("back_female", "Sprites2_additionalProperties4")
    .additionalProperty("back_shiny", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/shiny/412.png")
    .additionalProperty("back_shiny_female", "Sprites2_additionalProperties6")
    .additionalProperty("front_default", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/412.png")
    .additionalProperty("front_female", "Sprites2_additionalProperties8")
    .additionalProperty("front_shiny", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/shiny/412.png")
    .additionalProperty("front_shiny_female", "Sprites2_additionalProperties0")
        .build(),
    new VersionGroupSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new FormName.Builder(
            new Language.Builder(
                "en",
                "https://pokeapi.co/api/v2/language/9/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            "Plant Cloak"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Name.Builder(
            new Language.Builder(
                "en",
                "https://pokeapi.co/api/v2/language/9/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            "Plant Cloak"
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
        new TriggerCondition.Builder(
            "held-item",
            "venusaurite",
            "https://pokeapi.co/api/v2/item/698/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.order(136)
.formOrder(6)
.isDefault(false)
.isBattleOnly(false)
.isMega(false)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

