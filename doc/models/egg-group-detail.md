
# Egg Group Detail

*This model accepts additional fields of type Object.*

## Structure

`EggGroupDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Names` | [`List<EggGroupName>`](../../doc/models/egg-group-name.md) | Required, Read-only | - | List<EggGroupName> getNames() | setNames(List<EggGroupName> names) |
| `PokemonSpecies` | [`List<PokemonSpecy>`](../../doc/models/pokemon-specy.md) | Required, Read-only | - | List<PokemonSpecy> getPokemonSpecies() | setPokemonSpecies(List<PokemonSpecy> pokemonSpecies) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EggGroupDetail;
import co.pokeapi.models.EggGroupName;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.PokemonSpecy;
import java.io.IOException;
import java.util.Arrays;

EggGroupDetail eggGroupDetail = new EggGroupDetail.Builder(
    70,
    "name6",
    Arrays.asList(
        new EggGroupName.Builder(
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
        new PokemonSpecy.Builder()
            .name("bulbasaur")
            .url("https://pokeapi.co/api/v2/pokemon-species/1/")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

