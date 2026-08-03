
# Paginated Machine Summary List

*This model accepts additional fields of type Object.*

## Structure

`PaginatedMachineSummaryList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Count` | `int` | Required | - | int getCount() | setCount(int count) |
| `Next` | `String` | Optional | - | String getNext() | setNext(String next) |
| `Previous` | `String` | Optional | - | String getPrevious() | setPrevious(String previous) |
| `Results` | [`List<MachineSummary>`](../../doc/models/machine-summary.md) | Required | - | List<MachineSummary> getResults() | setResults(List<MachineSummary> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.MachineSummary;
import co.pokeapi.models.PaginatedMachineSummaryList;
import java.io.IOException;
import java.util.Arrays;

PaginatedMachineSummaryList paginatedMachineSummaryList = new PaginatedMachineSummaryList.Builder(
    123,
    Arrays.asList(
        new MachineSummary.Builder(
            "url0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.next("http://api.example.org/accounts/?offset=400&limit=100")
.previous("http://api.example.org/accounts/?offset=200&limit=100")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

