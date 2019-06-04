## Summary
Resellers have the ability to consign from anywhere within the Fastway network.  To become a reseller,  please contact your Account Manager to determine if this product is right for you

## Consigning - Additional Properties 
To consign as a reseller, an additional fields are required:

A **ConTypeId** property is required to be set to **5**
A validated **from** address object.  The from address is required to be within the Fastway network

```json
{
  "ConTypeId": 5    
  "From": {
    "ContactCode": "",
    "BusinessName": "",
    "ContactName": "",
    "PhoneNumber": "",
    "Email": "",
    "Address": {
      "AddressId": 0,
      "StreetAddress": "",
      "AdditionalDetails": "",
      "Locality": "",
      "StateOrProvince": "",
      "PostalCode": "",
      "Country": "",
      "Lat": 0,
      "Lng": 0,
      "Hash": ""
    }
  },
  ....
}
```

