### `POST /api/v1/recommendations`
- 추천을 요청한다.
- 응답으로 jobId를 받는다.
- 추천에 대한 응답은 SSE를 통해 전달받는다.

### `GET /api/v1/recommendations/{jobId}/stream`
- 응답을 받기 위한 SSE 연결