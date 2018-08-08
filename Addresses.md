## Endpoints

Endpoint  | Verb | Paging | Description
--------- |--------|:------:|------------
/api/addresses/localities | GET|Y| returns all localities
/api/addresses/localities/{locality}/postalcodes | GET|| returns all postcodes for a given locality
/api/addresses/postalcodes/{postalcode}/localities| GET|| returns all localities for a given postal code
/api/addresses/serviced-by | POST|| returns Franchise and Courier information for a given address
/api/addresses/validate | POST|| validates and geocodes a given address

### serviced-by
#### Request Object
```json
{
  "fromRF": "",
  "locality": "",
  "postalCode": "",
  "lat": 0,
  "lng": 0
}
```

#### Response Object
```json
{
  "Deeded": true,
  "RF": "", 
  "CF": "",
  "Zone": "",
  "SubDepot": ""
}
```




### validate
#### Request Object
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
or if you know the exact latitude and longitude of the address:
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
#### Response Object
HTTP Response code will be 200 if the address is valid, with an empty body. If multiple matches of this address occur, the response will be similar to:
```json
{
  "errors": [
    { 
      "code": "GEO_ADDR_VAL",
      "message": "Address validation failed, multiple matches found (address supplied: 1 Clarence St, Sydney NSW 2000, AU)",
      "suggestedValues": [
        "10 Clarence St, Sydney NSW 2000, AU)",
        "11 Clarence St, Sydney NSW 2000, AU)"
      ]
    }
  ]
}
```
If no matches of this address occur, the response will be similar to:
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

### localities

#### /api/addresses/localities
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
##### Response Object
```json
{
    "data": [
        "2000",
        "2001"
    ]
}
```

#### /api/addresses/postalcodes/{postalcode}/localities
##### Response Object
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

