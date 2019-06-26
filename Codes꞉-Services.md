## Opt-In Services
Opt-In Services are assigned by your Regional Franchise.  The available Opt-In Services by country are:

Opt-In Services can be added to a Consignment Request object via the Services property (Array).  Each Service is added to the array as object containing the Service Code and the Service Item code.

```json
{
  "Services": [
    {
      "ServiceCode": "",
      "ServiceItemCode": ""
    }
  ]
}
```

Example:
To add a 'Leave at door' Service to a consignment the object would be 

```json
{
  "Services": [
    {
      "ServiceCode": "DELOPT",
      "ServiceItemCode": "ATL"
    }
  ]
}
```


### Australia
#### Delivery Options
##### Service Code: DELOPT
Service Item Code | Description
|:-----|:----|
 ATL | Leave at Door
 SEC | Signature Required
 SIG | Standard Service


### New Zealand
#### Delivery Options
##### Service Code: DELOPT
Service Item Code | Description
|:-----|:----|
 ATL | Leave at Door
 SEC | Signature Required

## Mandatory Services
Mandatory Services are automatically applied to either a Consignment as a whole, or an item within that consignment.  The Mandatory Services by country are:


### Australia

Service Code | Description | Charge Level
|-----|:----|:----
FUELSC | Fuel Surcharge | Consignment


### New Zealand

Service Code | Description | Charge Level
|-----|:----|:----
EQSC | Earthquake Surcharge | Consignment
FUELSC | Fuel Surcharge | Consignment
RUR | Rural Delivery| Item
DELSAT | Saturday Delivery | Item


