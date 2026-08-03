
# Pal Park Encounter

*This model accepts additional fields of type Object.*

## Structure

`PalParkEncounter`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Area` | [`Area`](../../doc/models/area.md) | Required | - | Area getArea() | setArea(Area area) |
| `BaseScore` | `int` | Required | - | int getBaseScore() | setBaseScore(int baseScore) |
| `Rate` | `int` | Required | - | int getRate() | setRate(int rate) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Area;
import co.pokeapi.models.PalParkEncounter;
import java.io.IOException;

PalParkEncounter palParkEncounter = new PalParkEncounter.Builder(
    new Area.Builder(
        "field",
        "https://pokeapi.co/api/v2/pal-park-area/2/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    50,
    30
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

