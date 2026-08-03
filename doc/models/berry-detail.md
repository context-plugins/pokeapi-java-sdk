
# Berry Detail

*This model accepts additional fields of type Object.*

## Structure

`BerryDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `GrowthTime` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getGrowthTime() | setGrowthTime(Integer growthTime) |
| `MaxHarvest` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getMaxHarvest() | setMaxHarvest(Integer maxHarvest) |
| `NaturalGiftPower` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getNaturalGiftPower() | setNaturalGiftPower(Integer naturalGiftPower) |
| `Size` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getSize() | setSize(Integer size) |
| `Smoothness` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getSmoothness() | setSmoothness(Integer smoothness) |
| `SoilDryness` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getSoilDryness() | setSoilDryness(Integer soilDryness) |
| `Firmness` | [`BerryFirmnessSummary`](../../doc/models/berry-firmness-summary.md) | Required | - | BerryFirmnessSummary getFirmness() | setFirmness(BerryFirmnessSummary firmness) |
| `Flavors` | [`List<Flavor>`](../../doc/models/flavor.md) | Required, Read-only | - | List<Flavor> getFlavors() | setFlavors(List<Flavor> flavors) |
| `Item` | [`ItemSummary`](../../doc/models/item-summary.md) | Required | - | ItemSummary getItem() | setItem(ItemSummary item) |
| `NaturalGiftType` | [`TypeSummary`](../../doc/models/type-summary.md) | Required | - | TypeSummary getNaturalGiftType() | setNaturalGiftType(TypeSummary naturalGiftType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.BerryDetail;
import co.pokeapi.models.BerryFirmnessSummary;
import co.pokeapi.models.Flavor;
import co.pokeapi.models.Flavor1;
import co.pokeapi.models.ItemSummary;
import co.pokeapi.models.TypeSummary;
import java.io.IOException;
import java.util.Arrays;

BerryDetail berryDetail = new BerryDetail.Builder(
    214,
    "name2",
    new BerryFirmnessSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new Flavor.Builder(
            10,
            new Flavor1.Builder()
                .name("spicy")
                .url("https://pokeapi.co/api/v2/berry-flavor/1/")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new ItemSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new TypeSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.growthTime(216)
.maxHarvest(108)
.naturalGiftPower(234)
.size(84)
.smoothness(46)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

