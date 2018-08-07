## Endpoints

Endpoint  | Verb | Paging | Description
--------- |--------|:------:|------------
/api/addresses/ | GET|Y| returns all addresses
/api/addresses/{addressId} | GET|| returns address for a given Id
/api/addresses/localities | GET|Y| returns all localities
/api/addresses/localities/{locality}/postalcodes | GET|| returns all postcodes for a given locality
/api/addresses/postalcodes/{postalcode}/localities| GET|| returns all localities for a given postal code
/api/addresses/ | POST|| create new Address
/api/addresses/serviced-by | POST|| returns Franchise and Courier information for a given address
/api/addresses/validate | POST|| validates and geocodes a given address
/api/addresses/ | PUT|| updates existing Contact



### serviced-by
#### Request Object
```json
{
  "streetAddress": "",
  "additionalDetails": "",
  "locality": "",
  "stateOrProvince": "",
  "postalCode": "",
  "country": "",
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
### localities
