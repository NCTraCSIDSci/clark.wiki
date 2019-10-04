A property summary is returned by the FHIR loading process to describe the resource properties that could be used for machine learning.

```
{
    “patient”: {
       “properties”: {
           “age”: {
               “display”: “Age”,
               “type”: “continuous”,
               “percentDefined”: 100
           },
           “race”: {
               “display”: “Race”,
               “type”: “categorical”,
               “percentDefined”: 100,
               “num_categories”: 5,
               “histogram”: {
                    “white”: 500,
                    “black”: 250,
                    “hispanic”: 300,
               },
           },
       },
       “requiresAggregation”: false,
    },
    “labs”: {
    }
}
```