
# Affecting Natures 1

*This model accepts additional fields of type Object.*

## Structure

`AffectingNatures1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Increase` | [`List<Increase2>`](../../doc/models/increase-2.md) | Required | - | List<Increase2> getIncrease() | setIncrease(List<Increase2> increase) |
| `Decrease` | [`List<Decrease2>`](../../doc/models/decrease-2.md) | Required | - | List<Decrease2> getDecrease() | setDecrease(List<Decrease2> decrease) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AffectingNatures1;
import co.pokeapi.models.Decrease2;
import co.pokeapi.models.Increase2;
import java.io.IOException;
import java.util.Arrays;

AffectingNatures1 affectingNatures1 = new AffectingNatures1.Builder(
    Arrays.asList(
        new Increase2.Builder(
            "lonely",
            "https://pokeapi.co/api/v2/nature/6/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Decrease2.Builder(
            "bold",
            "https://pokeapi.co/api/v2/nature/2/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

