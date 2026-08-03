
# Pokemon Species Detail

*This model accepts additional fields of type Object.*

## Structure

`PokemonSpeciesDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Order` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getOrder() | setOrder(Integer order) |
| `GenderRate` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getGenderRate() | setGenderRate(Integer genderRate) |
| `CaptureRate` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getCaptureRate() | setCaptureRate(Integer captureRate) |
| `BaseHappiness` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getBaseHappiness() | setBaseHappiness(Integer baseHappiness) |
| `IsBaby` | `Boolean` | Optional | - | Boolean getIsBaby() | setIsBaby(Boolean isBaby) |
| `IsLegendary` | `Boolean` | Optional | - | Boolean getIsLegendary() | setIsLegendary(Boolean isLegendary) |
| `IsMythical` | `Boolean` | Optional | - | Boolean getIsMythical() | setIsMythical(Boolean isMythical) |
| `HatchCounter` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getHatchCounter() | setHatchCounter(Integer hatchCounter) |
| `HasGenderDifferences` | `Boolean` | Optional | - | Boolean getHasGenderDifferences() | setHasGenderDifferences(Boolean hasGenderDifferences) |
| `FormsSwitchable` | `Boolean` | Optional | - | Boolean getFormsSwitchable() | setFormsSwitchable(Boolean formsSwitchable) |
| `GrowthRate` | [`GrowthRateSummary`](../../doc/models/growth-rate-summary.md) | Required | - | GrowthRateSummary getGrowthRate() | setGrowthRate(GrowthRateSummary growthRate) |
| `PokedexNumbers` | [`List<PokemonDexEntry>`](../../doc/models/pokemon-dex-entry.md) | Required, Read-only | - | List<PokemonDexEntry> getPokedexNumbers() | setPokedexNumbers(List<PokemonDexEntry> pokedexNumbers) |
| `EggGroups` | [`List<EggGroup>`](../../doc/models/egg-group.md) | Required, Read-only | - | List<EggGroup> getEggGroups() | setEggGroups(List<EggGroup> eggGroups) |
| `Color` | [`PokemonColorSummary`](../../doc/models/pokemon-color-summary.md) | Required | - | PokemonColorSummary getColor() | setColor(PokemonColorSummary color) |
| `Shape` | [`PokemonShapeSummary`](../../doc/models/pokemon-shape-summary.md) | Required | - | PokemonShapeSummary getShape() | setShape(PokemonShapeSummary shape) |
| `EvolvesFromSpecies` | [`PokemonSpeciesSummary`](../../doc/models/pokemon-species-summary.md) | Required | - | PokemonSpeciesSummary getEvolvesFromSpecies() | setEvolvesFromSpecies(PokemonSpeciesSummary evolvesFromSpecies) |
| `EvolutionChain` | [`EvolutionChainSummary`](../../doc/models/evolution-chain-summary.md) | Required | - | EvolutionChainSummary getEvolutionChain() | setEvolutionChain(EvolutionChainSummary evolutionChain) |
| `Habitat` | [`PokemonHabitatSummary`](../../doc/models/pokemon-habitat-summary.md) | Required | - | PokemonHabitatSummary getHabitat() | setHabitat(PokemonHabitatSummary habitat) |
| `Generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - | GenerationSummary getGeneration() | setGeneration(GenerationSummary generation) |
| `Names` | [`List<Name>`](../../doc/models/name.md) | Required, Read-only | - | List<Name> getNames() | setNames(List<Name> names) |
| `PalParkEncounters` | [`List<PalParkEncounter>`](../../doc/models/pal-park-encounter.md) | Required, Read-only | - | List<PalParkEncounter> getPalParkEncounters() | setPalParkEncounters(List<PalParkEncounter> palParkEncounters) |
| `FormDescriptions` | [`List<PokemonSpeciesDescription>`](../../doc/models/pokemon-species-description.md) | Required, Read-only | - | List<PokemonSpeciesDescription> getFormDescriptions() | setFormDescriptions(List<PokemonSpeciesDescription> formDescriptions) |
| `FlavorTextEntries` | [`List<PokemonSpeciesFlavorText>`](../../doc/models/pokemon-species-flavor-text.md) | Required, Read-only | - | List<PokemonSpeciesFlavorText> getFlavorTextEntries() | setFlavorTextEntries(List<PokemonSpeciesFlavorText> flavorTextEntries) |
| `Genera` | [`List<Genera>`](../../doc/models/genera.md) | Required, Read-only | - | List<Genera> getGenera() | setGenera(List<Genera> genera) |
| `Varieties` | [`List<Variety>`](../../doc/models/variety.md) | Required, Read-only | - | List<Variety> getVarieties() | setVarieties(List<Variety> varieties) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Area;
import co.pokeapi.models.EggGroup;
import co.pokeapi.models.EvolutionChainSummary;
import co.pokeapi.models.Genera;
import co.pokeapi.models.GenerationSummary;
import co.pokeapi.models.GrowthRateSummary;
import co.pokeapi.models.Language;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.Name;
import co.pokeapi.models.PalParkEncounter;
import co.pokeapi.models.PokedexSummary;
import co.pokeapi.models.Pokemon1;
import co.pokeapi.models.PokemonColorSummary;
import co.pokeapi.models.PokemonDexEntry;
import co.pokeapi.models.PokemonHabitatSummary;
import co.pokeapi.models.PokemonShapeSummary;
import co.pokeapi.models.PokemonSpeciesDescription;
import co.pokeapi.models.PokemonSpeciesDetail;
import co.pokeapi.models.PokemonSpeciesFlavorText;
import co.pokeapi.models.PokemonSpeciesSummary;
import co.pokeapi.models.Variety;
import co.pokeapi.models.VersionSummary;
import java.io.IOException;
import java.util.Arrays;

PokemonSpeciesDetail pokemonSpeciesDetail = new PokemonSpeciesDetail.Builder(
    94,
    "name2",
    new GrowthRateSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new PokemonDexEntry.Builder(
            122,
            new PokedexSummary.Builder(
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
        new EggGroup.Builder(
            "monster",
            "https://pokeapi.co/api/v2/egg-group/1/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new PokemonColorSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new PokemonShapeSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new PokemonSpeciesSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new EvolutionChainSummary.Builder(
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new PokemonHabitatSummary.Builder(
        "name8",
        "url2"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new GenerationSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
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
        new PalParkEncounter.Builder(
            new Area.Builder(
                "field",
                "https://pokeapi.co/api/v2/pal-park-area/2/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            50,
            30
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new PokemonSpeciesDescription.Builder(
            new LanguageSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .description("description4")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new PokemonSpeciesFlavorText.Builder(
            "flavor_text8",
            new LanguageSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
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
        new Genera.Builder(
            "Seed Pokémon",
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
        new Variety.Builder(
            false,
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
.order(50)
.genderRate(76)
.captureRate(28)
.baseHappiness(130)
.isBaby(false)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

