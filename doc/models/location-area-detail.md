
# Location Area Detail

*This model accepts additional fields of type Object.*

## Structure

`LocationAreaDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `GameIndex` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getGameIndex() | setGameIndex(int gameIndex) |
| `EncounterMethodRates` | [`List<EncounterMethodRate>`](../../doc/models/encounter-method-rate.md) | Required, Read-only | - | List<EncounterMethodRate> getEncounterMethodRates() | setEncounterMethodRates(List<EncounterMethodRate> encounterMethodRates) |
| `Location` | [`LocationSummary`](../../doc/models/location-summary.md) | Required | - | LocationSummary getLocation() | setLocation(LocationSummary location) |
| `Names` | [`List<LocationAreaName>`](../../doc/models/location-area-name.md) | Required, Read-only | - | List<LocationAreaName> getNames() | setNames(List<LocationAreaName> names) |
| `PokemonEncounters` | [`List<PokemonEncounter>`](../../doc/models/pokemon-encounter.md) | Required, Read-only | - | List<PokemonEncounter> getPokemonEncounters() | setPokemonEncounters(List<PokemonEncounter> pokemonEncounters) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ConditionValues;
import co.pokeapi.models.EncounterDetails;
import co.pokeapi.models.EncounterMethod;
import co.pokeapi.models.EncounterMethodRate;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.LocationAreaDetail;
import co.pokeapi.models.LocationAreaName;
import co.pokeapi.models.LocationSummary;
import co.pokeapi.models.Method;
import co.pokeapi.models.Pokemon1;
import co.pokeapi.models.PokemonEncounter;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail1;
import co.pokeapi.models.VersionDetail2;
import java.io.IOException;
import java.util.Arrays;

LocationAreaDetail locationAreaDetail = new LocationAreaDetail.Builder(
    70,
    "name8",
    0,
    Arrays.asList(
        new EncounterMethodRate.Builder(
            new EncounterMethod.Builder(
                "old-rod",
                "https://pokeapi.co/api/v2/encounter-method/2/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            Arrays.asList(
                new VersionDetail1.Builder(
                    5,
                    new Version.Builder(
                        "ruby",
                        "https://pokeapi.co/api/v2/version/7/"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new LocationSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new LocationAreaName.Builder(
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
    ),
    Arrays.asList(
        new PokemonEncounter.Builder(
            new Pokemon1.Builder(
                "gloom",
                "https://pokeapi.co/api/v2/pokemon/44/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            Arrays.asList(
                new VersionDetail2.Builder(
                    new Version.Builder(
                        "ruby",
                        "https://pokeapi.co/api/v2/version/7/"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    60,
                    new EncounterDetails.Builder(
                        20,
                        30,
                        60,
                        new Method.Builder(
                            "surf",
                            "https://pokeapi.co/api/v2/encounter-method/5/"
                        )
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                    )
                    .conditionValues(new ConditionValues.Builder(
                            "name0",
                            "url4"
                        )
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build())
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

