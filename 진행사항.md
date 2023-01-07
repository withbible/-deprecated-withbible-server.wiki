### API 구현 리스트 

- [x] 인증 API (세션방식)
- [x] 자동로그인 (90일의 maxAge 부여)
- [x] 퀴즈 Operation 및 Interaction API
- [x] 퀴즈검색 API (`SQL LIKE 연산자`)
- [x] 리더보드 Operation API (페이징)
- [x] 퀴즈기록 Operation API (페이징) 및 Interaction
- [ ] 인증회복수단 (`sendgrid/mail`)
- [ ] 퀴즈집계 Operation API

### 보안 적용 리스트

- [x] 인증정보 암호화 (`Basic 토큰`)
- [x] 비밀번호 해쉬 (`bcrypt`)
- [ ] SSL 통신

### 서버관리 적용 리스트

- [x] 세션저장 (세션당 json파일 저장)
- [x] 만료된 세션소거 (워커 프로세스가 1시간단위로 소거)
- [x] 로깅 (HTTP통신: `morgan`, 앱내부: `winston`)
- [x] cors 허용범위 대상 선정