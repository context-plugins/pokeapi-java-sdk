
# Encounter Method Rate

*This model accepts additional fields of type Object.*

## Structure

`EncounterMethodRate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EncounterMethod` | [`EncounterMethod`](../../doc/models/encounter-method.md) | Required | - | EncounterMethod getEncounterMethod() | setEncounterMethod(EncounterMethod encounterMethod) |
| `VersionDetails` | [`List<VersionDetail1>`](../../doc/models/version-detail-1.md) | Required | - | List<VersionDetail1> getVersionDetails() | setVersionDetails(List<VersionDetail1> versionDetails) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EncounterMethod;
import co.pokeapi.models.EncounterMethodRate;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail1;
import java.io.IOException;
import java.util.Arrays;

EncounterMethodRate encounterMethodRate = new EncounterMethodRate.Builder(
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
.build();
```

