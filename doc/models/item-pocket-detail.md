
# Item Pocket Detail

*This model accepts additional fields of type Object.*

## Structure

`ItemPocketDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Categories` | [`List<ItemCategorySummary>`](../../doc/models/item-category-summary.md) | Required, Read-only | - | List<ItemCategorySummary> getCategories() | setCategories(List<ItemCategorySummary> categories) |
| `Names` | [`List<ItemPocketName>`](../../doc/models/item-pocket-name.md) | Required, Read-only | - | List<ItemPocketName> getNames() | setNames(List<ItemPocketName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ItemCategorySummary;
import co.pokeapi.models.ItemPocketDetail;
import co.pokeapi.models.ItemPocketName;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

ItemPocketDetail itemPocketDetail = new ItemPocketDetail.Builder(
    78,
    "name6",
    Arrays.asList(
        new ItemCategorySummary.Builder(
            "name8",
            "url2"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new ItemPocketName.Builder(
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

