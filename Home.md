### API

- [x] 인증 API (세션방식)
- [ ] 인증회복수단 (`sendgrid/mail`)
- [x] 퀴즈 읽기 API 및 쓰기 API (관리자)
- [x] 퀴즈검색 API (`SQL LIKE 연산자`)
- [x] 리더보드 및 퀴즈기록목록 읽기 API (페이징)
- [x] 퀴즈기록 읽기 API 및 쓰기 API
- [x] 전월 퀴즈등록수 웹푸시 알림 자동화(`node-cron`, `fcm`)
- [x] 퀴즈기록 쓰기 이후, 평균 맞힌갯수 실시간 차트 트리거 (`Pusher Channels`)
  > _요청 20만건 초과 시 서비스 불가_

### 보안

- [x] 인증정보 암호화 (`Basic 인증`)
- [x] 비밀번호 해쉬 (`bcrypt`)
- [x] 클라우드 환경 HTTPS(TLS) 인증서 자동발급 (`cloudtype` 플랫폼 지원)
- [ ] 로컬 환경 HTTPS(TLS) 인증서 자동갱신
  > _`mkcert`: `2025-04-25` 만료_
- [x] 민감한 설정 파일 `private repo`에서 관리
  > _`public repo` → `private repo` 접근 토큰: `2023-08-15` 만료 (90일 단위로 수동 갱신)_
- [ ] 사용자 약관
- [ ] [세션 설계](https://github.com/WithBible/withbible-server/wiki/%EC%84%B8%EC%85%98-%EC%84%A4%EA%B3%84)

### 서버개발

- [x] 세션저장 (세션당 json파일 저장)
  - [x] PaaS에 WAS 배포시 파일 휘발. 세션 저장소 필요
- [x] 로깅 (HTTP통신: `morgan`, 앱내부: `winston`)
- [x] cors 허용범위 대상 선정

### 서버운영

- [x] 클라우드 환경 배포 (리소스: `공유 CPU`, `512MB 메모리`, `2GB 디스크`)
- [x] 자동배포 
  > _`cloudtype` → `Github` 접근 토큰: `2023-08-15` 만료_
- [x] 도메인 연결 (`cloudtype` 플랫폼 지원)
- [x] 모니터링 (WAS: `Sentry`, DBMS: 문제시 로그확인)

### 테스트

- [x] 성능테스트 (성능분석: `clinic.js`, 부하테스트: `artillery`)
- [ ] 기능테스트 (수동테스트: `Postman`, 자동테스트: 미정)
- [ ] 보안테스트

### 데이터베이스

- [x] 테이블 간 행트리거
  > [_자세한 설명 확인하기_](https://www.erdcloud.com/p/vzY38iExRFRMcLYNv)
- [x] `챕터일련번호채번`-`퀴즈등록`-`선택지등록`의 일련과정 트랜잭션
  > [_관련 코드 확인하기_](https://github.com/WithBible/withbible-server/blob/main/src/Quiz/service.js#L19-L45)

### 자동화

- [x] 퀴즈 카테고리 자동분류 시스템 (모델 정확도: `43.75%`)
  > [_코드 확인하기_](https://colab.research.google.com/drive/13kv_-sjqeKHmDx1JuMasDd8mVJKW5o8Q#scrollTo=h0Uo9cPDBeWD)