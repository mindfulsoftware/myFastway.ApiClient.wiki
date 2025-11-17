## Endpoints

Endpoint  | Verb | Paging | Description
--------- |--------|:------:|------------
[/api/addresses/localities](#localities) | GET|Y| returns all localities
[/api/addresses/localities/{locality}/postalcodes](#localities-postcodes) | GET|| returns all postcodes for a given locality
[/api/addresses/postalcodes/{postalcode}/localities](#postcodes-localities) | GET|| returns all localities for a given postal code
[/api/addresses/serviced-by](#serviced-by) | POST|| returns Franchise and Courier information for a given address
[/api/addresses/agents/near-by](#agents-nearby) | POST|| returns Service Agents for a given address
[/api/addresses/validate](#validate) | POST|| validates and geocodes a given address


### [localities](#localities)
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
### [localities-postcodes](#localities-postcodes)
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
### [postcodes-localities](#postcodes-localities)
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


### [Serviced-By](#serviced-by)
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

**fromRF** - The Regional Franchise where the Parcel will be being collected from.  A list of Franchise Codes can be found [here](/mindfulsoftware/myFastway.ApiClient/wiki/Codes%EA%9E%89-Franchise-Codes)

**locality** - The delivery Locality / Suburb

**postalCode** - The delivery Postcode

**lat** - The delivery Latitude

**lng** - The delivery Longitude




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

**Deeded** - The delivery address, is deeded within the Fastway network.  The delivery will not be on-forwarded to a agent (or for NZ attract Rural Services)

**RF** - The Regional Franchise responsible for delivery 

**CF** - The Courier Franchise responsible for delivery 

**Zone** - In the case where the delivery will be on-forwarded, this field will be populated with the on-forwarding zone (typically ONF1, ONF2, etc)

When delivery is into an onforward area, Fastway are arranging the delivery via an onforward agent, however a delivery to door is still expected. There are situations where service cycles are limited and the final mile delivery agent or Fastway may contact the receiver to see if they want to arrange collection from a township etc to get it quicker, however delivery to door is still the standard Fastway service


**SubDepot** - Within New Zealand, there a localised smaller depots. This is populated with the SubDepot code, if one is to be used for the delivery


### [Agents Nearby](#agents-nearby)
By passing an address, nearby Service Agents will be returned.

#### Request 
```json
{
  "streetAddress": "",
  "locality": "",
  "stateOrProvince": "",
  "postalCode": "",
  "country": "AU"
}
```

#### Response
```json
{
    "identifier": "",
    "storeName": "",
    "tradingHours": "",
    "streetAddress": "",
    "locality": "",
    "state": "",
    "lat": 0,
    "lng": 0,
    "maxWeightDead": 0,
    "singleDimensionLimit": 0,
    "dimensionCombinedMax": 0,
    "collectionsEnabled": true,
    "dropOffEnabled": true,
    "returnsEnabled": true,
    "distanceInMetres": 0,
}
```

**identifier** - The Service Agents unique identitfier

**storeName** - The Service Agents Store name

**tradingHours** - The Service Agents trading hours

**streetAddress** - The street address of the Service Agents address

**locality** - The Suburb / Locality of the Service Agents address

**state** - The State of the Service Agents address

**lat** - The latitude of the Service Agent

**lng** - The longitude of the Service Agent

**maxWeightDead** - The maximum dead weight accepted

**singleDimensionLimit** - The maximum of a single dimension (length, width or height) accepted

**dimensionCombinedMax** - The maximum of the length, width and height added 

**collectionsEnabled** - The Service Agent is accepting collections

**dropOffEnabled** - The Service Agent is accepting drop offs 

**returnsEnabled** - The Service Agent is accepting returns

**distanceInMetres** - The distance to the store (metres) from the address provided



### [Validate](#validate)
When creating a consignment (or new contact as part of a consignment) the from and to addresses have to be considered valid (see [address validation](/mindfulsoftware/myFastway.ApiClient/wiki/Principles%EA%9E%89-Address-Validation))

#### Request
```json
{
  "streetAddress": "100 Katoomba Street",
  "additionalDetails": "",
  "locality": "Katoomba",
  "stateOrProvince": "NSW",
  "postalCode": "2780",
  "country": "AU"
}
```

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
