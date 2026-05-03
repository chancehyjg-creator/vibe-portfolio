# 포트폴리오 웹사이트

백현정의 개인 포트폴리오 웹사이트입니다. 웹 개발자 & UI/UX 디자이너로서의 역량과 프로젝트를 소개합니다.

## 🎯 프로젝트 개요

- **목적**: 개인 역량 및 프로젝트 포트폴리오展示
- **디자인 컨셉**: 현대적, 미니멀, 전문적
- **주요 기능**: 반응형 디자인, 인터랙티브 요소, 프로젝트 필터링

## ✨ 주요 기능

### 🏠 페이지 구성
- **히어로 섹션**: 시선을 끄는 자기소개 및 CTA
- **소개**: 개인 정보 및 통계
- **기술 스택**: 사용 가능한 기술 목록
- **프로젝트**: 포트폴리오 작품 갤러리
- **경력**: 타임라인 형식의 경력 기록
- **연락처**: 문의 폼 및 연락 정보

### 🎨 디자인 특징
- **반응형 웹**: 모든 디바이스 최적화
- **모던 UI**: 그라데이션, 애니메이션, 효과
- **인터랙티브**: 호버 효과, 스크롤 애니메이션
- **사용자 경험**: 부드러운 네비게이션, 빠른 로딩

### 🛠️ 기술적 특징
- **프로젝트 필터링**: 카테고리별 프로젝트 필터링
- **폼 검증**: 실시간 입력 유효성 검사
- **알림 시스템**: 사용자 친화적 피드백
- **성능 최적화**: 지연 로딩, 이미지 최적화

## 📁 파일 구조

```
portfolio-website/
├── index.html          # 메인 HTML 페이지
├── styles.css          # 스타일시트
├── script.js           # 자바스크립트 기능
└── README.md          # 프로젝트 설명
```

## 🛠️ 기술 스택

### 프론트엔드
- **HTML5**: 시맨틱 마크업, 웹 표준
- **CSS3**: Flexbox, Grid, 애니메이션, 반응형 디자인
- **JavaScript**: ES6+, DOM 조작, 이벤트 처리

### 디자인
- **Typography**: Inter, Noto Sans KR
- **Icons**: Font Awesome 6.4.0
- **Colors**: CSS Variables, 그라데이션 효과

### 기능
- **Intersection Observer**: 스크롤 애니메이션
- **Form Validation**: 클라이언트 측 검증
- **Local Storage**: 테마 설정 저장

## 🎨 디자인 시스템

### 색상 팔레트
```css
--primary-color: #667eea;
--secondary-color: #764ba2;
--accent-color: #f093fb;
--text-primary: #2d3748;
--text-secondary: #718096;
```

### 타이포그래피
- **제목**: Inter Bold (700)
- **본문**: Inter Regular (400)
- **한글**: Noto Sans KR

### 브레이크포인트
- **데스크톱**: 1200px+
- **태블릿**: 768px - 1199px
- **모바일**: 767px-

## 🚀 실행 방법

1. 프로젝트 폴더를 다운로드합니다
2. `index.html` 파일을 웹 브라우저에서 열기
3. 또는 로컬 서버를 실행하여 확인

```bash
# Python 서버 실행
python -m http.server 8000

# Node.js 서버 실행
npx serve .

# Live Server (VS Code 확장프로그램)
```

## 📱 반응형 디자인

### 데스크톱 (1200px+)
- 그리드 레이아웃
- 호버 효과
- 풀 네비게이션

### 태블릿 (768px - 1199px)
- 적응형 그리드
- 터치 친화적 UI
- 중간 크기 네비게이션

### 모바일 (767px-)
- 싱글 컬럼 레이아웃
- 햄버거 메뉴
- 터치 최적화

## 🎯 주요 프로젝트

### 1. 이커머스 플랫폼
- **기술**: React, Node.js, MongoDB
- **특징**: 온라인 쇼핑몰, 결제 시스템

### 2. 피트니스 추적 앱
- **기술**: React Native, Firebase
- **특징**: 운동 기록, 건강 관리

### 3. 브랜드 디자인 시스템
- **기술**: Figma, UI/UX
- **특징**: 디자인 시스템, 브랜드 가이드

## 🔧 커스터마이징

### 색상 변경
```css
:root {
    --primary-color: #새로운색상;
    --secondary-color: #새로운색상;
}
```

### 폰트 변경
```html
<link href="https://fonts.googleapis.com/css2?family=새로운폰트&display=swap" rel="stylesheet">
```

### 프로젝트 추가
```html
<div class="project-card" data-category="web">
    <!-- 프로젝트 내용 -->
</div>
```

## 📊 성능 최적화

### 이미지 최적화
- WebP 형식 사용
- 지연 로딩 구현
- 적절한 크기 조절

### 코드 최적화
- CSS/JS 압축
- 불필요한 코드 제거
- 효율적인 선택자 사용

### 로딩 최적화
- 리소스 미리 로딩
- 캐싱 전략
- CDN 활용

## 🌐 배포

### Netlify
1. GitHub 저장소 연결
2. 빌드 설정: `npm run build`
3. 자동 배포 활성화

### Vercel
1. 프로젝트 임포트
2. 빌드 명령어 설정
3. 도메인 연결

### GitHub Pages
1. `gh-pages` 브랜치 생성
2. 설정에서 Pages 활성화
3. 소스 브랜치 선택

## 🔍 SEO 최적화

### 메타 태그
```html
<meta name="description" content="백현정의 포트폴리오 웹사이트">
<meta name="keywords" content="웹개발, UI/UX, 포트폴리오">
<meta property="og:title" content="백현정 - 웹 개발자">
```

### 구조화된 데이터
```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "백현정",
  "jobTitle": "웹 개발자"
}
```

## 🐛 브라우저 호환성

### 지원 브라우저
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### 폴리필
- Intersection Observer
- CSS Grid
- Flexbox

## 📞 연락처 정보

- **이메일**: hyeonjeong@example.com
- **전화**: 010-1234-5678
- **위치**: 서울, 대한민국
- **GitHub**: https://github.com/username

## 🤝 기여

이 프로젝트는 개인 포트폴리오로 관리되고 있습니다. 버그 리포트나 개선 제안은 환영합니다.

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 🔄 업데이트 로그

### v1.0.0 (2024-05-01)
- 초기 버전 릴리스
- 기본 기능 구현
- 반응형 디자인 적용

---

**제작**: 백현정  
**버전**: 1.0.0  
**최종 업데이트**: 2024년 5월 1일
