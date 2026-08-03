
# Location Detail

*This model accepts additional fields of type Object.*

## Structure

`LocationDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Region` | [`RegionSummary`](../../doc/models/region-summary.md) | Required | - | RegionSummary getRegion() | setRegion(RegionSummary region) |
| `Names` | [`List<LocationName>`](../../doc/models/location-name.md) | Required, Read-only | - | List<LocationName> getNames() | setNames(List<LocationName> names) |
| `GameIndices` | [`List<LocationGameIndex>`](../../doc/models/location-game-index.md) | Required, Read-only | - | List<LocationGameIndex> getGameIndices() | setGameIndices(List<LocationGameIndex> gameIndices) |
| `Areas` | [`List<LocationAreaSummary>`](../../doc/models/location-area-summary.md) | Required, Read-only | - | List<LocationAreaSummary> getAreas() | setAreas(List<LocationAreaSummary> areas) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.GenerationSummary;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.LocationAreaSummary;
import co.pokeapi.models.LocationDetail;
import co.pokeapi.models.LocationGameIndex;
import co.pokeapi.models.LocationName;
import co.pokeapi.models.RegionSummary;
import java.io.IOException;
import java.util.Arrays;

LocationDetail locationDetail = new LocationDetail.Builder(
    14,
    "name6",
    new RegionSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new LocationName.Builder(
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
        new LocationGameIndex.Builder(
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
        new LocationAreaSummary.Builder(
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

