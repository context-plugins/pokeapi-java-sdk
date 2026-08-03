
# Increase 1

*This model accepts additional fields of type Object.*

## Structure

`Increase1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Change` | `int` | Required | - | int getChange() | setChange(int change) |
| `Move` | [`Move`](../../doc/models/move.md) | Required | - | Move getMove() | setMove(Move move) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Increase1;
import co.pokeapi.models.Move;
import java.io.IOException;

Increase1 increase1 = new Increase1.Builder(
    -1,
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

