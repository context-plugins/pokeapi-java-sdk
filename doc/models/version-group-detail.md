
# Version Group Detail

*This model accepts additional fields of type Object.*

## Structure

`VersionGroupDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Order` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getOrder() | setOrder(Integer order) |
| `Generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - | GenerationSummary getGeneration() | setGeneration(GenerationSummary generation) |
| `MoveLearnMethods` | [`List<MoveLearnMethod>`](../../doc/models/move-learn-method.md) | Required, Read-only | - | List<MoveLearnMethod> getMoveLearnMethods() | setMoveLearnMethods(List<MoveLearnMethod> moveLearnMethods) |
| `Pokedexes` | [`List<Pokedex>`](../../doc/models/pokedex.md) | Required, Read-only | - | List<Pokedex> getPokedexes() | setPokedexes(List<Pokedex> pokedexes) |
| `Regions` | [`List<Region>`](../../doc/models/region.md) | Required, Read-only | - | List<Region> getRegions() | setRegions(List<Region> regions) |
| `Versions` | [`List<VersionSummary>`](../../doc/models/version-summary.md) | Required, Read-only | - | List<VersionSummary> getVersions() | setVersions(List<VersionSummary> versions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.GenerationSummary;
import co.pokeapi.models.MoveLearnMethod;
import co.pokeapi.models.Pokedex;
import co.pokeapi.models.Region;
import co.pokeapi.models.VersionGroupDetail;
import co.pokeapi.models.VersionSummary;
import java.io.IOException;
import java.util.Arrays;

VersionGroupDetail versionGroupDetail = new VersionGroupDetail.Builder(
    112,
    "name6",
    new GenerationSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new MoveLearnMethod.Builder(
            "level-up",
            "https://pokeapi.co/api/v2/move-learn-method/1/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Pokedex.Builder(
            "kanto",
            "https://pokeapi.co/api/v2/pokedex/2/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Region.Builder(
            "name0",
            "url4"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new VersionSummary.Builder(
            "name0",
            "url4"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.order(32)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

