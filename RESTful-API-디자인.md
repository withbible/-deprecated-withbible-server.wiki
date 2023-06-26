### URL 규칙

- [x] path에 사용되는 단어의 결합이 -(dash)로 구분하는가
- [x] 소문자를 사용하는가
- [x] 행위를 URL에 포함하지 않는가

### HTTP 헤더 규칙

- [x] Content-Type을 제공하는가
- [x] 리소스의 상태전이 가능성 있는 API에 링크필드(HATEOAS)를 제공하는가
    - 동일한 path에 Interaction이 있는가
    - 페이징 처리중인가
- [x] 비정상적인 요청시, 429 응답과 Retry-After 응답헤더를 제공하는가

### HTTP status 규칙

- [x] HTTP status만으로 상태에러를 나타내는가
- [x] 리소스 수정 요청시, 기존의 리소스와 동일하다면 204, 동일하지 않다면 201로 응답하는가
- [x] 204 응답에 응답바디를 제공하지 않는가


***
[_RESTful API 설계 가이드_](https://sanghaklee.tistory.com/57)

[_RESTful API 관점에서 바라보는 HTTP 상태코드_](https://sanghaklee.tistory.com/61)