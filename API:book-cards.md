## 📚 /api/book-cards

<br>

### 설명
모든 책을 순서대로 감상할 수 있는 슬라이드 뷰입니다.<br>
하나의 책 요약 카드 묶음을 넘기면 다음 책으로 자동 전환됩니다. <br>
`ShortBooksPage`에서 사용되며, 메인 피드처럼 활용됩니다.

<br>

### 메서드
`GET`

<br>

### 엔드포인트
`/api/book-cards`

<br>

### 응답 예시
```json
[
  {
    "id": "9791168473690",
    "title": "사피엔스",
    "author": "유발 하라리",
    "book_cover": "https://...jpg",
    "image_url": "https://...png",
    "likes": 0,
    "summary": [
      "인류는 진화의 산물이다.",
      "지능은 생존을 위한 도구였다."
    ]
  },
  ...
]
```

<br>

### 필드 설명

필드명 | 타입 | 설명
-- | -- | --
id | string | 책 고유 ID (ISBN)
title | string | 책 제목
author | string | 저자 이름
book_cover | string (URL) | 책 표지 이미지 주소
image_url | string (URL) | DALL-E 기반 생성 이미지 주소
likes | number | 카드 좋아요 수
summary | string[] | GPT가 요약한 카드 문장 리스트



