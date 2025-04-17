## 🔍 /api/naver-search

### 설명
네이버 책 검색 API를 프론트엔드에서 직접 호출하지 않고, 서버에서 중계하는 프록시 API입니다.
Client ID와 Secret 보안 유지를 위해 필요합니다.

### 메서드
`GET`

### 엔드포인트
`/api/naver-search?query=검색어`

### 응답 예시
(네이버 Open API 그대로)
```json
{
  "items": [
    {
      "title": "사피엔스",
      "author": "유발 하라리",
      "description": "문명의 진화를 탐구하는 책",
      ...
    }
  ]
}
```
