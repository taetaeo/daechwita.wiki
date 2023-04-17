## Specification

| Method |         URL         |   Description   |
| :----: | :-----------------: | :-------------: |
|  PUT   | /api/v1/resumes/:id | 자기소개서 수정 |



![포스트 이미지](https://user-images.githubusercontent.com/75871005/232403678-6dff845d-507c-4224-a0d6-2218488e899e.png)



## Request Header

```json
{
    "Content-Type": "application/json",
    "Authorization": "Barser [토큰]"
}
```



### Request Body

```json
{
    "id": "14werVMHTTPvZA1coYFq",
    "uid": "-- 생략 --",
    "imgUrl": "--생략--",
    "publishing": true,
    "apply": {
        "company": "당근마켓켓",
        "department": "백엔드"
    },
    "createdAt": {
        "seconds": 1681470856,
        "nanoseconds": 786000000
    },
    "updatedAt": {
        "seconds": 1681713218,
        "nanoseconds": 527000000
    },
    "documents": [
        {
            "id": "",
            "title": "제목없습니다.",
            "tag": "장단점",
            "text": "내용없습니다"
        },
        {
            "id": "da76b913-c81c-4a3b-938f-784c9d495f1c",
            "title": "제목은 없습니다.1",
            "text": "내용은 없습니다.2",
            "tag": "지원동기"
        }
    ]
}
```



| Field     |                    Description                    | Required |
| --------- | :-----------------------------------------------: | :------: |
| imgUrl    |                    이미지 URL                     |    X     |
| apply     |       회사명(company)과 부서명(department)        |    O     |
| documents | Id(formI) /  tag(유형) / title(제목) / text(내용) |    X     |



### Response

#### Success

```js
{
    "status": 200,
    "message": `임시 자기소개서 ${data?.id!}가 수정되었습니다`,
}
```



| Field   | Description |
| ------- | :---------: |
| status  |  상태 코드  |
| message | 성공 메시지 |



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



