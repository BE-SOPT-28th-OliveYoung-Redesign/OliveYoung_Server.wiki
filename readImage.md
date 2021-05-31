## [GET] 홈 데이터 전달

| 메소드 | 경로    | 짧은 설명               |
| ------ | ------- | ----------------------- |
| GET    | /images | 해당 랭킹의 이미지 전달 |



## 요청 헤더

``` javascript
Content-Type: application/json
```



## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "ranking image success",
    "data": {
        "ranking" : [
            {
                "rank": 1,
                "brandLabel": "에뛰드",
                "listLabel": "픽싱틴트",
                "mainImageView": "Input_Image_Url",
                "reviewLabel": "~~"
            },
            {
                "rank": 2,
                "brandLabel": "롬앤",
                "listLabel": "배러댄팔레트",
                "mainImageView": "Input_Image_Url",
                "reviewLabel": "~~"
            },
            {
                "rank": 3,
                "brandLabel": "코스노리",
                "listLabel": "롱액티브세럼",
                "mainImageView": "Input_Image_Url",
                "reviewLabel": "~~"
            },            
            {
                "rank": 4,
                "brandLabel": "페리페라",
                "listLabel": "올테이크팔레트",
                "mainImageView": "Input_Image_Url",
                "reviewLabel": "~~"
            },           
            {
                "rank": 5,
                "brandLabel": "니들리",
                "listLabel": "데일리 토너 패드",
                "mainImageView": "Input_Image_Url",
                "reviewLabel": "~~"
            }            
        ]
}
```



### 실패

- 서버 내부 에러

  ``` json
  {
      "status": 500,
      "message": 서버 내부 에러
  }
  ```

  