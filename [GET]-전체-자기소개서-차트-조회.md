
## Specification

| Method |          URL          |          Description          |
| :----: | :-------------------: | :---------------------------: |
|  GET   | /api/v1/total/resumes | 전체 입사지원현황 데이터 차트 |

- `category`에 따라서, 원하는 유형의 데이터의 갯수만 출력이 된다.

#### Example

```JS
[GET] /api/v1/total/schedules?category=tag
```

- 작성한 자기소개서 데이터에서 유형의 종류별로 가져옵니다.

```js
[GET] /api/v1/total/schedules?category=company
```

- 작성한 자기소개서 데이터에서 회사의 종류별로 가져옵니다.

```js
[GET] /api/v1/total/schedules?category=department
```

- 작성한 자기소개서 데이터에서 부서의 종류별로 가져옵니다.



![](https://user-images.githubusercontent.com/75871005/232425263-7cd86221-0540-410c-a95d-9cab698948e8.png)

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
    "data": {
    "data": {
    "data": [
        {
            "tag": "자기소개",
            "count": 10
        },
        {
            "tag": "지원동기",
            "count": 21
        },
        {
            "tag": "장단점",
            "count": 17
        },
        {
            "tag": "목표달성",
            "count": 6
        },
        {
            "tag": "창의적 문제 해결",
            "count": 3
        },
        {
            "tag": "노력과 경험",
            "count": 1
        },
        {
            "tag": "몰입 경험",
            "count": 1
        },
        {
            "tag": "사업관리",
            "count": 1
        },
        {
            "tag": "성격의 장단점",
            "count": 5
        },
        {
            "tag": "자기소개서",
            "count": 6
        },
        {
            "tag": "직무경험",
            "count": 1
        },
        {
            "tag": "협업경험",
            "count": 1
        },
        {
            "tag": "본인의 역량",
            "count": 1
        },
        {
            "tag": "협업 경험",
            "count": 2
        },
        {
            "tag": "역량 및 경험사항",
            "count": 1
        },
        {
            "tag": "성격의 장단",
            "count": 1
        },
        {
            "tag": "노력과 경",
            "count": 1
        },
        {
            "tag": "공동의 목표 달성",
            "count": 1
        },
        {
            "tag": "활동경험",
            "count": 1
        },
        {
            "tag": "성장과정",
            "count": 1
        },
        {
            "tag": "성공, 실패 사례",
            "count": 1
        },
        {
            "tag": "갈등 경험",
            "count": 2
        },
        {
            "tag": "목표달성경험",
            "count": 1
        },
        {
            "tag": "갈등 해결",
            "count": 1
        },
        {
            "tag": "입사후 포부",
            "count": 1
        }
    ]
}

}
```

| Field   | Description   |
| ------- | ------------- |
| status  | 상태 코드     |
| message | 성공메시지    |
| data    | 조회된 데이터 |


