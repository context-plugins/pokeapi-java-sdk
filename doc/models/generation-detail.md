
# Generation Detail

*This model accepts additional fields of type Object.*

## Structure

`GenerationDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Abilities` | [`List<AbilitySummary>`](../../doc/models/ability-summary.md) | Required, Read-only | - | List<AbilitySummary> getAbilities() | setAbilities(List<AbilitySummary> abilities) |
| `MainRegion` | [`RegionSummary`](../../doc/models/region-summary.md) | Required | - | RegionSummary getMainRegion() | setMainRegion(RegionSummary mainRegion) |
| `Moves` | [`List<MoveSummary>`](../../doc/models/move-summary.md) | Required, Read-only | - | List<MoveSummary> getMoves() | setMoves(List<MoveSummary> moves) |
| `Names` | [`List<GenerationName>`](../../doc/models/generation-name.md) | Required, Read-only | - | List<GenerationName> getNames() | setNames(List<GenerationName> names) |
| `PokemonSpecies` | [`List<PokemonSpeciesSummary>`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - | List<PokemonSpeciesSummary> getPokemonSpecies() | setPokemonSpecies(List<PokemonSpeciesSummary> pokemonSpecies) |
| `Types` | [`List<TypeSummary>`](../../doc/models/type-summary.md) | Required, Read-only | - | List<TypeSummary> getTypes() | setTypes(List<TypeSummary> types) |
| `VersionGroups` | [`List<VersionGroupSummary>`](../../doc/models/version-group-summary.md) | Required, Read-only | - | List<VersionGroupSummary> getVersionGroups() | setVersionGroups(List<VersionGroupSummary> versionGroups) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AbilitySummary;
import co.pokeapi.models.GenerationDetail;
import co.pokeapi.models.GenerationName;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.MoveSummary;
import co.pokeapi.models.PokemonSpeciesSummary;
import co.pokeapi.models.RegionSummary;
import co.pokeapi.models.TypeSummary;
import co.pokeapi.models.VersionGroupSummary;
import java.io.IOException;
import java.util.Arrays;

GenerationDetail generationDetail = new GenerationDetail.Builder(
    92,
    "name4",
    Arrays.asList(
        new AbilitySummary.Builder(
            "name0",
            "url4"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new RegionSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new MoveSummary.Builder(
            "name4",
            "url8"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new GenerationName.Builder(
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
        new PokemonSpeciesSummary.Builder(
            "name4",
            "url8"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new TypeSummary.Builder(
            "name6",
            "url0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new VersionGroupSummary.Builder(
            "name6",
            "url0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

