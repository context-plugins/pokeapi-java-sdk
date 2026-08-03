
# Berry Flavor Detail

*This model accepts additional fields of type Object.*

## Structure

`BerryFlavorDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Berries` | [`List<Berry>`](../../doc/models/berry.md) | Required, Read-only | - | List<Berry> getBerries() | setBerries(List<Berry> berries) |
| `ContestType` | [`ContestTypeSummary`](../../doc/models/contest-type-summary.md) | Required | - | ContestTypeSummary getContestType() | setContestType(ContestTypeSummary contestType) |
| `Names` | [`List<BerryFlavorName>`](../../doc/models/berry-flavor-name.md) | Required, Read-only | - | List<BerryFlavorName> getNames() | setNames(List<BerryFlavorName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Berry;
import co.pokeapi.models.Berry1;
import co.pokeapi.models.BerryFlavorDetail;
import co.pokeapi.models.BerryFlavorName;
import co.pokeapi.models.ContestTypeSummary;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

BerryFlavorDetail berryFlavorDetail = new BerryFlavorDetail.Builder(
    104,
    "name8",
    Arrays.asList(
        new Berry.Builder(
            10,
            new Berry1.Builder()
                .name("rowap")
                .url("https://pokeapi.co/api/v2/berry/64/")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new ContestTypeSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new BerryFlavorName.Builder(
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

