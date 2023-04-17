
## Specification

| Method |        URL        |    Description    |
| :----: | :---------------: | :---------------: |
|  GET   | /api/v1/schedules | 입사지원현황 조회 |


![조회 이미지](https://user-images.githubusercontent.com/75871005/232407236-f3c22b02-3839-4748-8c8b-2f0d90140572.png)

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
  {
    "id": "VbFnd54BvJ3WseZGx36e",
    "uid": "LQw5r6jv4OTHpbT4RjRbGuSRB5C3",
    "createdAt": {
      "nanoseconds": 435000000,
      "seconds": 1681098741
    },
    "updatedAt": {
      "seconds": 1681101182,
      "nanoseconds": 44000000
    },
    "index": 1681101180345.1494,
    "column": "second",
    "application": {
      "company": "네이버",
      "department": "프론트엔드"
    }
  },
  {
    "id": "sI9MU1b7RZ5hxBRgTJBw",
    "column": "first",
    "index": 1681101201986.643,
    "uid": "LQw5r6jv4OTHpbT4RjRbGuSRB5C3",
    "updatedAt": {
      "seconds": 1681101203,
      "nanoseconds": 904000000
    },
    "application": {
      "department": "경영지원",
      "company": "현대"
    },
    "createdAt": {
      "nanoseconds": 400000000,
      "seconds": 1681096929
    }
  },
  {
    "id": "GHnd3h8rRkXbtTVOEOEi",
    "application": {
      "department": "SCSA",
      "company": "삼성"
    },
    "column": "final",
    "index": 1681101300601.0354,
    "updatedAt": {
      "seconds": 1681101302,
      "nanoseconds": 315000000
    },
    "uid": "LQw5r6jv4OTHpbT4RjRbGuSRB5C3",
    "createdAt": {
      "seconds": 1680249725,
      "nanoseconds": 356000000
    }
  }
]
```



