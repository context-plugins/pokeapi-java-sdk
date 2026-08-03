
# Chain

*This model accepts additional fields of type Object.*

## Structure

`Chain`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EvolutionDetails` | `List<Object>` | Required | - | List<Object> getEvolutionDetails() | setEvolutionDetails(List<Object> evolutionDetails) |
| `EvolvesTo` | [`List<EvolvesTo>`](../../doc/models/evolves-to.md) | Required | - | List<EvolvesTo> getEvolvesTo() | setEvolvesTo(List<EvolvesTo> evolvesTo) |
| `IsBaby` | `boolean` | Required | - | boolean getIsBaby() | setIsBaby(boolean isBaby) |
| `Species` | [`Species`](../../doc/models/species.md) | Required | - | Species getSpecies() | setSpecies(Species species) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.BaseForm;
import co.pokeapi.models.Chain;
import co.pokeapi.models.EvolutionDetail;
import co.pokeapi.models.EvolvedForm;
import co.pokeapi.models.EvolvesTo;
import co.pokeapi.models.Gender;
import co.pokeapi.models.HeldItem;
import co.pokeapi.models.Item;
import co.pokeapi.models.Location;
import co.pokeapi.models.Region;
import co.pokeapi.models.Species;
import co.pokeapi.models.Trigger;
import co.pokeapi.models.VersionGroup;
import java.io.IOException;
import java.util.Arrays;

Chain chain = new Chain.Builder(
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
.build();
```

