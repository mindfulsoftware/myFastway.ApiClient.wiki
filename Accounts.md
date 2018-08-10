## Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|------------
/api/accounts/available | GET|Y| returns all available transactions
/api/accounts/available/balance | GET|| returns the available balance
/api/accounts/pending| GET|Y| returns all pending transactions
/api/accounts/pending/balance | GET|| returns the pending balance


## Account Object
```json
{
  "data": [
    {
      "accountId": 0,
      "conId": 0,
      "label": "",
      "transDate": "2018-01-01T07:00:00.0000",
      "debit": 0.0000,
      "credit": null,
      "tax": 0,
      "balance": 0.0000,
      "description": "",
      "reference": ""
    }]
}
```
