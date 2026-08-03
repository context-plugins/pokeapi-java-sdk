
# Nature Detail

*This model accepts additional fields of type Object.*

## Structure

`NatureDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `DecreasedStat` | [`StatSummary`](../../doc/models/stat-summary.md) | Required | - | StatSummary getDecreasedStat() | setDecreasedStat(StatSummary decreasedStat) |
| `IncreasedStat` | [`StatSummary`](../../doc/models/stat-summary.md) | Required | - | StatSummary getIncreasedStat() | setIncreasedStat(StatSummary increasedStat) |
| `LikesFlavor` | [`BerryFlavorSummary`](../../doc/models/berry-flavor-summary.md) | Required | - | BerryFlavorSummary getLikesFlavor() | setLikesFlavor(BerryFlavorSummary likesFlavor) |
| `HatesFlavor` | [`BerryFlavorSummary`](../../doc/models/berry-flavor-summary.md) | Required | - | BerryFlavorSummary getHatesFlavor() | setHatesFlavor(BerryFlavorSummary hatesFlavor) |
| `Berries` | [`List<BerrySummary>`](../../doc/models/berry-summary.md) | Required, Read-only | - | List<BerrySummary> getBerries() | setBerries(List<BerrySummary> berries) |
| `PokeathlonStatChanges` | [`List<PokeathlonStatChange>`](../../doc/models/pokeathlon-stat-change.md) | Required, Read-only | - | List<PokeathlonStatChange> getPokeathlonStatChanges() | setPokeathlonStatChanges(List<PokeathlonStatChange> pokeathlonStatChanges) |
| `MoveBattleStylePreferences` | [`List<NatureBattleStylePreference>`](../../doc/models/nature-battle-style-preference.md) | Required, Read-only | - | List<NatureBattleStylePreference> getMoveBattleStylePreferences() | setMoveBattleStylePreferences(List<NatureBattleStylePreference> moveBattleStylePreferences) |
| `Names` | [`List<NatureName>`](../../doc/models/nature-name.md) | Required, Read-only | - | List<NatureName> getNames() | setNames(List<NatureName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.BerryFlavorSummary;
import co.pokeapi.models.BerrySummary;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.MoveBattleStyleSummary;
import co.pokeapi.models.NatureBattleStylePreference;
import co.pokeapi.models.NatureDetail;
import co.pokeapi.models.NatureName;
import co.pokeapi.models.PokeathlonStat;
import co.pokeapi.models.PokeathlonStatChange;
import co.pokeapi.models.StatSummary;
import java.io.IOException;
import java.util.Arrays;

NatureDetail natureDetail = new NatureDetail.Builder(
    100,
    "name2",
    new StatSummary.Builder(
        "name8",
        "url2"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new StatSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new BerryFlavorSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new BerryFlavorSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new BerrySummary.Builder(
            "name6",
            "url0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new PokeathlonStatChange.Builder(
            1,
            new PokeathlonStat.Builder(
                "power",
                "https://pokeapi.co/api/v2/pokeathlon-stat/2/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new NatureBattleStylePreference.Builder(
            0,
            224,
            new MoveBattleStyleSummary.Builder(
                "name6",
                "url0"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new NatureName.Builder(
            "name0",
            new LanguageSummary.Builder(
                "name2",
                "url6"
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

