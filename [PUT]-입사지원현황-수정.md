## Specification

| Method |          URL          |    Description    |
| :----: | :-------------------: | :---------------: |
|  PUT   | /api/v1/schedules/:id | 입사지원현황 수정 |

### Query Params

| Param |       Description        | Required |
| :---: | :----------------------: | :------: |
|  id   | 입사지원현황 데이터의 ID |    O     |



![](https://user-images.githubusercontent.com/75871005/232421158-33926e54-3558-4333-93b4-167bb7472eb0.png)

## Request Header

```json
{
    "Content-Type": "application/json",
    "Authorization": "Barser [토큰]"
}
```

### Request Body

```js
{
    "column": "first",
    "index": 1681714917272.8699,
    "application": {
        "company": "회사1",
        "department": "부서1"
    },
    "createdAt": {
        "seconds": 1681714916,
        "nanoseconds": 903000000
    }
}
```



| Field       | Descroption                                              | Required |
| ----------- | -------------------------------------------------------- | -------- |
| index       | 해당 작성 카드의 index                                   | O        |
| column      | 해당 카드의 입사지원 상태 first / second / third / final | O        |
| application | 회사명(company) / 부서명(department)                     | X        |



### Response

#### Success

```
{
    "status": 200,
    "message": `임시 자기소개서 ${data?.id!}가 반환되었습니다!`,
    "data":{
    "id": "AoHxBsEWaq7ykvzay1Ni",
    "uid": "LQw5r6jv4OTHpbT4RjRbGuSRB5C3",
    "createdAt": {
        "seconds": 1681714916,
        "nanoseconds": 903000000
    },
    "index": 1681714917272.8699,
    "updatedAt": {
        "seconds": 1681718163,
        "nanoseconds": 454000000
    },
    "column": "first",
    "application": {
        "company": "회사1",
        "department": "부서1"
    }
}
}
```

| Field   | Description   |
| ------- | ------------- |
| status  | 상태 코드     |
| message | 성공메시지    |
| data    | 수정된 데이터 |






#### Fail

- 입력이 제대로 되지 않은 경우

```json
{
    "status": 400,
    "message": "Invalid Value",
    "data": null
}
```



- 서버에러

```
{
    "status": 500,
     "message": "Internal Server Error",
    "data": null
}
```
