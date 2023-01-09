### URL 규칙

- [x] path에 사용되는 단어의 결합이 -(dash)로 구분하는가
- [x] 소문자를 사용하는가
- [x] 행위를 URL에 포함하지 않는가

### HTTP 헤더 규칙

- [x] Content-Type을 제공하는가
- [ ] Idempotent한 Post 요청에 Content-Location 응답헤더 혹은 링크필드(HATEOAS)를 제공하는가 
- [ ] 페이징 처리시, Link 응답헤더 혹은 링크필드(HATEOAS)를 제공하는가
- [ ] 비정상적인 요청시, 429 응답과 Retry-After 응답헤더를 제공하는가

### HTTP status 규칙

- [x] HTTP status만으로 상태에러를 나타내는가


***
[RESTful API 설계 가이드](https://sanghaklee.tistory.com/57)