
# Version Detail 1

*This model accepts additional fields of type Object.*

## Structure

`VersionDetail1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Rate` | `int` | Required | - | int getRate() | setRate(int rate) |
| `Version` | [`Version`](../../doc/models/version.md) | Required | - | Version getVersion() | setVersion(Version version) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail1;
import java.io.IOException;

VersionDetail1 versionDetail1 = new VersionDetail1.Builder(
    5,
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

