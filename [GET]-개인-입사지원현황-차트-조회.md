## Specification

| Method |          URL           |          Description          |
| :----: | :--------------------: | :---------------------------: |
|  GET   | /api/v1/user/schedules | 개인의 입사지원현황 데이터 차트 |

- `category`에 따라서, 원하는 유형의 데이터의 갯수만 출력이 된다.

#### Example

```JS
[GET] /api/v1/user/schedules?category=column
```

- 작성한 입사지원현황 데이터에서 유형의 종류별로 가져옵니다.

```js
[GET] /api/v1/user/schedules?category=company
```

- 작성한 입사지원현황 데이터에서 회사의 종류별로 가져옵니다.

```js
[GET] /api/v1/user/schedules?category=department
```

- 작성한 입사지원현황 데이터에서 부서의 종류별로 가져옵니다.



![](https://user-images.githubusercontent.com/75871005/232429239-d72eb11e-c40e-4402-8531-095507199a25.png)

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
        "data": [
        {
            "column": "final",
            "count": 7
        },
        {
            "column": "first",
            "count": 5
        },
        {
            "column": "second",
            "count": 6
        },
        {
            "column": "third",
            "count": 5
        }
    ]
}
```

| Field   | Description   |
| ------- | ------------- |
| status  | 상태 코드     |
| message | 성공메시지    |
| data    | 조회된 데이터 |
