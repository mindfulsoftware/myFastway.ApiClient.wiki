## Summary
Returns consignments are used to return an existing package or satchel back to originating address

## Consigning - Additional Properties 
In addition to the standard requirements when creating a [Consignment](/mindfulsoftware/myFastway.ApiClient/wiki/Endpoints%EA%9E%89-Consignments), the following Returns options must be included:

1. A **[ConTypeId](/mindfulsoftware/myFastway.ApiClient/wiki/Codes%EA%9E%89-Consignment-Types)** property is required to be set to **4**
2. A **returningLabel** property, containing the label number of the original consignment

Fields not required:

1. No address information is required, as the sender and receiver can be derived from the original consignment.  Any **from** and **to** address blocks passed up will be ignored.

```json
{
  "conTypeId": 4,    
  "returningLabel": "AA0000000001"
  ... 
}
```


