## 📖 /api/book/:id

### 설명
특정 책 하나에 대한 요약 카드만 슬라이드 형식으로 볼 수 있는 API입니다. <br>
`My Library` 또는 공유 링크에서 진입할 때 사용됩니다.

<br>

### 메서드
`GET`

<br>

### 엔드포인트
`/api/book/:id`

<br>

### 응답 예시
```json
{
  "id": "9791168473690",
  "title": "사피엔스",
  "author": "유발 하라리",
  "book_cover": "https://...jpg",
  "image_url": "https://...png",
  "likes": 0,
  "summary": [
    "인류는 진화의 산물이다.",
    "지능은 생존의 도구였다."
  ]
}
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



