
# Version Detail 4

*This model accepts additional fields of type Object.*

## Structure

`VersionDetail4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EncounterDetails` | [`List<EncounterDetails1>`](../../doc/models/encounter-details-1.md) | Required | - | List<EncounterDetails1> getEncounterDetails() | setEncounterDetails(List<EncounterDetails1> encounterDetails) |
| `MaxChance` | `double` | Required | - | double getMaxChance() | setMaxChance(double maxChance) |
| `Version` | [`Version`](../../doc/models/version.md) | Required | - | Version getVersion() | setVersion(Version version) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ConditionValues;
import co.pokeapi.models.EncounterDetails1;
import co.pokeapi.models.Method;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail4;
import java.io.IOException;
import java.util.Arrays;

VersionDetail4 versionDetail4 = new VersionDetail4.Builder(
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
.build();
```

