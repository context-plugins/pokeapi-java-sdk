
# Stat Detail

*This model accepts additional fields of type Object.*

## Structure

`StatDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `GameIndex` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getGameIndex() | setGameIndex(int gameIndex) |
| `IsBattleOnly` | `Boolean` | Optional | - | Boolean getIsBattleOnly() | setIsBattleOnly(Boolean isBattleOnly) |
| `AffectingMoves` | [`AffectingMoves`](../../doc/models/affecting-moves.md) | Required, Read-only | - | AffectingMoves getAffectingMoves() | setAffectingMoves(AffectingMoves affectingMoves) |
| `AffectingNatures` | [`AffectingNatures1`](../../doc/models/affecting-natures-1.md) | Required, Read-only | - | AffectingNatures1 getAffectingNatures() | setAffectingNatures(AffectingNatures1 affectingNatures) |
| `AffectingItems` | [`List<AffectingItem>`](../../doc/models/affecting-item.md) | Required, Read-only | - | List<AffectingItem> getAffectingItems() | setAffectingItems(List<AffectingItem> affectingItems) |
| `Characteristics` | [`List<CharacteristicSummary>`](../../doc/models/characteristic-summary.md) | Required, Read-only | - | List<CharacteristicSummary> getCharacteristics() | setCharacteristics(List<CharacteristicSummary> characteristics) |
| `MoveDamageClass` | [`MoveDamageClassSummary`](../../doc/models/move-damage-class-summary.md) | Required | - | MoveDamageClassSummary getMoveDamageClass() | setMoveDamageClass(MoveDamageClassSummary moveDamageClass) |
| `Names` | [`List<StatName>`](../../doc/models/stat-name.md) | Required, Read-only | - | List<StatName> getNames() | setNames(List<StatName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AffectingItem;
import co.pokeapi.models.AffectingMoves;
import co.pokeapi.models.AffectingNatures1;
import co.pokeapi.models.CharacteristicSummary;
import co.pokeapi.models.Decrease1;
import co.pokeapi.models.Decrease2;
import co.pokeapi.models.Increase1;
import co.pokeapi.models.Increase2;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.Move;
import co.pokeapi.models.MoveDamageClassSummary;
import co.pokeapi.models.StatDetail;
import co.pokeapi.models.StatName;
import java.io.IOException;
import java.util.Arrays;

StatDetail statDetail = new StatDetail.Builder(
    186,
    "name6",
    116,
    new AffectingMoves.Builder(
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
    .build(),
    new AffectingNatures1.Builder(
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
    .build(),
    Arrays.asList(
        new AffectingItem.Builder(
            "protein",
            "https://pokeapi.co/api/v2/item/46/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new CharacteristicSummary.Builder(
            "url8"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new MoveDamageClassSummary.Builder(
        "name6",
        "url0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new StatName.Builder(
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
.isBattleOnly(false)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

