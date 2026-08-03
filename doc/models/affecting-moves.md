
# Affecting Moves

*This model accepts additional fields of type Object.*

## Structure

`AffectingMoves`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Increase` | [`List<Increase1>`](../../doc/models/increase-1.md) | Required | - | List<Increase1> getIncrease() | setIncrease(List<Increase1> increase) |
| `Decrease` | [`List<Decrease1>`](../../doc/models/decrease-1.md) | Required | - | List<Decrease1> getDecrease() | setDecrease(List<Decrease1> decrease) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AffectingMoves;
import co.pokeapi.models.Decrease1;
import co.pokeapi.models.Increase1;
import co.pokeapi.models.Move;
import java.io.IOException;
import java.util.Arrays;

AffectingMoves affectingMoves = new AffectingMoves.Builder(
    Arrays.asList(
        new Increase1.Builder(
            -1,
            new Move.Builder(
                "thunder-punch",
                "https://pokeapi.co/api/v2/move/9/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Decrease1.Builder(
            5,
            new Move.Builder(
                "thunder-punch",
                "https://pokeapi.co/api/v2/move/9/"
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

