## Endpoints

Endpoint  | Verb | Paging | Description
:-------- |--------|:------:|:-----------
/api/utils/calc-cubic | POST|| returns cubic weight for given dimensions


### Calc-cubic
#### Request Object
```json
{
  "length": 0,
  "width": 0,
  "height": 0
}
```

#### Response Object
```json
{
  "data": {
    "cubicWeight": 0.00
  }
}
```