
# Move Meta

*This model accepts additional fields of type Object.*

## Structure

`MoveMeta`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Ailment` | [`MoveMetaAilmentSummary`](../../doc/models/move-meta-ailment-summary.md) | Required | - | MoveMetaAilmentSummary getAilment() | setAilment(MoveMetaAilmentSummary ailment) |
| `Category` | [`MoveMetaCategorySummary`](../../doc/models/move-meta-category-summary.md) | Required | - | MoveMetaCategorySummary getCategory() | setCategory(MoveMetaCategorySummary category) |
| `MinHits` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getMinHits() | setMinHits(Integer minHits) |
| `MaxHits` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getMaxHits() | setMaxHits(Integer maxHits) |
| `MinTurns` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getMinTurns() | setMinTurns(Integer minTurns) |
| `MaxTurns` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getMaxTurns() | setMaxTurns(Integer maxTurns) |
| `Drain` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getDrain() | setDrain(Integer drain) |
| `Healing` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getHealing() | setHealing(Integer healing) |
| `CritRate` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getCritRate() | setCritRate(Integer critRate) |
| `AilmentChance` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getAilmentChance() | setAilmentChance(Integer ailmentChance) |
| `FlinchChance` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getFlinchChance() | setFlinchChance(Integer flinchChance) |
| `StatChance` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getStatChance() | setStatChance(Integer statChance) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.MoveMeta;
import co.pokeapi.models.MoveMetaAilmentSummary;
import co.pokeapi.models.MoveMetaCategorySummary;
import java.io.IOException;

MoveMeta moveMeta = new MoveMeta.Builder(
    new MoveMetaAilmentSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new MoveMetaCategorySummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.minHits(72)
.maxHits(190)
.minTurns(32)
.maxTurns(224)
.drain(60)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

