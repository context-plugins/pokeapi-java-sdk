
# Paginated Move Meta Category Summary List

*This model accepts additional fields of type Object.*

## Structure

`PaginatedMoveMetaCategorySummaryList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Count` | `int` | Required | - | int getCount() | setCount(int count) |
| `Next` | `String` | Optional | - | String getNext() | setNext(String next) |
| `Previous` | `String` | Optional | - | String getPrevious() | setPrevious(String previous) |
| `Results` | [`List<MoveMetaCategorySummary>`](../../doc/models/move-meta-category-summary.md) | Required | - | List<MoveMetaCategorySummary> getResults() | setResults(List<MoveMetaCategorySummary> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.MoveMetaCategorySummary;
import co.pokeapi.models.PaginatedMoveMetaCategorySummaryList;
import java.io.IOException;
import java.util.Arrays;

PaginatedMoveMetaCategorySummaryList paginatedMoveMetaCategorySummaryList = new PaginatedMoveMetaCategorySummaryList.Builder(
    123,
    Arrays.asList(
        new MoveMetaCategorySummary.Builder(
            "name6",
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

