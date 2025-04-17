## 📖 /api/book/:id

### 설명
특정 책 하나에 대한 요약 카드들만 슬라이드 형식으로 감상할 수 있는 API입니다.
`My Library` 또는 공유 링크에서 진입할 때 사용됩니다.

### 메서드
`GET`

### 엔드포인트
`/api/book/:id`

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