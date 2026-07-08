## Contents

1. [Quick Start](#quick-start)
2. [Request Objects](#request-objects)
3. [Response Object](#response-object)



## Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|------------
/api/consignments | GET|Y| returns all consignments
/api/consignments/\{id\} | GET|| returns consignment for a given Id
[/api/consignments?from=\{from\}&to=\{to\}](#get-by-date-range) | GET|Y| returns consignments for a given date range
[/api/consignments/\{id\}/labels](#labels) | GET|| returns all labels for a given consignment
[/api/consignments/\{id\}/labels/\{label\}](#labels) | GET|| returns a label for a given consignment
[/api/consignments/pending](#pending) | GET|| returns pending consignments
[/api/consignments/quote](#quote) | POST|| returns quote
[/api/consignments](#consign) | POST|| create new consignments
/api/consignments/deleted-reasons | GET|| gets the deleted reason id's
[/api/consignments/\{id\}/files/document-types](#file-upload) | POST || uploads a document of a given type to a consignment
[/api/consignments/\{id\}/pickup-details](#pickup-details) | POST || updates the collection details for a given id
[/api/consignments/\{id}/reason/\{deleteReasonId}](#delete) | DELETE|| deletes a consignment with a given reason
[/api/consignments/\{id\}/undelete](#undelete) | PUT|| restores a deleted consignment


## [Quick Start](#quick-start)
### Minimum Information Required to Consign
The following is the minimum amount of information required to create a consignment. All fields below are mandatory.  The supplied address must conform to the [Address Validation](/mindfulsoftware/myFastway.ApiClient/wiki/Endpoints%EA%9E%89-Addresses) process

#### Consigning a parcel


```json
{
  "To": {
    "ContactName": "",
    "PhoneNumber": "",
    "Email": "",
    "Address": {
      "StreetAddress": "",
      "Locality": "",
      "StateOrProvince": "",
      "PostalCode": "",
      "Country": ""
    }
  },
  "Items": [
    {
      "Quantity": 0,
      "PackageType": "P",
      "WeightDead": 0,
      "WeightCubic": 0,
      "Length": 0,
      "Width": 0,
      "Height": 0
    }
  ]
}
```


#### Consigning a satchel


```json
{
  "To": {
    "ContactName": "",
    "PhoneNumber": "",
    "Email": "",
    "Address": {
      "StreetAddress": "",
      "Locality": "",
      "StateOrProvince": "",
      "PostalCode": "",
      "Country": ""
    }
  },
  "Items": [
    {
      "Quantity": 0,
      "PackageType": "S",
      "SatchelSize": "A4"
    }
  ]
}
```

#### Consigning both a parcel and satchel


```json
{
  "To": {
    "ContactName": "",
    "PhoneNumber": "",
    "Email": "",
    "Address": {
      "StreetAddress": "",
      "Locality": "",
      "StateOrProvince": "",
      "PostalCode": "",
      "Country": ""
    }
  },
  "Items": [
    {
      "Quantity": 0,
      "Reference": "",
      "PackageType": "P",
      "WeightDead": 0,
      "WeightCubic": 0,
      "Length": 0,
      "Width": 0,
      "Height": 0
    },
    {
      "Quantity": 0,
      "PackageType": "S",
      "SatchelSize": "A4"
    }
  ]
}
```


## [Request Objects](#request-objects)
### Create Consignment with New Contact (receiver) Request
This request will create a consignment using the Contact information provided. This contact will be saved to your address book if _"Automatically save new contacts to address book"_ has been selected under Options | Consignments (website)

```json
{
  "To": {
    "ContactCode": "",
    "BusinessName": "",
    "ContactName": "",
    "PhoneNumber": "",
    "Email": "",
    "Address": {
      "StreetAddress": "",
      "AdditionalDetails": "",
      "Locality": "",
      "StateOrProvince": "",
      "PostalCode": "",
      "Country": ""
    }
  },
  "Items": [
    {
      "Quantity": 0,
      "Reference": "",
      "PackageType": "P",
      "WeightDead": 0,
      "WeightCubic": 0,
      "Length": 0,
      "Width": 0,
      "Height": 0
    },
    {
      "Quantity": 0,
      "PackageType": "S",
      "SatchelSize": "A4"
    }
  ],
  "Services": [
    {
      "ServiceCode": "",
      "ServiceItemCode": ""
    }
  ],       
  "InstructionsPublic": "",
  "InstructionsPrivate": "",
  "ExternalRef1": "",
  "ExternalRef2": ""
}
```

### Create Consignment with known Contact (receiver) Request
This request will use a previously saved contact using the **ContactId** provided
``` json
{
  "To": {
    "ContactId": 0
  },
  "Items": [
    {
      "Quantity": 0,
      "Reference": "",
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
  "Services": [
    {
      "ServiceCode": "",
      "ServiceItemCode": ""
    }
  ],
  "InstructionsPublic": "",
  "InstructionsPrivate": "",
  "ExternalRef1": "",
  "ExternalRef2": ""
}
```

### Create Consignment with known My-Item Request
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
  "Services": [
    {
      "ServiceCode": "",
      "ServiceItemCode": ""
    }
  ],
  "InstructionsPublic": "",
  "InstructionsPrivate": "",
  "ExternalRef1": "",
  "ExternalRef2": ""
}
```
### [Create Consignment with Optional Services](#optional-services)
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


Please see [Services](/mindfulsoftware/myFastway.ApiClient/wiki/Codes%EA%9E%89-Services) to see the available options (note: these may have to be set up by your Regional Franchise in advance)


## [Response Object](#response-object)

The following is the repsonse object returned from **/api/consignments/\{id}**


```json
{
  "data": {
    "conId": 0,
    "from": {
      "contactId": 0,
      "code": "",
      "businessName": "",
      "contactName": "",
      "phoneNumber": "",
      "email": "",
      "instructions": "",
      "address": {
        "addressId": 0,
        "streetAddress": "",
        "additionalDetails": "",
        "locality": "",
        "stateOrProvince": "",
        "postalCode": "",
        "country": "",
        "lat": 0.0,
        "lng": 0.0,
        "userCreated": false,
        "hash": ""
      }
    },
    "to": {
      "contactId": 0,
      "code": "",
      "businessName": "",
      "contactName": "",
      "phoneNumber": "",
      "email": "",
      "instructions": "",
      "address": {
        "addressId": 0,
        "streetAddress": "",
        "additionalDetails": "",
        "locality": "",
        "stateOrProvince": "",
        "postalCode": "",
        "country": "",
        "lat": 0.0,
        "lng": 0.0,
        "userCreated": false,
        "hash": ""
      }
    },
    "items": [{
        "conItemId": 0,
        "reference": "Parcel",
        "packageType": "P",
        "myItemId": null,
        "satchelSize": "",
        "weightDead": 0.00,
        "length": 0.00,
        "width": 0.00,
        "height": 0.00,
        "weightCubic": 0.0,
        "label": "",
        "labelExternal": "",
        "price": 0.000000,
        "tax": 0.000000,
        "total": 0.000000,
        "services": [],
      }
    ],
    "price": 0.000000,
    "tax": 0.000000,
    "total": 0.000000,
    "itemCount": 1,
    "instructionsPublic": "",
    "instructionsPrivate": "",
    "externalRef1": "",
    "externalRef2": "",
    "services": [{
        "serviceItemId": 0,
        "serviceDescription": "",
        "price": 0.000000,
        "tax": 0.000000,
        "total": 0.000000
      }
    ],
  }
}
```

**items.packageType** (length: 1) These [Package Types](/mindfulsoftware/myFastway.ApiClient/wiki/Codes%EA%9E%89-Package-Types) are available

**items.satchelSize** (length: 2) These [Satchel Sizes](/mindfulsoftware/myFastway.ApiClient/wiki/Codes%EA%9E%89-Satchel-Sizes) are available

**items.weightCubic** - (read only) The calculated cubic weight of the package from the length, width and height dimensions

**items.length** - The length of the parcel (cm)

**items.width** - The width of the parcel (cm)

**items.height** - The height of the parcel (cm)

**items.labelExternal** - customer provided alias label (requires approval from commercial and integrations)

**instructionsPublic** (length: 500) Special Instructions, which a printed on the label. Note: Only the first 150 characters will be printed on the label

**instructionsPrivate** (length: 500) Private (internal) instructions, not visible to the receiver

**externalRef1** (length: 100) reference field which can be used to link consignments to external systems

**externalRef2** (length: 100) reference field which can be used to link consignments to external systems

### [Get By Date Range](#get-by-date-range)
#### /api/consignments?from=\{from\}&to=\{to\}

The format for the from and to query params is YYYYMMDD, e.g. for consignments between the 1st and 3rd of August 2018, the query string would be _/api/consignments?from=20180801&to=20180603_


#### Response Object
```json
{
  "data": [{
      "conId": 0,
      "toBusinessName": "",
      "toContactName": "",
      "toStreetAddress": "",
      "toAdditionalDetails": "",
      "toLocality": "",
      "toStateOrProvince": "",
      "toPostalCode": "",
      "price": 0.000000,
      "tax": 0.000000,
      "total": 0.000000,
      "totalInvoiced": 0.0,
      "itemCount": 0,
      "externalRef1": "",
      "externalRef2": "",
      "createdOn": "2018-08-17T10:12:15.5733"
    }
  ]
}
```
### [Labels](#labels)
#### /api/consignments/\{id\}/labels?pageSize=\{pageSize\}
#### /api/consignments/\{id\}/labels/\{label\}?pageSize=\{pageSize\}

#### Request parameters
* pageSize=A4  - page size will be A4 with 4 labels per page
* pageSize=4x6 (default) - page size will be 4x6 inch, with one label per page
#### Response Object
Getting labels returns a byte array of a pdf file containing the labels

_Note:  By default, only labels without scanning events will be available for download i.e. once a courier has interacted with a parcel, the label is no longer available for download._

### [Pending](#pending)
#### /api/consignments/pending 
Returns newly created consignments that are yet to have any scanning events (courier interaction) associated with them
#### Response Object
```json
{
  "data": [{
      "conTotal": 0.00,
      "conTotalInvoiced": 0.00,
      "conTotalPending": 0.00,
      "toAddress": "",
      "conId": 0,
      "toBusinessName": "",
      "toContactName": "",
      "createdOn": "2018-08-23T14:17:55.0867"
    }, {
      "conTotal": 0.00,
      "conTotalInvoiced": 0.00,
      "conTotalPending": 0.00,
      "toAddress": "",
      "conId": 0,
      "toBusinessName": "",
      "toContactName": "",
      "createdOn": "2018-08-23T14:16:05.5367"
    }
  ]
}
```
### [Quote](#quote)
#### /api/consignments/quote

#### Request Object
The quote end point accepts a consignment object in one of the shapes provided above.
#### Response Object
```json
{
  "data": {
    "price": 0.000000,
    "tax": 0.000000,
    "total": 0.000000,
    "items": [{
        "productType": "Labels",
        "description": "A4 satchel",
        "quantity": 1,
        "price": 0.000000,
        "tax": 0.000000,
        "total": 0.000000
      }, {
        "productType": "Labels",
        "description": "Parcel of 5.00kg dead, 0.63kg cubic (25cm x 10cm x 10cm)",
        "quantity": 1,
        "price": 0.000000,
        "tax": 0.000000,
        "total": 0.000000
      }
    ]
  }
}
```

**items.productType** The type of product being quoted on.  This is either **labels** (which includes labels and satchels) or **service** which is a mandatory service associated with item e.g. an on-forward / rural service


### [Quote (Version 2)](#quote)
#### /api/consignments/quote?api-version=2
**locationDetailsKey**  The cache key returned from the [Location](/mindfulsoftware/myFastway.ApiClient/wiki/Endpoints%EA%9E%89-Location) endpoint

#### Request Object
```json
{
    "LocationDetailsKey": "{{locationDetailsKey}}",
	"Items": [
		{
			"Quantity": 1,
			"Reference": "",
			"PackageType": "P",
			"WeightDead": 1,
			"Length": 1,
			"Width": 1,
			"Height": 1
		},
		{
			"Quantity": 1,
			"Reference": "",
			"PackageType": "",
			"SatchelSize": "A4"
		}
	],
	"Services": []
}
```
#### Response Object
An array of quote objects are returned, 1 for each SLA Service available, e.g. if both Economy and Priority services are available, 2 quotes will be returned in the array
```json
{
    "data": [
        {
            "sla": {
                "sLACode": "",
                "sLAName": "",
                "sLADays": 0,
                "sLADescription": "",
            },
            "price": 0.0,
            "tax": 0.0,
            "total": 0.0,
            "items": [
                {
                    "productType": "Labels",
                    "description": "Parcel of 1kg dead, 0.10kg cubic (1cm x 1cm x 1cm)",
                    "quantity": 1,
                    "itemPrice": 0.0,
                    "price": 0.0,
                    "tax": 0.0,
                    "total": 0.0
                },
                {
                    "productType": "Labels",
                    "description": "A4 satchel",
                    "quantity": 1,
                    "itemPrice": 0.0,
                    "price": 0.0,
                    "tax": 0.0,
                    "total": 0.0
                }
            ]
        }
    ]
 }
```

**sla** (Nullable) The service (Economy, Priority) available 

### [Consign](#consign)
#### Request Object
The consign end point accepts a [Request Object](#request-objects)
#### Response Object
```json
{
  "data": {
    "consignmentId": 0
  }
}
```
### [Delete](#delete)
#### /api/consignments/\{id\}/reason/\{deleteReasonId\}

Deletes a consignment for the given reason (see below)





### [Deleted Reasons](#deleted-reasons)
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

### [Undelete](#undelete)
#### /api/consignments/\{id\}/undelete
Restores a deleted consignment


### [File Upload](#file-upload)
#### /api/consignments/\{id\}/files/document-types/\{documentTypeId\}
Uploads a document of a given [Document Type](/mindfulsoftware/myFastway.ApiClient/wiki/Codes%EA%9E%89-Document-Types) to an exsting consigment.  The post should be of a *multipart/form-data* type, adding to the files collection (see below)

![postman file upload](https://identity.fastway.org/images/wiki/consignment-file-upload.png)



### [Pickup Details](#pickup-details)
#### /api/consignments/\{id\}/pickup-details

#### Request Object
```json
{
  "preferredPickupDate": "yyyy-MM-ddTHH:mm:ss",
  "preferredPickupCycleId": 1,
  "fromInstructionsPublic" : "pickup instructions"
}
```

#### Reponse
Returns Status Code 200 (OK)

Please see [Collections](/mindfulsoftware/myFastway.ApiClient/wiki/Principles%EA%9E%89-Collections) for further information

