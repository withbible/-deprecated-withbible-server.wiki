### API

- [x] 인증 API (세션방식)
- [ ] 인증회복수단 (`sendgrid/mail`)
- [x] 퀴즈 읽기 API
- [x] 퀴즈 쓰기 API (관리자)
- [x] 퀴즈챕터 읽기 API (키워드 검색)
- [x] 리더보드 및 퀴즈기록목록 읽기 API (페이징)
- [x] 퀴즈기록 읽기 및 쓰기 API
- [x] [_Restful API 디자인 확인하기_](https://github.com/WithBible/withbible-server/wiki/RESTful-API-%EB%94%94%EC%9E%90%EC%9D%B8)
- [x] 퀴즈기록 쓰기 API 호출 → 평균 맞힌개수 데이터 실시간 응답 → FE단 실시간 차트 변경
  ```
  Pusher Channels: 웹소켓 기반 (리소스: 요청 20만건 제한)
  ```
- [x] 써드파티 연결여부 재요청 전략
  - [_코드 확인하기_](https://github.com/WithBible/withbible-server/blob/main/src/configs/database.js#L25-L46)
- [ ] 브라우저-웹서버 간 HTTP 캐싱

### 보안

- [x] 인증정보 암호화 (`Basic 인증`)
- [x] 비밀번호 해쉬 (`bcrypt`)
- [x] cors 허용범위 대상 선정
- [x] 클라우드 환경 HTTPS(TLS) 인증서 자동발급 (`cloudtype` 플랫폼 지원)
- [ ] 로컬 환경 HTTPS(TLS) 인증서 자동갱신
  ```
  mkcert: 2025-04-25 만료
  ```
- [x] 민감한 설정 파일 `private repo`에서 관리
  ```
  - public repo → private repo 접근 토큰 2023-08-15 만료 (90일 단위로 수동갱신)
  - Bearer 인증
  ```
- [ ] 이용약관 관리
- [ ] [_세션 설계 확인하기_](https://github.com/WithBible/withbible-server/wiki/%EC%84%B8%EC%85%98-%EC%84%A4%EA%B3%84)

### 서버운영

- [x] 클라우드 환경
  ```
  웹서버: SWYG(스위그)
  WAS, 세션저장소 및 캐시서버: cloudtype (리소스: 공유 CPU, 512MB 메모리, 2GB 디스크)
  DBMS: PlanetScale (리소스: 5GB 디스크)
  ```
- [x] 배포
  ```
  웹서버 수동배포: 배포요청 → SWYG(스위그) 관리자측 승인
  WAS 자동배포: 
  - cloudtype → Github 접근 토큰 2023-08-15 만료 (90일 단위로 수동갱신)
  ```
- [x] 도메인 연결 (`cloudtype` 플랫폼 지원)
- [x] 로깅 (HTTP통신: `morgan`, 앱내부: `winston`)
- [x] 모니터링 (WAS: `Sentry`, DBMS: `문제시 InnoDB 로그확인`)
- [x] 테스트 (부하테스트: `Artillery`, 성능테스트: `Clinic.js`)
  - [_부하테스트로 발견한 이슈 및 해결과정 확인하기_](https://github.com/WithBible/withbible-server/issues/4)

### 자동화

- [x] 전월 퀴즈등록수 푸시알림 배치기능 (`node-cron`, `Pusher Beams`)
  ```
  Pusher Beams: (리소스: 1,000 connections)
  ```
- [x] 기계학습 기반 퀴즈 카테고리 자동분류 시스템 (모델 정확도: `43.75%`)
  - [_코드 확인하기_](https://colab.research.google.com/drive/13kv_-sjqeKHmDx1JuMasDd8mVJKW5o8Q#scrollTo=h0Uo9cPDBeWD)