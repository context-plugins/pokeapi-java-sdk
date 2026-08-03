
# Version Detail 2

*This model accepts additional fields of type Object.*

## Structure

`VersionDetail2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Version` | [`Version`](../../doc/models/version.md) | Required | - | Version getVersion() | setVersion(Version version) |
| `MaxChance` | `int` | Required | - | int getMaxChance() | setMaxChance(int maxChance) |
| `EncounterDetails` | [`EncounterDetails`](../../doc/models/encounter-details.md) | Required | - | EncounterDetails getEncounterDetails() | setEncounterDetails(EncounterDetails encounterDetails) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ConditionValues;
import co.pokeapi.models.EncounterDetails;
import co.pokeapi.models.Method;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail2;
import java.io.IOException;

VersionDetail2 versionDetail2 = new VersionDetail2.Builder(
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
.build();
```

