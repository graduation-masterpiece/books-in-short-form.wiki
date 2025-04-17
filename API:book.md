## ✏️ /api/book

<br>

### 설명
책 정보를 입력받아 DB에 저장하고,<br>
OpenAI GPT를 사용해 책 요약 문장(summary) 을 생성한 뒤, <br>
DALL·E를 사용해 이미지(image_url) 도 자동 생성하여 카드로 저장하는 API입니다. <br>
카드 생성은 하나의 요청으로 모두 처리됩니다.

<br>

### 메서드
`POST`

<br>

### 엔드포인트
`/api/book`

<br>

### 요청 예시
```json
{
  "isbn": "9791168473690",
  "title": "사피엔스",
  "author": "유발 하라리",
  "publisher": "김영사",
  "pubdate": "2015-01-01",
  "description": "인류의 기원을 추적하는 역사서로...",
  "book_cover": "https://...jpg"
}
```

<br>

### 응답 예시
```json
{
  "message": "책 정보와 이미지, 요약본이 성공적으로 저장되었습니다.",
  "imageUrl": "https://...png",
  "summary": [
    "인류는 진화의 산물이다.",
    "지능은 생존의 도구였다."
  ]
}
```

<br>

### 필드 설명

**요청 필드**

필드명 | 타입 | 설명
-- | -- | --
isbn | string | 책 고유 ID (ISBN)
title | string | 책 제목
author | string | 저자 이름
publisher | string | 출판사 이름
pubdate | string (YYYY-MM-DD) | 출판일
description | string | 책 소개/설명 (GPT 입력용)
book_cover | string (URL) | 책 표지 이미지 URL

<br>

**응답 필드**

필드명 | 타입 | 설명
-- | -- | --
message | string | 처리 결과 메시지
imageUrl | string (URL) | 생성된 카드 이미지 URL
summary | string[] | GPT가 생성한 책 요약 카드 문장 배열


