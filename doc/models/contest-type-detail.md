
# Contest Type Detail

*This model accepts additional fields of type Object.*

## Structure

`ContestTypeDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `BerryFlavor` | [`BerryFlavorSummary`](../../doc/models/berry-flavor-summary.md) | Required, Read-only | - | BerryFlavorSummary getBerryFlavor() | setBerryFlavor(BerryFlavorSummary berryFlavor) |
| `Names` | [`List<ContestTypeName>`](../../doc/models/contest-type-name.md) | Required, Read-only | - | List<ContestTypeName> getNames() | setNames(List<ContestTypeName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.BerryFlavorSummary;
import co.pokeapi.models.ContestTypeDetail;
import co.pokeapi.models.ContestTypeName;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

ContestTypeDetail contestTypeDetail = new ContestTypeDetail.Builder(
    24,
    "name6",
    new BerryFlavorSummary.Builder(
        "name8",
        "url2"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new ContestTypeName.Builder(
            "name0",
            "color4",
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

