## 🗑️ /api/book/:id

<br>

### 설명
특정 책 정보를 삭제하는 기능입니다.
book_card 테이블의 관련 카드 정보를 먼저 삭제한 뒤, book_info 테이블에서 해당 책 정보를 삭제합니다. 마지막으로 error_reports 테이블에서 해당 책과 관련된 오류 보고를 삭제합니다.

<br>

### 메서드
`DELETE`

<br>

### 엔드포인트
`/api/book/:id`

<br>

### 요청 예시

```
DELETE /api/book/123
```

<br>

### 응답 예시

```json
{
  "message": "책이 성공적으로 삭제되었습니다."
}
```

<br>

### 오류 응답 예시
```json
{
  "error": "An error has occurred during deletion in book_card."
}
```

```json
{
  "error": "An error has occurred during deletion in book_info."
}
```

```json
{
  "error": "An error has occurred during deletion in error_reports."
}
```

<br>

### 필드설명

**경로 파라미터**
이름 | 타입 | 필수유무 | 설명
-- | -- | -- | -- 
id | string | ✅ | 삭제할 책의 고유 ID

<br>

**응답필드**
필드명 | 타입 | 설명
-- | -- | --
message | string | 책이 성공적으로 삭제되었을 때 반환
error | string | 오류 발생 시 메시지
