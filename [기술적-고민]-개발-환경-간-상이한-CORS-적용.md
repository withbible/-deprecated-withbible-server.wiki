## 배경

CORS 위반에 대한 해결을 Proxy 구축이 아닌, API 서버에서 허용 대상을 정해줌으로써 해결하고 싶었습니다.

<table>
<tr>
<th>Proxy 구축</th>
<th>API 서버에서 허용 대상 지정</th>
</tr>
<tr>
<td>
  <img src="https://user-images.githubusercontent.com/53007747/209511152-6b85d8b5-ad2b-42c5-917e-f763804c671c.png" />
</td>
<td>
  <img src="https://user-images.githubusercontent.com/53007747/209511221-55161a0c-b70d-4bd7-982b-603a0a6142da.png" />
</td>
</tr>
</table>

허용 대상을 지정함으로써, 클라우드 환경에는 CORS 위반 에러가 사라졌지만 로컬 환경에는 에러가 유지되었습니다.

프론트엔드 코드는 다음과 같습니다. 다음은 백엔드측 baseURL을 지정하는 부분입니다. 이를 지정하지 않을 시, baseURL은 프론트엔드측 URL(localhost:3000)을 기준으로 API를 요청하기 때문에 응답이 오지 않습니다. REACT_APP_HOST 는 개발 환경 간에 서로 다른 baseURL 로 연결 되게 설정한 환경변수입니다. .env.development 파일의 REACT_APP_HOST 에는 로컬 환경의 baseURL 을, .env.production 파일의 REACT_APP_HOST 에는 배포 환경의 baseURL 을 설정합니다.

```js
axios.defaults.baseURL = process.env.REACT_APP_HOST;
```

백엔드 코드는 다음과 같습니다. origin 키의 값으로 CORS 허용 대상을 지정합니다.
```js
const { LOCAL_GUEST, CLOUD_GUEST } = process.env;

const corsOptions = {
  origin: [LOCAL_GUEST, CLOUD_GUEST],
  methods: ["GET", "PUT", "POST", "PATCH", "DELETE"],
  credentials: true,
};
```
    
원인 파악을 할 수 없어 현재로썬 로컬 환경에서는 Proxy 구축을 사용하고, 클라우드 환경에서는 허용 대상을 지정해주는 방식을 사용하였습니다.

## 해결

.env.development 의 환경변수에 프로토콜 부분이 누락된 점이 원인이었습니다. (`REACT_APP_HOST=localhost:5000`)

프로토콜을 추가함으로써 해결할 수 있었습니다. (`REACT_APP_HOST=https://localhost:5000`)