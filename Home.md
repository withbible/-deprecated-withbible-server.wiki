### TO-BE

- [ ] 인증회복수단 (`sendgrid/mail`)
- [ ] 브라우저-웹서버 간 HTTP 캐싱
- [ ] 이용약관 관리
- [ ] [_세션 설계 확인하기_](https://github.com/WithBible/withbible-server/wiki/%EC%84%B8%EC%85%98-%EC%84%A4%EA%B3%84)

### 지표

- [x] 퀴즈기록 쓰기 API 호출 → 평균 맞힌개수 데이터 실시간 응답 → FE단 실시간 차트 변경
  ```
  Pusher Channels: 웹소켓 기반 (리소스: 요청 20만건 제한)
  ```
- [ ] 로컬 환경 HTTPS(TLS) 인증서 자동갱신
  ```
  mkcert: 2025-04-25 만료
  ```
- [x] 민감한 설정 파일 `private repo`에서 관리
  ```
  - public repo → private repo 접근 토큰 2023-11-05 만료 (90일 단위로 수동갱신)
  - Bearer 인증
  ```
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
  - cloudtype → Github 접근 토큰 2023-11-05 만료 (90일 단위로 수동갱신)
  ```
- [x] 전월 퀴즈등록수 푸시알림 배치작업 (`node-cron`, `Pusher Beams`)
  ```
  Pusher Beams: (리소스: 5,000 devices)
  ```
- [x] 기계학습 기반 퀴즈 카테고리 자동분류 시스템 (모델 정확도: `43.75%`)
  - [_코드 확인하기_](https://colab.research.google.com/drive/13kv_-sjqeKHmDx1JuMasDd8mVJKW5o8Q#scrollTo=h0Uo9cPDBeWD)