# Data dictionary

The supplied CSV contains 12 fields. The target variable is `CO2 Emissions(g/km)`.

| Column | Description | Type |
|---|---|---|
| `Make` | Vehicle manufacturer / make | Categorical |
| `Model` | Vehicle model | Categorical |
| `Vehicle Class` | Vehicle segment/class | Categorical |
| `Engine Size(L)` | Engine displacement in litres | Numeric |
| `Cylinders` | Number of engine cylinders | Numeric / discrete |
| `Transmission` | Transmission specification | Categorical |
| `Fuel Type` | Fuel category code | Categorical |
| `Fuel Consumption City (L/100 km)` | City fuel consumption in litres per 100 km | Numeric |
| `Fuel Consumption Hwy (L/100 km)` | Highway fuel consumption in litres per 100 km | Numeric |
| `Fuel Consumption Comb (L/100 km)` | Combined fuel consumption in litres per 100 km | Numeric |
| `Fuel Consumption Comb (mpg)` | Combined fuel economy in miles per gallon | Numeric |
| `CO2 Emissions(g/km)` | Tailpipe CO₂ emissions in grams per kilometre; modelling target | Numeric |

## Fuel type codes used in the project materials

| Code | Meaning |
|---|---|
| `X` | Regular gasoline |
| `Z` | Premium gasoline |
| `D` | Diesel |
| `E` | Ethanol (E85) |
| `N` | Natural gas |

**Caution:** category-level comparisons are descriptive. The dataset does not include all potential confounders, and one natural-gas record remains after exact duplicate removal in the supplied sample.
