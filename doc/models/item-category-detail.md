
# Item Category Detail

*This model accepts additional fields of type Object.*

## Structure

`ItemCategoryDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Items` | [`List<ItemSummary>`](../../doc/models/item-summary.md) | Required, Read-only | - | List<ItemSummary> getItems() | setItems(List<ItemSummary> items) |
| `Names` | [`List<ItemCategoryName>`](../../doc/models/item-category-name.md) | Required, Read-only | - | List<ItemCategoryName> getNames() | setNames(List<ItemCategoryName> names) |
| `Pocket` | [`ItemPocketSummary`](../../doc/models/item-pocket-summary.md) | Required | - | ItemPocketSummary getPocket() | setPocket(ItemPocketSummary pocket) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ItemCategoryDetail;
import co.pokeapi.models.ItemCategoryName;
import co.pokeapi.models.ItemPocketSummary;
import co.pokeapi.models.ItemSummary;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

ItemCategoryDetail itemCategoryDetail = new ItemCategoryDetail.Builder(
    114,
    "name2",
    Arrays.asList(
        new ItemSummary.Builder(
            "name8",
            "url2"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new ItemCategoryName.Builder(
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
    new ItemPocketSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

