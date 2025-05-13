## 🗃️ /api/my-library

<br>

### 설명
사용자가 생성한 책 카드들을 썸네일 리스트 형태로 조회하는 API입니다. <br>
`MyLibraryPage`에서 사용되며, 책을 클릭하면 /api/book/:id로 연결됩니다.

<br>

### 메서드
`GET`

<br>

### 엔드포인트
`/api/my-library`

<br>

### 응답 예시
```json
[
  {
    "id": "9791168473690",
    "title": "사피엔스",
    "image_url": "https://...png",
    "likes": 0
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
image_url | string (URL) | 생성된 카드 이미지 주소
likes | number | 카드 좋아요 수

