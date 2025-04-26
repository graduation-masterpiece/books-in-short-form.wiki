## 🔍 /api/autocomplete

<br>

### 설명
검색창에 글자를 입력할 때마다 관련된 추천 검색어 리스트를 빠르게 제공하는 기능입니다.

<br>

### 메서드
`GET`

<br>

### 엔드포인트
`/api/autocomplete`

<br>

### 요청 예시

```
GET /api/autocomplete?prefix=검색어
```

<br>

### 응답 예시

```json
{
  "suggestions": [
    "검색어자동완성",
    "검색어순위",
    "검색어추천",
    "검색어트렌드",
    "검색어분석"
  ]
}
```

<br>

### 오류 응답 예시

```json
{
  "error": "Prefix is required"
}
```

<br>

### 필드설명

**쿼리 파라미터**
이름 | 타입 | 필수유무 | 설명
-- | -- | -- | -- 
prefix | string | ✅ | 자동완성할 검색어의 키워드

<br>

**응답필드**
필드명 | 타입 | 설명
-- | -- | --
suggestions | string array | 입력한 prefix로 시작하는 추천 검색어 목록(최대 10개)


