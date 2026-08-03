
# Encounter Method Detail

*This model accepts additional fields of type Object.*

## Structure

`EncounterMethodDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Order` | `Integer` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` | Integer getOrder() | setOrder(Integer order) |
| `Names` | [`List<EncounterMethodName>`](../../doc/models/encounter-method-name.md) | Required, Read-only | - | List<EncounterMethodName> getNames() | setNames(List<EncounterMethodName> names) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EncounterMethodDetail;
import co.pokeapi.models.EncounterMethodName;
import co.pokeapi.models.LanguageSummary;
import java.io.IOException;
import java.util.Arrays;

EncounterMethodDetail encounterMethodDetail = new EncounterMethodDetail.Builder(
    206,
    "name6",
    Arrays.asList(
        new EncounterMethodName.Builder(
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
    )
)
.order(194)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

