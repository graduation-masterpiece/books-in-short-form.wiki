### 📌 Base URL

https://bookcard.site/api


<br><br>

### API 목록


기능 | 메서드 | URI | 설명
-- | -- | -- | --
📚 책 피드 (다중 책 슬라이드) | GET | /api/book-cards | 여러 책을 순서대로 넘기며 감상
📖 단일 책 카드 슬라이드 | GET | /api/book/:id | 특정 책의 요약 카드를 슬라이드 형식으로 감상
🗃️ 내 서재 (썸네일 목록) | GET | /api/my-library | 생성한 책 카드들을 썸네일로 한눈에 조회
✏️ 카드 생성 | POST | /api/book | 책 정보 저장 + 요약 + 이미지 자동 생성
🔍 책 검색 (네이버) | GET | /api/naver-search | 네이버 책 검색 API 중계
📎 SNS 미리보기 페이지 | GET | /meta/book/:id | SNS 공유용 OG 메타태그 HTML 응답


<br><br>


### API 흐름과 사용자 화면 관계


~~~
[ Short Books 탭 ]
  └── GET /api/book-cards
         └ 여러 책 카드 요약을 연속 슬라이드
            (책 단위로 다음 카드 전환됨)

[ My Library 탭 ]
  └── GET /api/my-library
         └ 생성한 책 카드들 썸네일 리스트
             ↓ 클릭 시
         GET /api/book/:id
         └ 해당 책의 요약 카드들을 슬라이드

[ 공유 시 ]
  └── GET /meta/book/:id
         └ OG 메타 태그 포함 HTML (SNS 미리보기용)
~~~

<br><br>

### 📂 상세 API 페이지 보기 


- [📚 /api/book-cards](./API:api book‐cards)
- 📖 /api/book/:id
- 🗃️ /api/my-library
- ✏️ /api/book
- 🔍 /api/naver-search
- 📎 /meta/book/:id


