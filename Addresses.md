## Endpoints

Endpoint  | Verb | Paging | Description
--------- |--------|:------:|------------
/api/addresses/localities | GET|Y| returns all localities
/api/addresses/localities/{locality}/postalcodes | GET|| returns all postcodes for a given locality
/api/addresses/postalcodes/{postalcode}/localities| GET|| returns all localities for a given postal code
/api/addresses/serviced-by | POST|| returns Franchise and Courier information for a given address
/api/addresses/validate | POST|| validates and geocodes a given address


### localities
#### /api/addresses/localities
##### Response
```json
{
    "data": [
        "AARONS PASS",
        "ABBA RIVER",
        "ABBEY",
        "ABBEYARD",
        "ABBEYWOOD"
    ]
}
```

#### /api/addresses/localities/{locality}/postalcodes
##### Response
```json
{
    "data": [
        "2000",
        "2001"
    ]
}
```

#### /api/addresses/postalcodes/{postalcode}/localities
##### Response
```json
{
    "data": [
        "SYDNEY SOUTH",
        "THE ROCKS",
        "DAWES POINT",
        "MILLERS POINT",
        "BARANGAROO",
        "HAYMARKET",
        "SYDNEY",
        "PARLIAMENT HOUSE"
    ]
}
```


### Serviced-By
Once an address is validated, a call can be made to check whether that address is serviced by Fastway.  It is possible to have a valid address which is in a location not currently covered by our network

#### Request 
```json
{
  "fromRF": "",
  "locality": "",
  "postalCode": "",
  "lat": 0,
  "lng": 0
}
```

#### Response
```json
{
  "Deeded": true,
  "RF": "", 
  "CF": "",
  "Zone": "",
  "SubDepot": ""
}
```

### Validate
When creating a consignment (or new contact as part of a consignment) the from and to addresses have to be considered valid.  The key rules for  valid address are:

* a street address is provided
* a locality (suburb) is provided
* a postcode is provided
* a valid country is provided (AU, NZ or ZA)
* a valid lat and lng are provided (or returned from our geocoding search)

#### Request
```json
{
  "streetAddress": "73 Katoomba Street",
  "additionalDetails": "",
  "locality": "Katoomba",
  "stateOrProvince": "NSW",
  "postalCode": "2780",
  "country": "AU"
}
```

If a lat and lng are not provided, a geocoding call will be made to calculate the values.  As this call is an expensive operation, it is recommended that once you have successfully geocoded your address, that the co-ordinates are saved for future use.

```json
{
  "streetAddress": "73 Katoomba Street",
  "additionalDetails": "",
  "locality": "Katoomba",
  "stateOrProvince": "NSW",
  "postalCode": "2780",
  "country": "AU",
  "lat": -33.7140419,
  "lng": 150.3107353
}
```

Any lat and lng values that are provided are considered to be correct


#### Response

```json
{
  "data": {
    "addressId": 0,
    "streetAddress": "",
    "additionalDetails": "",
    "locality": "",
    "stateOrProvince": "",
    "postalCode": "",
    "country": "",
    "userCreated": false,
    "placeId": "",
    "lat": 0.000000,
    "lng": 0.000000,
    "hash": "",
    "updatedOn": "2018-08-17T15:40:10.2152519+10:00",
    "updatedBy": ""
  }
}
```

If multiple matches of this address occur, the HTTP response code will be 400 with a body similar to:
```json
{
  "errors": [
    { 
      "code": "GEO_ADDR_VAL",
      "message": "Address validation failed, multiple matches found (address supplied: 1 Clarence St, Sydney NSW 2000, AU)",
      "suggestedValues": [
        "10 Clarence St, Sydney NSW 2000, AU",
        "11 Clarence St, Sydney NSW 2000, AU"
      ]
    }
  ]
}
```
If no matches of this address occur, the HTTP response code will be 400 with a body similar to:
```json
{
  "errors": [
    { 
      "code": "GEO_ADDR_VAL",
      "message": "Address validation failed, zero matches found (address supplied: 1 Clarence St, Sydney NSW 2000, AU)"
    }
  ]
}
```
If we can't find the locality but can find the post code, the HTTP response code will be 400 with a body similar to:
```json
{
  "errors": [
    { 
      "code": "PSC_PC_NF",
      "message": "Suburb with name 'Saint Ives' cannot be found",
      "suggestedValues": [
        "ST IVES",
        "ST IVES CHASE"
      ]
    }
  ]
}
```
If we can't find the post code but can find the locality, the HTTP response code will be 400 with a body similar to:
```json
{
  "errors": [
    { 
      "code": "PSC_PC_NF",
      "message": "Post code with value '9999' cannot be found",
      "suggestedValues": [
        "2075",
      ]
    }
  ]
}
```
If neither the locality or post code can be found, the HTTP response code will be 400 with a body similar to:
```json
{
  "errors": [
    { 
      "code": "PSC_PC_NF",
      "message": "Cannot find suburb 'Somewhere' at post code '9999'"
    }
  ]
}
```

