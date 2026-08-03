
# Evolution Chain Detail

*This model accepts additional fields of type Object.*

## Structure

`EvolutionChainDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `BabyTriggerItem` | [`ItemSummary`](../../doc/models/item-summary.md) | Required | - | ItemSummary getBabyTriggerItem() | setBabyTriggerItem(ItemSummary babyTriggerItem) |
| `Chain` | [`Chain`](../../doc/models/chain.md) | Required, Read-only | - | Chain getChain() | setChain(Chain chain) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.BaseForm;
import co.pokeapi.models.Chain;
import co.pokeapi.models.EvolutionChainDetail;
import co.pokeapi.models.EvolutionDetail;
import co.pokeapi.models.EvolvedForm;
import co.pokeapi.models.EvolvesTo;
import co.pokeapi.models.Gender;
import co.pokeapi.models.HeldItem;
import co.pokeapi.models.Item;
import co.pokeapi.models.ItemSummary;
import co.pokeapi.models.Location;
import co.pokeapi.models.Region;
import co.pokeapi.models.Species;
import co.pokeapi.models.Trigger;
import co.pokeapi.models.VersionGroup;
import java.io.IOException;
import java.util.Arrays;

EvolutionChainDetail evolutionChainDetail = new EvolutionChainDetail.Builder(
    78,
    new ItemSummary.Builder(
        "name2",
        "url6"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new Chain.Builder(
        Arrays.asList(
            ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}")
        ),
        Arrays.asList(
            new EvolvesTo.Builder(
                Arrays.asList(
                    new EvolutionDetail.Builder(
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
                        94,
                        238,
                        124,
                        50,
                        114,
                        216,
                        94,
                        false,
                        false,
                        false,
                        "party_species4",
                        "party_type8",
                        "relative_physical_stats4",
                        "time_of_day0",
                        "trade_species2",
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
                    .build()
                ),
                false,
                new Species.Builder(
                    "happiny",
                    "https://pokeapi.co/api/v2/pokemon-species/440/"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        false,
        new Species.Builder(
            "happiny",
            "https://pokeapi.co/api/v2/pokemon-species/440/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

