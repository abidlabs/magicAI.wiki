GET /api/settings/  
POST /api/settings/

```
{
  "DATASETS": {
    "DATASET_1": {
      "NAME": "",
      "DB_URL": "",
      "METRIC_COLUMN": ""
    },
    "DATASET_2": {
      "NAME": "",
      "DB_URL": "",
      "METRIC_COLUMN": ""
    }
  }
}
```
* POST overrides entire settings file, so pass full json (can change to specific fields later if needed) 
 