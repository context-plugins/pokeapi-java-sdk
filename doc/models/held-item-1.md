
# Held Item 1

*This model accepts additional fields of type Object.*

## Structure

`HeldItem1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Item` | [`Item`](../../doc/models/item.md) | Required | - | Item getItem() | setItem(Item item) |
| `VersionDetails` | [`List<VersionDetail3>`](../../doc/models/version-detail-3.md) | Required | - | List<VersionDetail3> getVersionDetails() | setVersionDetails(List<VersionDetail3> versionDetails) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.HeldItem1;
import co.pokeapi.models.Item;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail3;
import java.io.IOException;
import java.util.Arrays;

HeldItem1 heldItem1 = new HeldItem1.Builder(
    new Item.Builder(
        "1",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new VersionDetail3.Builder(
            5,
            new Version.Builder(
                "ruby",
                "https://pokeapi.co/api/v2/version/7/"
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

