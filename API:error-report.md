## 🐞 /api/error-report

<br>

### 설명
특정 책 페이지에서 발생한 오류 유형을 서버에 신고하는 기능입니다.
신고된 오류는 error_reports 테이블에 저장됩니다.

<br>

### 메서드
`POST`

<br>

### 엔드포인트
`/api/book/:id`

<br>

### 요청 예시

```json
POST /api/error-report
Content-Type: application/json

{
  "book_info_id": 123,
  "error_type": "텍스트 오류",
  "report_time": "2025-05-12T14:32:00"
}
```

<br>

### 응답 예시

```json
{
  "message": "Reporting error complete."
}
```

<br>

### 오류 응답 예시
```json
{
  "error": "Failed to report the error."
}
```

<br>

### 필드설명

**경로 파라미터**
이름 | 타입 | 필수유무 | 설명
-- | -- | -- | --
book_info_id | number | ✅ | 오류가 발생한 책의 고유 ID
error_type | string | ✅ | 오류 유형 (예: "텍스트 오류", "이미지 누락" 등)
report_time | string (ISO 8601) | ✅ | 오류 신고 시각 (예: "2025-05-12T14:32:00")

<br>

**응답필드**
필드명 | 타입 | 설명
-- | -- | --
message | string | 오류가 성공적으로 신고되었을 때 반환
error | string | 오류 신고에 실패했을 때 반환
