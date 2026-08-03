
# Decrease 1

*This model accepts additional fields of type Object.*

## Structure

`Decrease1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Change` | `int` | Required | - | int getChange() | setChange(int change) |
| `Move` | [`Move`](../../doc/models/move.md) | Required | - | Move getMove() | setMove(Move move) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Decrease1;
import co.pokeapi.models.Move;
import java.io.IOException;

Decrease1 decrease1 = new Decrease1.Builder(
    5,
    new Move.Builder(
        "thunder-punch",
        "https://pokeapi.co/api/v2/move/9/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

