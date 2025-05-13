## 🔍 /api/naver-search

<br>

### 설명
네이버 책 검색 API를 프론트엔드에서 직접 호출하지 않고, 서버에서 중계하는 프록시 API입니다.
Client ID와 Secret 보안 유지를 위해 필요합니다.

<br>

### 메서드
`GET`

<br>

### 엔드포인트
`/api/naver-search?query=검색어`

<br>

### 요청 예시

```
GET /api/naver-search?query=사피엔스&display=5&start=1
```

<br>

### 응답 예시
(네이버 Open API 그대로)
```json
{
  "items": [
    {
      "title": "<b>사피엔스</b> - 인류의 미래",
      "link": "https://book.naver.com/bookdb/book_detail.php?bid=123456",
      "image": "https://bookthumb.phinf.naver.net/cover/123/456.jpg",
      "author": "유발 하라리",
      "publisher": "김영사",
      "pubdate": "2015-01-01",
      "description": "문명의 기원을 추적하는 놀라운 이야기..."
    },
    
    ...
  ]
}
```

<br>

### 필드설명

**쿼리 파라미터**
query | string | ✅ | 검색할 책 제목 또는 키워드
-- | -- | -- | --
display | number | ❌ | 한 번에 가져올 결과 수 (기본값: 20)
start | number | ❌ | 검색 시작 위치 (기본값: 1)

<br>

**응답 필드**
필드명 | 타입 | 설명
-- | -- | --
title | string | 책 제목
link | string (URL) | 네이버 책 상세 페이지 링크
image | string (URL) | 책 표지 썸네일 URL
author | string | 저자 이름
publisher | string | 출판사
pubdate | string | 출판일 (YYYYMMDD)
description | string | 책 설명 요약



