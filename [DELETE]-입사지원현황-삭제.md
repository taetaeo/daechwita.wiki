
## Specification

| Method |          URL          |    Description    |
| :----: | :-------------------: | :---------------: |
| DELET  | /api/v1/schedules/:id | 입사지원현황 삭제 |

### Query Params

| Param |       Description        | Required |
| :---: | :----------------------: | :------: |
|  id   | 입사지원현황 데이터의 ID |    O     |



![](https://user-images.githubusercontent.com/75871005/232422700-f7b65baf-4a9e-4b6e-8b73-80a8d3431159.png)

## Request Header

```json
{
    "Content-Type": "application/json",
    "Authorization": "Barser [토큰]"
}
```

### Response

#### Success

```
{
    "status": 200,
    "message": `임시 자기소개서 ${data?.id!}가 반환되었습니다!`,
    "data": "N0upwVJwwDPnO86agcnJ"

}
```

| Field   | Description                             |
| ------- | --------------------------------------- |
| status  | 상태 코드                               |
| message | 성공메시지                              |
| data    | 삭제된 데이터 Schedules컬렉션의 컬럼 id |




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

