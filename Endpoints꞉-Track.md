## Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|:-----------
/api/track/label/{label} | GET|Y| returns all tracking events for a given label

## Response Objects
### Track
```json
{
  "data": [
    {
      "franchiseCode": "",
      "franchiseName": "",
      "scanType": "",
      "labelNo": "",
      "status": "",
      "scannedDateTime": "",
      "description": "",
      "scanTypeDescription": ""
    }
  ]
}
```
See [Scan Codes](/mindfulsoftware/myFastway.ApiClient/wiki/Codes%EA%9E%89-Scan-Codes) for typically Codes and Descriptions returned





