## Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|------------
/api/consignments | GET|Y| returns all consignments
/api/consignments/{id} | GET|| returns consignment for a given Id
/api/consignments?from={from}&to={to} | GET|Y| returns consignments for a given date range
/api/consignments/{id}/labels | GET|| returns all labels for a given consignment
/api/consignments/{id}/labels/{label} | GET|| returns a label for a given consignment
/api/consignments/{id}/pending | GET|| returns pending consignments
/api/consignments/quote | POST|| returns quote
/api/consignments | POST|| create new consignments
/api/consignments/deleted-reasons | GET|| gets the deleted reason id's
/api/consignments/{id}/{deleteReasonId} | DELETE|| deletes a consignment with a given reason

## Objects
### New To Contact Request
This request will create a consignment using the Contact information provided. This contact will be saved to your address book if _"Automatically save new contacts to address book"_ has been selected under Options | Consignments (website)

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

### Known To Contact Request
This request will use a previously saved contact using the **ContactId** provided
``` json
{
	"To" : {
		"ContactId" : 0
	},
	"Items" : [
		{
			"Quantity" : 0,
			"Reference" : "",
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

### Known My-Item Request
A previously saved 'My Item' maybe been used by providing a **myItemId**
```json
{
  "To": {
    "ContactId": 0
  },
  "Items": [
    {
      "myItemId": 0,
      "Quantity": 0,
      "Reference": ""
    }
  ],
  "InstructionsPublic": "",
  "InstructionsPrivate": "",
  "ExternalRef1": "",
  "ExternalRef2": ""
}
```
### Get By Id
#### /api/consignments/{id}
#### Response Object
```json
{
  "data": {
    "services": [{
        "conId": 21320,
        "serviceItemId": 0,
        "serviceDescription": "Earthquake surcharge",
        "price": 0.516600,
        "tax": 0.051660,
        "total": 0.568260
      }, {
        "conId": 21320,
        "serviceItemId": 0,
        "serviceDescription": "Fuel surcharge",
        "price": 1.722000,
        "tax": 0.172200,
        "total": 1.894200
      }
    ],
    "conId": 21320,
    "price": 19.458600,
    "tax": 1.945860,
    "total": 21.404460,
    "from": {
      "contactId": 0,
      "code": "9015",
      "businessName": "3MONKEEZ",
      "contactName": "Andrew Sender",
      "phoneNumber": "0400 123 4",
      "email": "mark.a.messner@gmail.com",
      "instructions": "",
      "address": {
        "lat": 0.0,
        "lng": 0.0,
        "addressId": 0,
        "streetAddress": "102 George St",
        "additionalDetails": "",
        "locality": "The Rocks",
        "stateOrProvince": "NSW",
        "postalCode": "2000",
        "country": "AU",
        "userCreated": false,
        "hash": "nhlvcEowP23QUc8q4NVnkQ=="
      }
    },
    "to": {
      "contactId": 0,
      "code": "",
      "businessName": "Tony's Tools",
      "contactName": "Tony Receiver",
      "phoneNumber": "0400 123 456",
      "email": "tony@tonystools.com.au",
      "instructions": "",
      "address": {
        "lat": 0.0,
        "lng": 0.0,
        "addressId": 0,
        "streetAddress": "73 Katoomba St",
        "additionalDetails": "",
        "locality": "Katoomba",
        "stateOrProvince": "NSW",
        "postalCode": "2780",
        "country": "AU",
        "userCreated": false,
        "hash": "YCVgFVu334pTMOdlsvJ7Bw=="
      }
    },
    "items": [{
        "conItemId": 1,
        "label": "XY0000025879",
        "price": 9.770000,
        "tax": 0.977000,
        "total": 10.747000,
        "services": [],
        "quantity": 1,
        "reference": "Parcel",
        "packageTypeId": 0,
        "packageType": "P",
        "myItemId": null,
        "myItemCode": null,
        "satchelSize": "",
        "weightDead": 5.00,
        "weightCubic": 0.0,
        "length": 25.00,
        "width": 10.00,
        "height": 10.00
      }, {
        "conItemId": 2,
        "label": "XZ0000002511",
        "price": 7.450000,
        "tax": 0.745000,
        "total": 8.195000,
        "services": [],
        "quantity": 1,
        "reference": "Satchel",
        "packageTypeId": 0,
        "packageType": "S",
        "myItemId": null,
        "myItemCode": null,
        "satchelSize": "A4",
        "weightDead": 0.00,
        "weightCubic": 0.0,
        "length": 0.00,
        "width": 0.00,
        "height": 0.00
      }
    ],
    "instructionsPublic": "",
    "instructionsPrivate": "",
    "externalRef1": "",
    "externalRef2": ""
  }
}
```
### Get By Date Range
#### /api/consignments?from={from}&to={to}

The format for the from and to query params is YYYYMMDD, e.g. for consignments between the 1st and 3rd of August 2018, the query string would be _/api/consignments?from=20180801&to=20180603_


#### Response Object
```json
{
  "data": [{
      "itemCount": 2,
      "price": 19.458600,
      "tax": 1.945860,
      "externalRef1": "",
      "externalRef2": "",
      "conId": 21326,
      "toBusinessName": "Tony's Tools",
      "toContactName": "Tony Receiver",
      "toStreetAddress": "73 Katoomba St",
      "toAdditionalDetails": "",
      "toLocality": "Katoomba",
      "toStateOrProvince": "NSW",
      "toPostalCode": "2780",
      "total": 21.404460,
      "totalInvoiced": 0.0,
      "createdOn": "2018-08-17T10:12:15.5733"
    }, {
      "itemCount": 2,
      "price": 19.458600,
      "tax": 1.945860,
      "externalRef1": "",
      "externalRef2": "",
      "conId": 21325,
      "toBusinessName": "Tony's Tools",
      "toContactName": "Tony Receiver",
      "toStreetAddress": "73 Katoomba St",
      "toAdditionalDetails": "",
      "toLocality": "Katoomba",
      "toStateOrProvince": "NSW",
      "toPostalCode": "2780",
      "total": 21.404460,
      "totalInvoiced": 0.0,
      "createdOn": "2018-08-17T10:12:15.41"
    }
  ]
}
```
### Labels
#### Request parameters
* pageSize=A4 (default) - page size will be A4 with 4 labels per page
* pageSize=4x6 - page size will be 4x6 inch, with one label per page
#### Response Object
Getting labels returns a byte array of a pdf file containing the labels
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
