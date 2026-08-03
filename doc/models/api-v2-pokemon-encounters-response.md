
# Api V2 Pokemon Encounters Response

*This model accepts additional fields of type Object.*

## Structure

`ApiV2PokemonEncountersResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LocationArea` | [`LocationArea`](../../doc/models/location-area.md) | Required | - | LocationArea getLocationArea() | setLocationArea(LocationArea locationArea) |
| `VersionDetails` | [`List<VersionDetail4>`](../../doc/models/version-detail-4.md) | Required | - | List<VersionDetail4> getVersionDetails() | setVersionDetails(List<VersionDetail4> versionDetails) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ApiV2PokemonEncountersResponse;
import co.pokeapi.models.ConditionValues;
import co.pokeapi.models.EncounterDetails1;
import co.pokeapi.models.LocationArea;
import co.pokeapi.models.Method;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail4;
import java.io.IOException;
import java.util.Arrays;

ApiV2PokemonEncountersResponse apiV2PokemonEncountersResponse = new ApiV2PokemonEncountersResponse.Builder(
    new LocationArea.Builder(
        "cerulean-city-area",
        "https://pokeapi.co/api/v2/location-area/281/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new VersionDetail4.Builder(
            Arrays.asList(
                new EncounterDetails1.Builder(
                    100D,
                    Arrays.asList(
                        new ConditionValues.Builder(
                            "slot2-sapphire",
                            "https://pokeapi.co/api/v2/encounter-condition-value/10/"
                        )
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                    ),
                    10D,
                    new Method.Builder(
                        "surf",
                        "https://pokeapi.co/api/v2/encounter-method/5/"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    10D
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            ),
            100D,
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
.build();
```

