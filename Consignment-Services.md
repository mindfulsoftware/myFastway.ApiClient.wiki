## Note: This is future functionality, endpoints and response objects a subject to change

#### Response Object
```json
{
  "ServiceId": 0,
  "Code": "",
  "Name": "",
  "Description": "",
  "ChargeLevel": "",
  "Items": [
    {
      "ServiceItemId": 0,
      "Code": "",
      "Description": "",
      "Price": 0
    }
  ]
}
```
The charge level of a service can either be (**C**)onsignment or (**I**)tem level.  

Consignment level services are mandatory by nature and applied automatically to the consignment, typical consignment level services may be Fuel or on-forwarding surcharges

