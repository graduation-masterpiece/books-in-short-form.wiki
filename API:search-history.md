## 📝 /api/search-history

<br>

### 설명
사용자가 입력한 검색어를 검색 기록에 저장하는 기능입니다.
검색어는 Redis의 ZSET에 저장되며, 최근 100개의 검색어만 유지됩니다.

<br>

### 메서드
`POST`

<br>

### 엔드포인트
`/api/search-history`

<br>

### 요청 예시

```
POST /api/search-history
Content-Type: application/json

{
  "query": "검색어자동완성"
}

```

<br>

### 응답 예시

```json
{
  "success": true
}

```

<br>

### 오류 응답 예시

```json
{
  "error": "Query is required"
}

```

<br>

### 필드설명

**쿼리 파라미터**
이름 | 타입 | 필수유무 | 설명
-- | -- | -- | -- 
query | string | ✅ | 저장할 검색키워드

<br>

**응답필드**
필드명 | 타입 | 설명
-- | -- | --
success | boolean | 성공적으로 저장 시 true 반환
error | string | 오류 발생 시 메시지


