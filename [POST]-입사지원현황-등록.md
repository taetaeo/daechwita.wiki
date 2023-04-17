## Specification

| Method |        URL        |    Description    |
| :----: | :---------------: | :---------------: |
|  POST  | /api/v1/schedules | 입사지원현황 등록 |

![](https://user-images.githubusercontent.com/75871005/232408867-07f262bf-e181-4e9d-af02-7a6cdabda1bf.png)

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
        "company": "",
        "department": ""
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
    "data": {
    "id": "AoHxBsEWaq7ykvzay1Ni",
    "uid": "---생략---",
    "index": 1681714917272.8699,
    "column": "first",
    "application": {
        "company": "",
        "department": ""
    },
    "createdAt": {
        "seconds": 1681714916,
        "nanoseconds": 903000000
    }
}
}
```

| Field   | Description   |
| ------- | ------------- |
| status  | 상태 코드     |
| message | 성공메시지    |
| data    | 등록된 데이타 |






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


