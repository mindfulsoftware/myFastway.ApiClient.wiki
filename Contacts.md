## Endpoints

Endpoint  | Verb | Paging | Description
--------- |--------|:------:|------------
/api/contacts/ | GET|Y| returns all contacts
/api/contacts/{contactId} | GET|| returns contact for a given Id
/api/contacts/serach/{term} | GET|Y| searches contacts for a given term
/api/contacts/ | POST|| create new Contact
/api/contacts/ | PUT|| updates existing Contact
/api/contacts/{contactId} | DELETE|| deletes a contact for a given Id


## Response Object

```json
{
	"contactId": 0,
	"addressId": 0,
	"code": "",
	"businessName": "",
	"displayName": "",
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
		"placeId": "",
		"lat": 0,
		"lng": 0,
		"userCreated": false,
		"hash": "",
		"updatedOn": "",
		"updatedBy": ""
	},
	"hash": "",
	"version": "",
	"updatedOn": "",
	"updatedBy": ""
}
```