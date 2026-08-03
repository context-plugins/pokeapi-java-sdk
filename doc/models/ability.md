
# Ability

*This model accepts additional fields of type Object.*

## Structure

`Ability`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Ability` | [`Ability1`](../../doc/models/ability-1.md) | Required | - | Ability1 getAbility() | setAbility(Ability1 ability) |
| `IsHidden` | `boolean` | Required | - | boolean getIsHidden() | setIsHidden(boolean isHidden) |
| `Slot` | `int` | Required | - | int getSlot() | setSlot(int slot) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Ability;
import co.pokeapi.models.Ability1;
import java.io.IOException;

Ability ability = new Ability.Builder(
    new Ability1.Builder(
        "sand-veil",
        "https://pokeapi.co/api/v2/ability/8/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    false,
    1
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

