
# Evolution Detail

*This model accepts additional fields of type Object.*

## Structure

`EvolutionDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `VersionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - | VersionGroup getVersionGroup() | setVersionGroup(VersionGroup versionGroup) |
| `IsDefault` | `boolean` | Required | - | boolean getIsDefault() | setIsDefault(boolean isDefault) |
| `Gender` | [`Gender`](../../doc/models/gender.md) | Required | - | Gender getGender() | setGender(Gender gender) |
| `HeldItem` | [`HeldItem`](../../doc/models/held-item.md) | Required | - | HeldItem getHeldItem() | setHeldItem(HeldItem heldItem) |
| `Item` | [`Item`](../../doc/models/item.md) | Required | - | Item getItem() | setItem(Item item) |
| `KnownMove` | `Object` | Required | - | Object getKnownMove() | setKnownMove(Object knownMove) |
| `KnownMoveType` | `Object` | Required | - | Object getKnownMoveType() | setKnownMoveType(Object knownMoveType) |
| `Location` | [`Location`](../../doc/models/location.md) | Required | - | Location getLocation() | setLocation(Location location) |
| `MinAffection` | `Integer` | Required | - | Integer getMinAffection() | setMinAffection(Integer minAffection) |
| `MinBeauty` | `Integer` | Required | - | Integer getMinBeauty() | setMinBeauty(Integer minBeauty) |
| `MinDamageTaken` | `Integer` | Required | - | Integer getMinDamageTaken() | setMinDamageTaken(Integer minDamageTaken) |
| `MinHappiness` | `Integer` | Required | - | Integer getMinHappiness() | setMinHappiness(Integer minHappiness) |
| `MinLevel` | `Integer` | Required | - | Integer getMinLevel() | setMinLevel(Integer minLevel) |
| `MinMoveCount` | `Integer` | Required | - | Integer getMinMoveCount() | setMinMoveCount(Integer minMoveCount) |
| `MinSteps` | `Integer` | Required | - | Integer getMinSteps() | setMinSteps(Integer minSteps) |
| `NearSpecialRock` | `Boolean` | Required | - | Boolean getNearSpecialRock() | setNearSpecialRock(Boolean nearSpecialRock) |
| `NeedsMultiplayer` | `Boolean` | Required | - | Boolean getNeedsMultiplayer() | setNeedsMultiplayer(Boolean needsMultiplayer) |
| `NeedsOverworldRain` | `Boolean` | Required | - | Boolean getNeedsOverworldRain() | setNeedsOverworldRain(Boolean needsOverworldRain) |
| `PartySpecies` | `String` | Required | - | String getPartySpecies() | setPartySpecies(String partySpecies) |
| `PartyType` | `String` | Required | - | String getPartyType() | setPartyType(String partyType) |
| `RelativePhysicalStats` | `String` | Required | - | String getRelativePhysicalStats() | setRelativePhysicalStats(String relativePhysicalStats) |
| `TimeOfDay` | `String` | Required | - | String getTimeOfDay() | setTimeOfDay(String timeOfDay) |
| `TradeSpecies` | `String` | Required | - | String getTradeSpecies() | setTradeSpecies(String tradeSpecies) |
| `Trigger` | [`Trigger`](../../doc/models/trigger.md) | Required | - | Trigger getTrigger() | setTrigger(Trigger trigger) |
| `TurnUpsideDown` | `boolean` | Required | - | boolean getTurnUpsideDown() | setTurnUpsideDown(boolean turnUpsideDown) |
| `UsedMove` | `Object` | Required | - | Object getUsedMove() | setUsedMove(Object usedMove) |
| `Region` | [`Region`](../../doc/models/region.md) | Required | - | Region getRegion() | setRegion(Region region) |
| `BaseForm` | [`BaseForm`](../../doc/models/base-form.md) | Required | - | BaseForm getBaseForm() | setBaseForm(BaseForm baseForm) |
| `EvolvedForm` | [`EvolvedForm`](../../doc/models/evolved-form.md) | Required | - | EvolvedForm getEvolvedForm() | setEvolvedForm(EvolvedForm evolvedForm) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.BaseForm;
import co.pokeapi.models.EvolutionDetail;
import co.pokeapi.models.EvolvedForm;
import co.pokeapi.models.Gender;
import co.pokeapi.models.HeldItem;
import co.pokeapi.models.Item;
import co.pokeapi.models.Location;
import co.pokeapi.models.Region;
import co.pokeapi.models.Trigger;
import co.pokeapi.models.VersionGroup;
import java.io.IOException;

EvolutionDetail evolutionDetail = new EvolutionDetail.Builder(
    new VersionGroup.Builder(
        "1",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    false,
    new Gender.Builder(
        "1",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new HeldItem.Builder(
        "1",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new Item.Builder(
        "1",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    new Location.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    10,
    66,
    208,
    122,
    198,
    132,
    78,
    false,
    false,
    false,
    "party_species2",
    "party_type4",
    "relative_physical_stats0",
    "time_of_day6",
    "trade_species4",
    new Trigger.Builder(
        "name8",
        "url2"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    false,
    ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    new Region.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new BaseForm.Builder(
        "name8",
        "url2"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new EvolvedForm.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

