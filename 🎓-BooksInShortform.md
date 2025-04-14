
# 🎓 BooksInShortform

<br>

## 1. 📌 프로젝트 개요

<br>

### 프로젝트 이름
(국문) **카드뉴스로 보는 책** <br>
(영문) **Books in short form**

<br>

### 한 줄 요약
"책 제목을 입력하면 AI가 내용을 요약하고 이미지까지 생성해 카드뉴스 형태로 보여주는 웹 서비스"

<br>

### 기획 배경
- 숏폼 콘텐츠의 인기와 함께, 짧고 시각적인 방식으로 책을 소개하면 독서 진입장벽을 낮출 수 있음
- 독서율 저하와 문해력 문제를 해결할 수 있는 교육적 콘텐츠 가능성

<br>

### 프로젝트 목표
- 사용자가 책 제목만 입력하면, GPT와 이미지 생성 모델을 통해 자동으로 카드뉴스를 생성
- 책 검색 기능과 연동하여 사용자 편의성 향상
- 웹 기반으로 누구나 쉽게 접근 가능한 플랫폼 구현

<br>

---

<br>

## 2. 👥 팀 구성 및 역할 분담

<br>

| 이름  | 역할    | 주요 담당 업무                  |
| --- | ----- | ------------------------- |
| 박재혁 | 팀장    | 전체 일정 관리, SNS 및 출판사 협업 추진 |
| 고희성 | 백엔드   | DB 구축, 공유 기능 개발           |
| 김시온 | 백엔드   | API 설계, EC2 배포            |
| 손성민 | 프론트엔드 | React 기반 웹 UI 개발          |

<br>

---

<br>

## 3. 🏗 시스템 아키텍처

<br>

### Architecture

<img width="600" alt="스크린샷 2025-04-14 15 01 40" src="https://github.com/user-attachments/assets/d587c534-a484-4909-8cdb-9646a61a6f9f" />

<br><br>

### Usecase

<img width="500" alt="스크린샷 2025-04-14 15 02 05" src="https://github.com/user-attachments/assets/e4ddab4d-cc42-4c5f-8958-7dfbd75316e2" />

<br><br>

### ERD

<img width="500" alt="스크린샷 2025-04-14 15 04 17" src="https://github.com/user-attachments/assets/445a74e6-18b9-41e9-bf19-249cf72397bc" />

<br><br>

### Sequence

<img width="500" alt="스크린샷 2025-04-14 15 17 24" src="https://github.com/user-attachments/assets/a6afbd5b-1fa5-433c-95c4-83d3a25e55d7" />


<br><br>


### 사용기술

| 구분       | 기술            | 설명                                |
|------------|-----------------|-------------------------------------|
| 프론트엔드 | React           | 사용자 인터페이스 구현              |
| 백엔드     | Node.js         | 서버 사이드 API 처리                |
| 데이터베이스 | MySQL          | 사용자 및 카드뉴스 데이터 저장      |
| API      | OpenAI GPT      | 책 설명 자동 요약                   |
|         | DALL·E          | 요약 내용 기반 이미지 생성          |
|         | Naver Book API  | 책 기본 정보 및 설명 수집           |
| 인프라     | AWS EC2         | 백엔드 서버 호스팅                  |
|          | AWS S3          | 프론트엔드 정적 파일 호스팅         |
| 배포 도구  | GitHub          | 형상 관리 및 협업                   |
|          | GitHub Actions  | CI/CD 자동 배포                     |




<br><br>


---

<br>

## 4. 🧱 개발 과정 

<br>

| **기간**              | **주요 내용**                                                                                                           |
| ------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **2024.09**         | - 졸업작품 주제 선정 ("카드뉴스로 보는 책")                                                                                         |
| **2024.10**         | - 기획서 작성<br>- 유사 서비스 조사 및 분석<br>- GPT 및 Naver Book API 가능성 탐색                                                       |
| **2024.11**         | - 네이버 책 검색 API 연동 테스트<br>- GPT 요약 기능 실험<br>- 카드뉴스 형식 및 UI 아이디어 정리<br>- 시스템 아키텍처 및 API 설계                            |
| **2024.12**         | - 프론트엔드 UI 기본 틀 완성<br>- 카드 레이아웃 그리드 설계<br>- 백엔드 API 테스트 (GPT, 책 요약 연결)<br>- DALL·E 이미지 생성 연동<br>- 카드뉴스 구성 자동화 로직 개발 |
| **2025.01**         | - AWS Lambda 배포 및 환경 세팅                                                                                             |
| **2025.02**         | - ERD, Use Case Diagram 작성    <br>- 마케팅 전략 초기 기획 (SNS 공유, 출판사 제안)                                                   |
| **2025.03**         | - 도서 카테고리 제한 방식 기획<br>- 공유 기능 개발                                                                                    |
| **2025.04**<br>(예정) | - UI 시안 업데이트 및 디자인 통일<br>- 전체 서비스 통합 테스트 시작                                                                         |
| **2025.05**<br>(예정) | - 마케팅<br>- 사용자 테스트 및 피드백 반영                                                                                         |
| **2025.06**<br>(예정) | - 최종 디버깅 및 안정화 작업<br>- 시연 영상 제작<br>- 최종 발표 준비                                                                       |


---

<br>

## 5. 💡 마케팅 및 차별성

<br>

### 🔸 마케팅 방향

<br>

- SNS(인스타그램) 계정 운영 

<img src="https://github.com/user-attachments/assets/72f3cda8-e0df-4df6-b407-60834486eaf0" width="400" />


<br><br>


- 출판사 대상 B2B 협업 제안


<img src="https://github.com/user-attachments/assets/600e4937-0746-4768-8018-036abc7e8cbb" width="700" />


<br><br>


### 🔸 활용 분야

- 어린이, 청소년 독서 교육용 콘텐츠
- 책 고르기 어려운 사용자에게 요약 가이드 제공
- 책 기반 커뮤니티 플랫폼으로 확장 가능

<br>

---

<br>

## 6. 📦 최종 결과물

<br>

https://bookcard.site/

<img width="600" alt="스크린샷 2025-04-14 15 29 35" src="https://github.com/user-attachments/assets/1f1a03b6-010c-4cf6-b5db-ca56df0e5e5d" />


<br><br>

### 카드뉴스 예시

<table>
  <tr>
    <td><img width="300" src="https://github.com/user-attachments/assets/f7a28b1d-9fb4-4995-9325-2c208d840f09" /></td>
    <td><img width="300" src="https://github.com/user-attachments/assets/608eb35b-84ad-4895-be77-ebf398340f5b" /></td>
    <td><img width="300" src="https://github.com/user-attachments/assets/22b81a66-26f9-4dc1-870e-e068a974aa57" /></td>
  </tr>
</table>

<br>

### 주요 기능 요약

- 책 검색 및 자동 카드뉴스 생성
- 카드 공유 기능
- 라이브러리 기능

<br>

---

<br>

## 7. 📁 부록

<br>

### 선행 연구 및 참고 자료

- [1] 이진, “숏폼 동영상 콘텐츠의 유형 연구”, 인문콘텐츠 58호, 2020
- [2] Liu et al., “Short-Form Videos for Public Library Marketing”, Applied Sciences, 2023
- [3] 김영주 외, “도서관 인스타그램 운영 개선”, 한국도서관·정보학회지, 2021
- [4] 오픈서베이, “소셜미디어·검색포털 리포트 2023”

<br>

### 프로젝트 기간

- 시작일: 2024.09.22
- 종료일: 2025.06.xx (최종 발표)



---
