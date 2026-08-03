
# Sprites 1

*This model accepts additional fields of type String.*

## Structure

`Sprites1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FrontDefault` | `String` | Optional | - | String getFrontDefault() | setFrontDefault(String frontDefault) |
| `AdditionalProperties` | `Map<String, String>` | Optional | - | String getAdditionalProperty(String key) | additionalProperty(String key, String value) |

## Example

```java
import co.pokeapi.models.Sprites1;

Sprites1 sprites1 = new Sprites1.Builder()
    .frontDefault("https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png")
.additionalProperty("back_default", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/1.png")
.additionalProperty("back_female", "Sprites1_additionalProperties9")
.additionalProperty("back_shiny", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/shiny/1.png")
.additionalProperty("back_shiny_female", "Sprites1_additionalProperties1")
.additionalProperty("front_female", "Sprites1_additionalProperties2")
.additionalProperty("front_shiny", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/shiny/1.png")
.additionalProperty("front_shiny_female", "Sprites1_additionalProperties4")
    .build();
```

