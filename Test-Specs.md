```json
{
  "published": true,
  "paths": true,
  "stylesheets": true,
  "styleElements": true,
  "size": true,
  "dataUriSize": true,
  "ratioOfDataUriSize": true,
  "gzippedSize": false,
  "simplicity": true,
  "rules": true,
  "selectors": true,
  "mostIdentifier": true,
  "mostIdentifierSelector": true,
  "lowestCohesion": true,
  "lowestCohesionSelector": true,
  "totalUniqueFontSizes": true,
  "uniqueFontSize": true,
  "totalUniqueFontFamilies": true,
  "uniqueFontFamily": true,
  "totalUniqueColors": true,
  "uniqueColor": true,
  "idSelectors": true,
  "universalSelectors": true,
  "unqualifiedAttributeSelectors": true,
  "javascriptSpecificSelectors": "[#\\.]js\\-",
  "userSpecifiedSelectors": false,
  "importantKeywords": true,
  "floatProperties": true,
  "mediaQueries": true,
  "propertiesCount": 10,
  "requestOptions": {}
}
```


```json
{
  "defaults": {
    "suiteName": "StyleStats Test Suite for sample.css",
    "text": "{metric}: {actual} should be {operation} {expected}",
    "operation": "<",
    "reporter": "spec"
  },
  "results": {
    "simplicity": {
      "min": 0.4
    },
    "size": 20000,
    "dataUriSize": 8000,
    "idSelectors": 20,
    "importantKeywords": {
      "min": 2,
      "max": 8
    },
    "javascriptSpecificSelectors": 1
  }
}
```
