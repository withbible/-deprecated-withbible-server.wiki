### API

- [x] 인증 API (세션방식)
  - [x] 자동로그인 (90일의 maxAge 부여)
- [ ] 인증회복수단 (`sendgrid/mail`)
- [x] 퀴즈 Operation API 및 Interaction API
  - [x] 퀴즈검색 API (`SQL LIKE 연산자`)
  - [x] 월별 퀴즈등록수 Operation API
- [x] 리더보드 Operation API (페이징)
- [x] 퀴즈기록 Operation API (페이징) 및 Interaction API
- [x] 전월 퀴즈등록수 웹푸시 알림 자동화(`node-cron`, `fcm`)
- [x] 퀴즈기록 Interaction 이후, 평균 맞힌갯수 실시간 차트 트리거 (`Pusher Channels`)
  > 요청 20만건 초과 시 서비스 불가

### 보안

- [x] 인증정보 암호화 (`Basic 인증`)
- [x] 비밀번호 해쉬 (`bcrypt`)
- [x] 클라우드 환경 HTTPS(TLS) 인증서 자동발급 (`cloudtype` 플랫폼 지원)
- [ ] 로컬 환경 HTTPS(TLS) 인증서 자동갱신
  > `mkcert`: `2023-04-25` 만료
- [x] 민감한 설정 파일 `private repo`에서 관리
  > `public repo` → `private repo` 접근 토큰: `2023-05-13` 만료
- [ ] 사용자 약관

### 서버개발

- [x] 세션저장 (세션당 json파일 저장)
  - [x] WAS 배포시 파일 휘발. 세션 저장소 필요
- [x] 만료된 세션소거 (워커 프로세스가 1시간단위로 소거)
- [x] 로깅 (HTTP통신: `morgan`, 앱내부: `winston`)
- [x] cors 허용범위 대상 선정

### 서버운영

- [x] 클라우드 환경 배포 (리소스: `공유 CPU`, `512MB 메모리`, `2GB 디스크`, `Debian 10.13`)
- [x] 자동배포 
  > `cloudtype` → `Github` 접근 토큰: `2023-05-13` 만료
- [x] 도메인 연결 (`cloudtype` 플랫폼 지원)
- [ ] 모니터링 (WAS: `Sentry`, DBMS: 문제시 로그확인)
  > `Sentry` 서비스는 `2023-02-15` 이후 무료 trial 변경시 지속적으로 도입할지 결정

### 테스트

- [x] 성능테스트 (성능분석: `clinic.js`, 부하테스트: `artillery`)
- [ ] 기능테스트 (수동테스트: `Postman`, 자동테스트: 미정)
- [ ] 보안테스트

### 데이터베이스

- [x] 테이블 간 행트리거
  > [자세한 설명 확인하기](https://www.erdcloud.com/p/vzY38iExRFRMcLYNv)
- [x] `챕터일련번호채번`-`퀴즈등록`-`선택지등록`의 일련과정 트랜잭션
  > [관련 코드 확인하기](https://github.com/WithBible/withbible-server/blob/main/src/Quiz/service.js#L19-L45)

### 자동화

- [x] 퀴즈 카테고리 자동분류 시스템 (모델 정확도: `36.25%`)
  > [코드 확인하기](https://colab.research.google.com/drive/13kv_-sjqeKHmDx1JuMasDd8mVJKW5o8Q#scrollTo=h0Uo9cPDBeWD)