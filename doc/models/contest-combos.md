
# Contest Combos

*This model accepts additional fields of type Object.*

## Structure

`ContestCombos`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Normal` | [`Normal`](../../doc/models/normal.md) | Required | - | Normal getNormal() | setNormal(Normal normal) |
| `Super` | [`Super`](../../doc/models/super.md) | Required | - | Super getSuper() | setSuper(Super mSuper) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ContestCombos;
import co.pokeapi.models.Normal;
import co.pokeapi.models.Super;
import co.pokeapi.models.UseAfter;
import co.pokeapi.models.UseBefore;
import java.io.IOException;
import java.util.Arrays;

ContestCombos contestCombos = new ContestCombos.Builder(
    new Normal.Builder(
        Arrays.asList(
            new UseBefore.Builder(
                "fire-punch",
                "https://pokeapi.co/api/v2/move/7/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new UseAfter.Builder(
                "ice-punch",
                "https://pokeapi.co/api/v2/move/8/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new Super.Builder(
        Arrays.asList(
            new UseBefore.Builder(
                "fire-punch",
                "https://pokeapi.co/api/v2/move/7/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new UseAfter.Builder(
                "ice-punch",
                "https://pokeapi.co/api/v2/move/8/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

