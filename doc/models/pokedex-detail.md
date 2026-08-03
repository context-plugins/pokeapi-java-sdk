
# Pokedex Detail

*This model accepts additional fields of type Object.*

## Structure

`PokedexDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `IsMainSeries` | `Boolean` | Optional | - | Boolean getIsMainSeries() | setIsMainSeries(Boolean isMainSeries) |
| `Descriptions` | [`List<PokedexDescription>`](../../doc/models/pokedex-description.md) | Required, Read-only | - | List<PokedexDescription> getDescriptions() | setDescriptions(List<PokedexDescription> descriptions) |
| `Names` | [`List<PokedexName>`](../../doc/models/pokedex-name.md) | Required, Read-only | - | List<PokedexName> getNames() | setNames(List<PokedexName> names) |
| `PokemonEntries` | [`List<PokemonEntry>`](../../doc/models/pokemon-entry.md) | Required, Read-only | - | List<PokemonEntry> getPokemonEntries() | setPokemonEntries(List<PokemonEntry> pokemonEntries) |
| `Region` | [`RegionSummary`](../../doc/models/region-summary.md) | Required | - | RegionSummary getRegion() | setRegion(RegionSummary region) |
| `VersionGroups` | [`List<VersionGroup>`](../../doc/models/version-group.md) | Required, Read-only | - | List<VersionGroup> getVersionGroups() | setVersionGroups(List<VersionGroup> versionGroups) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.PokedexDescription;
import co.pokeapi.models.PokedexDetail;
import co.pokeapi.models.PokedexName;
import co.pokeapi.models.PokemonEntry;
import co.pokeapi.models.PokemonSpecies;
import co.pokeapi.models.RegionSummary;
import co.pokeapi.models.VersionGroup;
import java.io.IOException;
import java.util.Arrays;

PokedexDetail pokedexDetail = new PokedexDetail.Builder(
    226,
    "name8",
    Arrays.asList(
        new PokedexDescription.Builder(
            new LanguageSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .description("description8")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new PokedexName.Builder(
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
        new PokemonEntry.Builder(
            1,
            new PokemonSpecies.Builder(
                "bulbasaur",
                "https://pokeapi.co/api/v2/pokemon-species/1/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new RegionSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new VersionGroup.Builder(
            "1",
            "url0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.isMainSeries(false)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

