### API 구현 리스트 

- [x] 인증 API (세션방식)
- [x] 자동로그인 (90일의 maxAge 부여)
- [x] 퀴즈 Operation 및 Interaction API
- [x] 퀴즈검색 API (`SQL LIKE 연산자`)
- [x] 리더보드 Operation API (페이징)
- [x] 퀴즈기록 Operation API (페이징) 및 Interaction API
- [ ] 인증회복수단 (`sendgrid/mail`)
- [ ] 퀴즈집계 Operation API

### 보안 적용 리스트

- [x] 인증정보 암호화 (`Basic 토큰`)
- [x] 비밀번호 해쉬 (`bcrypt`)
- [ ] SSL 통신

### `express` 프레임워크 활용 리스트

- [x] 세션저장 (세션당 json파일 저장)
- [x] 만료된 세션소거 (워커 프로세스가 1시간단위로 소거)
- [x] 로깅 (HTTP통신: `morgan`, 앱내부: `winston`)
- [x] cors 허용범위 대상 선정

### `RESTful` API 디자인

- [x] 불필요한 isSuccess 필드 제거 (상태코드로 유추가능)
- [x] 리소스를 제공하는가?
- [ ] 링크를 제공하는가?

### 서버 관리 적용 리스트

- [ ] 모니터링
- [ ] 부하테스트

### `MariaDB` 데이터베이스 활용 리스트

- [x] 테이블 간 행트리거 활용 ([자세한 설명 확인하기](https://www.erdcloud.com/p/vzY38iExRFRMcLYNv))
- [x] 챕터일련번호채번-퀴즈등록-선택지등록의 일련과정 트랜잭션 활용 ([관련 코드 확인하기](https://github.com/WithBible/withbible-server/blob/main/src/Quiz/service.js#L19-L45))