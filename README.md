# CNU CSE Compile - 행사 관리 시스템

## 프로젝트 개요
행사 신청부터 당일 참여확인까지의 전체 프로세스를 관리하는 웹 프로그램입니다.

## 주요 기능

### 사용자 플로우
- 행사 목록 조회
- 행사 상세 정보 확인
- 행사 신청 및 QR코드 발급
- 마이페이지에서 신청 내역 및 출석 현황 확인

### 관리자 플로우
- 행사 생성 및 관리
- 실시간 신청자 현황 모니터링
- QR 스캐너를 통한 출석 확인
- 대시보드를 통한 통계 확인

## 파일 구조

```
wpTP/
├── index.html              # 로딩 페이지
├── login.html              # 로그인 페이지
├── signup.html             # 회원가입 페이지
├── user-home.html          # 사용자 홈 (행사목록)
├── event-detail.html       # 행사 상세
├── qr-issue.html           # QR 발급
├── mypage.html             # 마이페이지
├── admin-home.html         # 관리자 홈
├── create-event.html       # 행사 생성
├── qr-scanner.html         # QR 스캐너
├── applicant-status.html   # 신청자 현황
├── css/
│   └── style.css           # 메인 스타일시트
└── images/                 # 이미지 파일들
```

## 사용된 기술
- HTML5
- CSS3 (Flexbox, Grid, 애니메이션)
- 반응형 디자인
- 모던 UI/UX 디자인

## 주요 특징
- 반응형 디자인으로 모바일/태블릿/데스크톱 지원
- 모던한 그라데이션과 애니메이션 효과
- 직관적인 사용자 인터페이스
- 관리자와 사용자 역할 분리

## 향후 개발 예정
- JavaScript 기능 구현
- 백엔드 연동
- 데이터베이스 연동
- 실제 QR 코드 생성 및 스캔 기능
