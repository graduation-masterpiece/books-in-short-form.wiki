## 📎 /meta/book/:id

<br>

### 설명
SNS에서 링크를 공유할 때, OG 메타 태그가 포함된 HTML 페이지를 반환합니다. <br>
크롤러가 정보를 읽기 위한 API 이며, 일반 사용자가 접근하면 상세 페이지로 리디렉션됩니다.

<br>

### 메서드
`GET`

<br>

### 엔드포인트
`/meta/book/:id`

<br>

### 동작 방식
- SNS 크롤러: OG 메타 태그 포함된 HTML 응답
- 일반 브라우저 사용자: `https://bookcard.site/book/:id` 로 301 리디렉션

<br>

### 예시 OG 태그 (응답 HTML 내부)

```html
<meta property="og:title" content="사피엔스 - 책 카드 뉴스" />
<meta property="og:description" content="문명의 기원을 추적하는 놀라운 이야기..." />
<meta property="og:image" content="https://bookcard.site/images/sapiens.png" />
<meta property="og:url" content="https://bookcard.site/book/9791168473690" />
```

<br>

### 필드 설명 (렌더링에 사용되는 데이터)

필드명 | 타입 | 설명
-- | -- | --
title | string | 책 제목
description | string | 책 설명 요약
image_url | string (URL) | AI가 생성한 이미지 URL
bookId | string | 책 ID (ISBN)

<br>

### 사용 예시
- 카카오톡, 페이스북, 디스코드 공유 시 썸네일 + 제목 + 설명 자동 미리보기
