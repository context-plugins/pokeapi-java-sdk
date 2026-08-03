
# Api V2 Meta Response

*This model accepts additional fields of type Object.*

## Structure

`ApiV2MetaResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DeployDate` | `String` | Optional | - | String getDeployDate() | setDeployDate(String deployDate) |
| `Hash` | `String` | Optional | - | String getHash() | setHash(String hash) |
| `Tag` | `String` | Optional | - | String getTag() | setTag(String tag) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ApiV2MetaResponse;
import java.io.IOException;

ApiV2MetaResponse apiV2MetaResponse = new ApiV2MetaResponse.Builder()
    .deployDate("deploy_date8")
    .hash("hash0")
    .tag("tag2")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

