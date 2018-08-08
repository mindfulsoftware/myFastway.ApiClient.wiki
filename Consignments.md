## Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|------------
/api/consignments/ | GET|Y| returns all consignments
/api/consignments/{id} | GET|| returns consignment for a given Id
/api/consignments/{id}/labels | GET|| returns all labels for a given consignment
/api/consignments/{id}/labels/{label} | GET|| returns a label for a given consignment
/api/consignments/{id}/pending | GET|| returns pending consignments
/api/consignments/quote | POST|| returns quote
/api/consignments/ | POST|| create new consignments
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
			"MyItemCode" : 0,
			"WeightDead" : 0,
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
		"ContactCode" : 0
	},
	"Items" : [
		{
			"Quantity" : 0,
			"PackageType" : "P",
			"MyItemCode" : 0,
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
	"To" : {
		"ContactCode" : 0
	},
	"Items" : [
		{
			"Quantity" : 0,
			"Reference" : "",
			"PackageType" : "P",
			"MyItemCode" : 0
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
