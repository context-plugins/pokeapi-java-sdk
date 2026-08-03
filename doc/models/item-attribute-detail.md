
# Item Attribute Detail

*This model accepts additional fields of type Object.*

## Structure

`ItemAttributeDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Descriptions` | [`List<ItemAttributeDescription>`](../../doc/models/item-attribute-description.md) | Required, Read-only | - | List<ItemAttributeDescription> getDescriptions() | setDescriptions(List<ItemAttributeDescription> descriptions) |
| `Items` | [`List<Item>`](../../doc/models/item.md) | Required, Read-only | - | List<Item> getItems() | setItems(List<Item> items) |
| `Names` | [`List<ItemAttributeName>`](../../doc/models/item-attribute-name.md) | Required, Read-only | - | List<ItemAttributeName> getNames() | setNames(List<ItemAttributeName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Item;
import co.pokeapi.models.ItemAttributeDescription;
import co.pokeapi.models.ItemAttributeDetail;
import co.pokeapi.models.ItemAttributeName;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

ItemAttributeDetail itemAttributeDetail = new ItemAttributeDetail.Builder(
    142,
    "name2",
    Arrays.asList(
        new ItemAttributeDescription.Builder(
            new LanguageSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .description("description8")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Item.Builder(
            "1",
            "url2"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new ItemAttributeName.Builder(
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

