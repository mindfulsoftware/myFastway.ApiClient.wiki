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