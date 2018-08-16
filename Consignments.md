## Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|------------
/api/consignments | GET|Y| returns all consignments
/api/consignments/{id} | GET|| returns consignment for a given Id
/api/consignments/{id}/labels | GET|| returns all labels for a given consignment
/api/consignments/{id}/labels/{label} | GET|| returns a label for a given consignment
/api/consignments/{id}/pending | GET|| returns pending consignments
/api/consignments/quote | POST|| returns quote
/api/consignments | POST|| create new consignments
/api/consignments/deleted-reasons | GET|| gets the deleted reason id's
/api/consignments/{id}/{deleteReasonId} | DELETE|| deletes a consignment with a given reason

## Request Objects
### New To Contact

```json
{
	"To" : {
		"ContactCode" : "",
		"BusinessName" : "",
		"ContactName" : "",
		"PhoneNumber" : "",
		"Email" : "",
		"Address" : {
			"AddressId" : 0,
			"StreetAddress" : "",
			"AdditionalDetails" : "",
			"Locality" : "",
			"StateOrProvince" : "",
			"PostalCode" : "",
			"Lat" : 0,
			"Lng" : 0,
			"LatLngHash" : "",
			"Hash" : ""
		}
	},
	"Items" : [
		{
			"Quantity" : 0,
			"Reference" : "",
			"PackageType" : "P",
			"WeightDead" : 0,
			"WeightCubic" : 0,
			"Length" : 0,
			"Width" : 0,
			"Height" : 0
		},
		{
			"Quantity" : 0,
			"PackageType" : "S",
			"SatchelSize" : "A4"
		}
	],
	"InstructionsPublic" : "",
	"InstructionsPrivate" : "",
	"ExternalRef1" : "",
	"ExternalRef2" : ""
}
```

### Known To Contact

``` json
{
	"To" : {
		"ContactId" : 0
	},
	"Items" : [
		{
			"Quantity" : 0,
			"PackageType" : "P",
			"WeightDead" : 0,
			"Length" : 0,
			"Width" : 0,
			"Height" : 0
		},
		{
			"Quantity" : 0,
			"Reference" : "",
			"PackageType" : "S",
			"SatchelSize" : "A4"
		}
	],
	"InstructionsPublic" : "",
	"InstructionsPrivate" : "",
	"ExternalRef1" : "",
	"ExternalRef2" : ""
}
```

### My Item

```json
{
  "To": {
    "ContactId": 0
  },
  "Items": [
    {
      "Quantity": 0,
      "PackageType": "P",
      "WeightDead": 0,
      "Length": 0,
      "Width": 0,
      "Height": 0
    },
    {
      "Quantity": 0,
      "Reference": "",
      "PackageType": "S",
      "SatchelSize": "A4"
    }
  ],
  "InstructionsPublic": "",
  "InstructionsPrivate": "",
  "ExternalRef1": "",
  "ExternalRef2": ""
}
```
### Quote
#### Request Object
The quote end point accepts a consignment object in one of the shapes provided above.
#### Response Object
```json
{
  "data": {
    "price": 17.220000,
    "tax": 1.722000,
    "total": 18.942000,
    "items": [{
        "productType": "Labels",
        "description": "A4 satchel",
        "quantity": 1,
        "price": 7.450000,
        "tax": 0.745000,
        "total": 8.195000
      }, {
        "productType": "Labels",
        "description": "Parcel of 5.00kg dead, 0.63kg cubic (25cm x 10cm x 10cm)",
        "quantity": 1,
        "price": 9.770000,
        "tax": 0.977000,
        "total": 10.747000
      }
    ]
  }
}
```
### Consign
#### Request Object
The consign end point accepts a consignment object in one of the shapes provided above.
#### Response Object
```json
{
  "data": {
    "consignmentId": 21303
  }
}
```

### Deleted Reasons
#### Response Object
```json
{
  "data": [
    {
      "id": 3,
      "description": "Created in Error"
    },
    {
      "id": 4,
      "description": "Duplicate"
    }
  ]
}
```
