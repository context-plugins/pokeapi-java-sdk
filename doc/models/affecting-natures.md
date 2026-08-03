
# Affecting Natures

*This model accepts additional fields of type Object.*

## Structure

`AffectingNatures`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Decrease` | [`List<Decrease>`](../../doc/models/decrease.md) | Required | - | List<Decrease> getDecrease() | setDecrease(List<Decrease> decrease) |
| `Increase` | [`List<Increase>`](../../doc/models/increase.md) | Required | - | List<Increase> getIncrease() | setIncrease(List<Increase> increase) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AffectingNatures;
import co.pokeapi.models.Decrease;
import co.pokeapi.models.Increase;
import co.pokeapi.models.Nature;
import java.io.IOException;
import java.util.Arrays;

AffectingNatures affectingNatures = new AffectingNatures.Builder(
    Arrays.asList(
        new Decrease.Builder(
            -1,
            new Nature.Builder(
                "hardy",
                "https://pokeapi.co/api/v2/nature/1/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Increase.Builder(
            2,
            new Nature.Builder(
                "hardy",
                "https://pokeapi.co/api/v2/nature/1/"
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

