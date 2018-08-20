
## Summary

When saving or updating an address object, either as part of a Contact or Consignment, the address has to be considered valid to proceed.

The the principle validation rules for addresses supplied are:

* a street address is provided
* a locality (suburb) is provided
* a postcode is provided
* a valid country is provided (AU, NZ or ZA)
* a lat and lng are provided (optional: see validation paths below)

A typical a address object is:

```json
{
  "addressId": 0,
  "streetAddress": "",
  "additionalDetails": "",
  "locality": "",
  "stateOrProvince": "",
  "postalCode": "",
  "country": "",
  "lat": 0,
  "lng": 0,
  "userCreated": false,
}
```

## Validation Paths

### Previously saved addresses
If a non-zero **addressId** is provided,  this previous saved address is considered valid and is used without further checks.  This is the fastest method of validation


### Lat and lng provided
If valid lat and lng co-ordinates are provided, the geocoding process is skipped, with these values begin considered correct.  The **userCreated** flag set to true for all addresses with user provided co-ordinates.

### Address field only supplied
Each of the address fields is validated and geocoding is attempted on the information provided.  If geocoding is successful, a lat an lng will be returned as part of the address object.  As gecoding is an expensive operation, it is recommended that once you have successfully geocoded your address, that the co-ordinates are saved for future use.