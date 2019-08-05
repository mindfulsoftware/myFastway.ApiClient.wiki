## Summary
Resellers have the ability to consign from anywhere within the Fastway network.  To become a reseller,  please contact your Account Manager to determine if this product is right for you

## Consigning - Additional Properties 
In addition to the standard requirements when creating a [Consignment](/mindfulsoftware/myFastway.ApiClient/wiki/Endpoints%EA%9E%89-Consignments), the following reseller options must be included:

1. A **[ConTypeId](/mindfulsoftware/myFastway.ApiClient/wiki/Codes%EA%9E%89-Consignment-Types)** property is required to be set to **5**
2. A validated **from** address object (or contactId) from within the Fastway network

Optional fields:

1. a **fromInstructionsPublic** can be added against the consignment


Note:  All [address validation](/mindfulsoftware/myFastway.ApiClient/wiki/Principles%EA%9E%89-Address-Validation) rules apply when Validating the **from** address

```json
{
  "conTypeId": 5,    
  "from": {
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
  "fromInstructionsPublic": "",  
  ....
}
```

### Known Contacts (sender or receiver) Request
As with a standard consignment, previously saved contacts can be used for both the sender and the receiver using the ContactId

```json
{
  "conTypeId": 5,    
  "from": {
    "ContactId": 0,
  },
  "to": {
    "ContactId": 0,
  },
  ....
}
```
