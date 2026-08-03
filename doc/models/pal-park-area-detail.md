
# Pal Park Area Detail

*This model accepts additional fields of type Object.*

## Structure

`PalParkAreaDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Names` | [`List<PalParkAreaName>`](../../doc/models/pal-park-area-name.md) | Required, Read-only | - | List<PalParkAreaName> getNames() | setNames(List<PalParkAreaName> names) |
| `PokemonEncounters` | [`List<PokemonEncounter1>`](../../doc/models/pokemon-encounter-1.md) | Required, Read-only | - | List<PokemonEncounter1> getPokemonEncounters() | setPokemonEncounters(List<PokemonEncounter1> pokemonEncounters) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.PalParkAreaDetail;
import co.pokeapi.models.PalParkAreaName;
import co.pokeapi.models.PokemonEncounter1;
import co.pokeapi.models.PokemonSpecies;
import java.io.IOException;
import java.util.Arrays;

PalParkAreaDetail palParkAreaDetail = new PalParkAreaDetail.Builder(
    118,
    "name8",
    Arrays.asList(
        new PalParkAreaName.Builder(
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
        new PokemonEncounter1.Builder(
            50,
            new PokemonSpecies.Builder(
                "bulbasaur",
                "https://pokeapi.co/api/v2/pokemon-species/1/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            30
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

