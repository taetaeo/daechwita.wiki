
## Specification

| Method |       URL       |   Description   |
| :----: | :-------------: | :-------------: |
|  POST  | /api/v1/resumes | 자기소개서 등록 |



![포스트 이미지](https://user-images.githubusercontent.com/75871005/232398443-40ce558d-9819-452d-a1ba-d8ff891ce9c7.png)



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
    "imgUrl": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEASABIAAD/2wBDAAYEBQYFBAY",
    "apply": {
        "company": "네이버",
        "department": "프론트엔드드"
    },
    "documents": [
        {
            "id": "2f350d77-d378-4455-86f9-5bba39c7506a",
            "text": "내용은 없습니다.",
            "title": "제목은 없습니다.",
            "tag": "자기소개"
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
    "message": `임시 자기소개서 ${data?.id!}가 반환되었습니다!`,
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





