## Specification

| Method |           URL           |          Description          |
| :----: | :---------------------: | :---------------------------: |
|  GET   | /api/v1/total/schedules | 전체 입사지원현황 데이터 차트 |

- `category`에 따라서, 원하는 유형의 데이터의 갯수만 출력이 된다.

#### Example

```js
[GET] /api/v1/total/schedules?category=company
```

- 지원한 회사의 데이터만 가져옵니다.

```js
[GET] /api/v1/total/schedules?category=department
```

- 지원한 부서의 데이터만 가져옵니다.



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
    "data": [
        {
            "company": "농협은행",
            "count": 1
        },
        {
            "company": "GS칼텍스",
            "count": 1
        },
        {
            "company": "버킷플레이스",
            "count": 1
        },
        {
            "company": "회사3",
            "count": 1
        },
        {
            "company": "현대 자동차",
            "count": 2
        },
        {
            "company": "삼성",
            "count": 8
        },
        {
            "company": "롯데정보통신",
            "count": 1
        },
        {
            "company": "NICE 디엔비",
            "count": 1
        },
        {
            "company": "페이스북",
            "count": 2
        },
        {
            "company": "유튜브",
            "count": 1
        },
        {
            "company": "마이다스 아이티",
            "count": 2
        },
        {
            "company": "빙그레",
            "count": 1
        },
        {
            "company": "삼성 바이오",
            "count": 1
        },
        {
            "company": "데이터산업진흥원",
            "count": 1
        },
        {
            "company": "sk",
            "count": 1
        },
        {
            "company": "당근마켓",
            "count": 3
        },
        {
            "company": "하나은행",
            "count": 2
        },
        {
            "company": "원티드",
            "count": 1
        },
        {
            "company": "cu",
            "count": 1
        },
        {
            "company": "CJ 대한 통운",
            "count": 1
        },
        {
            "company": "회사2",
            "count": 1
        },
        {
            "company": "위메프",
            "count": 1
        },
        {
            "company": "국민은행",
            "count": 1
        },
        {
            "company": "라인",
            "count": 1
        },
        {
            "company": "기아 자동차",
            "count": 1
        },
        {
            "company": "회사5",
            "count": 1
        },
        {
            "company": "LG CNS",
            "count": 2
        },
        {
            "company": "네이버",
            "count": 2
        },
        {
            "company": "점핏",
            "count": 1
        },
        {
            "company": "현대",
            "count": 2
        },
        {
            "company": "오뚜기",
            "count": 1
        },
        {
            "company": "다우기술",
            "count": 1
        },
        {
            "company": "세븐일레븐",
            "count": 1
        },
        {
            "company": "카카오",
            "count": 1
        },
        {
            "company": "회사1",
            "count": 1
        },
        {
            "company": "현대자동차",
            "count": 1
        },
        {
            "company": "우리은행",
            "count": 2
        },
        {
            "company": "KT",
            "count": 1
        },
        {
            "company": "쿠팡",
            "count": 1
        },
        {
            "company": "진학사",
            "count": 1
        },
        {
            "company": "SSG",
            "count": 1
        },
        {
            "company": "KT DS",
            "count": 1
        },
        {
            "company": "현대카드",
            "count": 1
        },
        {
            "company": "농심",
            "count": 1
        },
        {
            "company": "우아한형제제",
            "count": 1
        },
        {
            "company": "한국무역정보통신",
            "count": 1
        },
        {
            "company": "회사4",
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

