
# Region Detail

*This model accepts additional fields of type Object.*

## Structure

`RegionDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Locations` | [`List<LocationSummary>`](../../doc/models/location-summary.md) | Required, Read-only | - | List<LocationSummary> getLocations() | setLocations(List<LocationSummary> locations) |
| `MainGeneration` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required, Read-only | - | GenerationSummary getMainGeneration() | setMainGeneration(GenerationSummary mainGeneration) |
| `Names` | [`List<RegionName>`](../../doc/models/region-name.md) | Required, Read-only | - | List<RegionName> getNames() | setNames(List<RegionName> names) |
| `Pokedexes` | [`List<PokedexSummary>`](../../doc/models/pokedex-summary.md) | Required, Read-only | - | List<PokedexSummary> getPokedexes() | setPokedexes(List<PokedexSummary> pokedexes) |
| `VersionGroups` | [`List<VersionGroup>`](../../doc/models/version-group.md) | Required, Read-only | - | List<VersionGroup> getVersionGroups() | setVersionGroups(List<VersionGroup> versionGroups) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.GenerationSummary;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.LocationSummary;
import co.pokeapi.models.PokedexSummary;
import co.pokeapi.models.RegionDetail;
import co.pokeapi.models.RegionName;
import co.pokeapi.models.VersionGroup;
import java.io.IOException;
import java.util.Arrays;

RegionDetail regionDetail = new RegionDetail.Builder(
    178,
    "name6",
    Arrays.asList(
        new LocationSummary.Builder(
            "name8",
            "url2"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new GenerationSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new RegionName.Builder(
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
        new PokedexSummary.Builder(
            "name4",
            "url8"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new VersionGroup.Builder(
            "1",
            "url0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

