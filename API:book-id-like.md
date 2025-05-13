## 👍 /api/book/:id/like

<br>

### 설명
특정 책에 대해 사용자가 좋아요를 누를 수 있는 기능입니다.
동일한 IP에서는 24시간에 한 번만 좋아요를 누를 수 있습니다.
좋아요 수는 book_card 테이블에 저장되며, 중복 방지는 Redis를 활용합니다.

<br>

### 메서드
`PATCH`

<br>

### 엔드포인트
`/api/book/:id/like`

<br>

### 요청 예시

```
PATCH /api/book/123/like
```

<br>

### 응답 예시

```json
{
  "likes": 7
}
```

<br>

### 오류 응답 예시

```json
{
  "error": "Can only do it once within 24 hours."
}
```

```json
{
  "error": "Cannot find the book."
}
```

```json
{
  "error": "Server Error - Likes Increment"
}
```


<br>

### 필드설명

**경로 파라미터**
이름 | 타입 | 필수유무 | 설명
-- | -- | -- | -- 
id | string | ✅ | 좋아요를 누를 책의 고유 ID

<br>

**응답필드**
필드명 | 타입 | 설명
-- | -- | --
likes | number | 해당 책의 현재 좋아요 수
error | string | 오류 발생 시 메시지


