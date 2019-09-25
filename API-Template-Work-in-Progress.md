```
[{
  "resourceId": {
    "selectedField": {
      "aggregationMethod": {
        "type": "aggregationId",
        "options": {"see":"below"}
      },
      "transformation": {
        "type": "transformationId",
        "options": {"see":"below"}
      }
    }
  }
},
{
  "aggregationMethods": {
    "max": {},
    "min": {},
    "recent": {},
    "oldest": {},
    "recentMin": {
      "lookback": [5, "time duration"]
    },
    "recentMax": {
      "lookback": [5, "time duration"]
    }
  },
  "transformationMethods": {
    "none": {},
    "bin": {
      "binEdges": [1,3,4,10]
    },
    "oneHot": {},
    "categoricalBin": {
      "bins": {
        "bin1": ["type1", "type3", "type5"],
        "bin2": ["type2", "type4", "type6"]
      }
    }
  }
}]
```