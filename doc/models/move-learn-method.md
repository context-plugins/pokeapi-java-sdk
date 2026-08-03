
# Move Learn Method

*This model accepts additional fields of type Object.*

## Structure

`MoveLearnMethod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Url` | `String` | Required | - | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.MoveLearnMethod;
import java.io.IOException;

MoveLearnMethod moveLearnMethod = new MoveLearnMethod.Builder(
    "level-up",
    "https://pokeapi.co/api/v2/move-learn-method/1/"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

