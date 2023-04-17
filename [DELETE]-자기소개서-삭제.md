## Specification

| Method |         URL         |   Description   |
| :----: | :-----------------: | :-------------: |
| DELETE | /api/v1/resumes/:id | 자기소개서 삭제 |



![포스트 이미지](https://user-images.githubusercontent.com/75871005/232405047-8c7a5976-8165-4caa-b940-b73983b1ee72.png)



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
{
    "status": 200,
    "message": `자기소개서 삭제 되었습니다.`,
    "data" : id
}
```



| Field   |      Description       |
| ------- | :--------------------: |
| status  |       상태 코드        |
| message |      성공 메시지       |
| data    | 삭제된 자기소개서의 Id |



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



