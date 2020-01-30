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
/api/internationals/addresses/validate | POST|| validates consignee address


### Shipment Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|------------
/api/internationals/shipments | GET| Y | returns all international shipments
/api/internationals/shipments | POST|| creates shipment
/api/internationals/shipments/\{id\} | GET|| returns shipment for a given Id
/api/internationals/shipments/\{id\} | DELETE|| Deletes shipment for a given Id
/api/internationals/shipments?from=\{from\}&to=\{to\} | GET|Y| returns shipments for a given date range

