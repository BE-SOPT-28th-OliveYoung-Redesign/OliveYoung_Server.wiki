## [GET] 이미지 전달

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
                "brand": "에뛰드",
                "item_name": "픽싱틴트",
                "profile_img": "Input_Image_Url",
                "review": "~~"
            },
            {
                "rank": 2,
                "brand": "롬앤",
                "item_name": "배러댄팔레트",
                "profile_img": "Input_Image_Url",
                "review": "~~"
            },
            {
                "rank": 3,
                "brand": "코스노리",
                "item_name": "롱액티브세럼",
                "profile_img": "Input_Image_Url",
                "review": "~~"
            },            
            {
                "rank": 4,
                "brand": "페리페라",
                "item_name": "올테이크팔레트",
                "profile_img": "Input_Image_Url",
                "review": "~~"
            },           
            {
                "rank": 5,
                "brand": "니들리",
                "item_name": "데일리 토너 패드",
                "profile_img": "Input_Image_Url",
                "review": "~~"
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

  