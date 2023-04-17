## Specification

| Method |          URL          |      Description       |
| :----: | :-------------------: | :--------------------: |
|  GET   | /api/v1/schedules/:id | 입사지원현황 상세 조회 |

#### Example

```json
[GET] /api/v1/schedules/p727fE1a1K5daTJvF3b
```



## Request Header

```json
{
    "Content-Type": "application/json",
    "Authorization": "Barser [토큰]"
}
```

### Response

#### Success

```js
[
  {
    "id": "p727fE1a1K5daTJvF3bF",
    "uid": "---생략---",
    "application": {
      "company": "삼성 바이오",
      "department": "제약연구"
    },
    "updatedAt": {
      "seconds": 1681101299,
      "nanoseconds": 99000000
    },
    "createdAt": {
      "nanoseconds": 725000000,
      "seconds": 1681096753
    },
    "index": 1681101297409.7607,
    "column": "final"
  },
]
```
