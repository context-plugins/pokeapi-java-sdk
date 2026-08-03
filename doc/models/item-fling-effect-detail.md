
# Item Fling Effect Detail

*This model accepts additional fields of type Object.*

## Structure

`ItemFlingEffectDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `EffectEntries` | [`List<ItemFlingEffectEffectText>`](../../doc/models/item-fling-effect-effect-text.md) | Required, Read-only | - | List<ItemFlingEffectEffectText> getEffectEntries() | setEffectEntries(List<ItemFlingEffectEffectText> effectEntries) |
| `Items` | [`List<ItemSummary>`](../../doc/models/item-summary.md) | Required, Read-only | - | List<ItemSummary> getItems() | setItems(List<ItemSummary> items) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ItemFlingEffectDetail;
import co.pokeapi.models.ItemFlingEffectEffectText;
import co.pokeapi.models.ItemSummary;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

ItemFlingEffectDetail itemFlingEffectDetail = new ItemFlingEffectDetail.Builder(
    18,
    "name4",
    Arrays.asList(
        new ItemFlingEffectEffectText.Builder(
            "effect8",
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
        new ItemSummary.Builder(
            "name8",
            "url2"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

