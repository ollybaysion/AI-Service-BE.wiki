## Recommendation
#### `POST /api/v1/recommendations`
- 추천을 요청한다.
- 응답으로 jobId를 받는다.
- 추천에 대한 응답은 SSE를 통해 전달받는다.

#### `GET /api/v1/recommendations/{jobId}/stream`
- 응답을 받기 위한 SSE 연결
- Event
  - `ack`: GET 이후 직후 1번. SSE 연결이 정상적으로 연결됨을 의미.
  - `done`: 작업이 정상적으로 완료됨. LLM Response 전달.
  - `error`: 작업 실패.


## Auth
#### `GET /oauth2/authroization/{provider}`
#### `POST /auth/refresh`
#### `POST /auth/logout`
#### `GET /api/me`
- 현재 로그인한 사용자 정보를 반환

