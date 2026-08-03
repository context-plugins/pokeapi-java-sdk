
# Past Damage Relation

*This model accepts additional fields of type Object.*

## Structure

`PastDamageRelation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Generation` | [`Generation`](../../doc/models/generation.md) | Required | - | Generation getGeneration() | setGeneration(Generation generation) |
| `DamageRelations` | [`DamageRelations`](../../doc/models/damage-relations.md) | Required | - | DamageRelations getDamageRelations() | setDamageRelations(DamageRelations damageRelations) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.DamageRelations;
import co.pokeapi.models.DoubleDamageFrom;
import co.pokeapi.models.DoubleDamageTo;
import co.pokeapi.models.Generation;
import co.pokeapi.models.HalfDamageFrom;
import co.pokeapi.models.HalfDamageTo;
import co.pokeapi.models.NoDamageFrom;
import co.pokeapi.models.NoDamageTo;
import co.pokeapi.models.PastDamageRelation;
import java.io.IOException;
import java.util.Arrays;

PastDamageRelation pastDamageRelation = new PastDamageRelation.Builder(
    new Generation.Builder(
        "generation-vi",
        "https://pokeapi.co/api/v2/generation/6/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new DamageRelations.Builder(
        Arrays.asList(
            new NoDamageTo.Builder(
                "flying",
                "https://pokeapi.co/api/v2/type/3/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new HalfDamageTo.Builder(
                "bug",
                "https://pokeapi.co/api/v2/type/7/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new DoubleDamageTo.Builder(
                "poison",
                "https://pokeapi.co/api/v2/type/4/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new NoDamageFrom.Builder(
                "electric",
                "https://pokeapi.co/api/v2/type/13/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new HalfDamageFrom.Builder(
                "poison",
                "https://pokeapi.co/api/v2/type/4/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Arrays.asList(
            new DoubleDamageFrom.Builder(
                "water",
                "https://pokeapi.co/api/v2/type/11/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

