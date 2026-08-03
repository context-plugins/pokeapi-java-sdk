
# Berry Firmness Detail

*This model accepts additional fields of type Object.*

## Structure

`BerryFirmnessDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Berries` | [`List<BerrySummary>`](../../doc/models/berry-summary.md) | Required, Read-only | - | List<BerrySummary> getBerries() | setBerries(List<BerrySummary> berries) |
| `Names` | [`List<BerryFirmnessName>`](../../doc/models/berry-firmness-name.md) | Required, Read-only | - | List<BerryFirmnessName> getNames() | setNames(List<BerryFirmnessName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.BerryFirmnessDetail;
import co.pokeapi.models.BerryFirmnessName;
import co.pokeapi.models.BerrySummary;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

BerryFirmnessDetail berryFirmnessDetail = new BerryFirmnessDetail.Builder(
    6,
    "name4",
    Arrays.asList(
        new BerrySummary.Builder(
            "name6",
            "url0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new BerryFirmnessName.Builder(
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
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

