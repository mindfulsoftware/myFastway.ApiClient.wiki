## Contents

1. [Quick Start](#quick-start)
1. [Request Objects](#request-objects)
1. [Response Object](#response-object)

## Endpoints

### Address Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|------------
/api/internationals/addresses/countries | GET|| returns all countries
/api/internationals/addresses/countries/\{countryCode\}| GET|| returns country by code
/api/internationals/addresses/countries/\{countryCode\}/cities | GET| Y | returns cities for given country
/api/internationals/addresses/countries/\{countryCode\}/cities?startsWith=\{startsWith\} | GET|| returns cities for given country
/api/internationals/addresses/countries/\{countryCode\}/states | GET|| returns states for given country
[/api/internationals/addresses/validate](#address-validation) | POST|| validates consignee address


### Shipment Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|------------
/api/internationals/shipments | GET| Y | returns all international shipments
/api/internationals/shipments | POST|| creates shipment
/api/internationals/shipments/\{id\} | GET|| returns shipment for a given Id
/api/internationals/shipments/\{id\}/files| GET|| returns all files (meta-data only) for a given shipment
/api/internationals/shipments/\{id\}/files/{fileId} | GET|| returns given file and content for a given shipment
/api/internationals/shipments/\{id\} | DELETE|| Deletes shipment for a given Id
/api/internationals/shipments?from=\{from\}&to=\{to\} | GET|Y| returns shipments for a given date range
/api/internationals/shipments/quote | PUT || returns quotation

## [Quick Start](#quick-start)
### Minimum Information Required to ship internationally
The following is the minimum amount of information required to create a shipment. All fields below are mandatory. 

#### Shipping a Document

```json
{
  "to": {
    "code": "",
    "contactName": "",
    "phoneNumber": "",
    "email": "",
    "address": {
      "addressLine1": "",
      "addressLine2": "",
      "addressLine3": "",
      "city": "",
      "postalCode": "",
      "country": "",
    }
  },
  "productType": "PDX",
  "numberOfPieces": 1,
  "totalWeight": "1.00",
  "descriptionOfGoods": "",
  "declaredValue": "1.00",
  "attachments": [
    {
      "fileName": "",
      "fileTypeId": "",
      "contents": ""
    }
  ]
}
```

#### Shipping a Parcel

```json
{
  "to": {
    "code": "",
    "contactName": "",
    "phoneNumber": "",
    "email": "",
    "address": {
      "addressLine1": "",
      "addressLine2": "",
      "addressLine3": "",
      "city": "",
      "postalCode": "",
      "country": "",
    }
  },
  "productType": "PPX",
  "numberOfPieces": 1,
  "length": 1,
  "width": 1,
  "height": 1,
  "unit": "CM",
  "totalWeight": "1.00",
  "descriptionOfGoods": "",
  "declaredValue": "1.00",
  "attachments": [
    {
      "fileName": "",
      "fileTypeId": "",
      "contents": ""
    }
  ]
}
```

## [Request Objects](#request-objects)


### Create Shipment with known Consignee Request
This request will use a previously saved contact using the **ContactId** provided
```json
{
  "to": {
    "contactId": 0,
  },
  "productType": "PPX",
  "numberOfPieces": 1,
  "length": 1,
  "width": 1,
  "height": 1,
  "unit": "CM",
  "totalWeight": "1.00",
  "descriptionOfGoods": "",
  "declaredValue": "1.00",
  "attachments": [
    {
      "fileName": "",
      "fileTypeId": "",
      "contents": ""
    }
  ]
}
```

## [Address Validation](#address-validation)
#### /api/internationals/addresses/validate
International address validation is less restrictive than domestic, not requiring geo-coordinates focusing more on the Country, City and PostalCode values.  To Validate an address, POST the model below

```json
{
    "addressLine1": "",
    "addressLine2": "",
    "addressLine3": "",
    "city": "",
    "postalCode": "",
    "country": "",
}
```

**country** (length: 2) The country code returned from /api/internationals/addresses/countries

A successful validation will return an HttpStatusCode (200 OK), a failed validation will return a HttpStatusCode (400  BadRequest) with an array of [Error Response Objects](/mindfulsoftware/myFastway.ApiClient/wiki/home###error-response-object)

