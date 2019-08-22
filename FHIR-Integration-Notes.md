
## Label File Format

```
{
  "resourceType": "Bundle",
  "type": "collection",
  "entry": [
    {
      "resourceType": "ClarkLabels",
      "subject": {
        "reference": "Patient/54507492"
      },
      "label": {
        "value": 1
      }
    }
  ]
}
```

## Export File Format

```
{
  "resourceType": "Bundle",
  "type": "collection",
  "entry": [
    {
      "resourceType": "ClarkDecision",
      "subject": {
        "reference": "Patient/54507492"
      },
      "decision": {
        "confidences": {
          "class1": 0.5,
          "class2": 0.3
        }
      }
    }
  ]
}
```