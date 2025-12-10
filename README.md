# 개인 포트폴리오 웹사이트

모던하고 반응형 디자인의 개인 포트폴리오 웹사이트입니다. HTML, CSS, 바닐라 자바스크립트만을 사용하여 제작되었습니다.

## ✨ 주요 기능

- **반응형 디자인**: PC, 태블릿, 모바일 모든 기기에서 최적화된 경험 제공
- **모던한 UI/UX**: 그라데이션 색상과 부드러운 애니메이션 효과
- **고정 네비게이션**: 스크롤 시에도 항상 접근 가능한 네비게이션 바
- **프로젝트 포트폴리오**: 카드 형태로 프로젝트를 시각적으로 표현
- **연락처 폼**: 간편한 연락을 위한 폼 제공

## 🎨 섹션 구성

1. **로고와 네비게이션**
   - 그라데이션 로고
   - 스무스 스크롤 네비게이션
   - 모바일 햄버거 메뉴

2. **히어로 섹션**
   - 인상적인 첫 화면
   - 자기소개 및 CTA 버튼
   - 그라데이션 배경

3. **프로젝트 섹션**
   - 3개의 프로젝트 카드
   - 프로젝트 설명 및 기술 스택 태그
   - 호버 효과 및 애니메이션

4. **Contact 섹션**
   - 연락처 정보
   - 연락 폼 (이름, 이메일, 메시지)
   - 폼 유효성 검사

## 🛠️ 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 모던 스타일링 및 애니메이션
- **JavaScript (Vanilla)**: 인터랙티브 기능

## 📁 파일 구조

```
CURSOR_portfolio/
│
├── index.html          # 메인 HTML 파일
├── styles.css          # 스타일시트
├── script.js           # JavaScript 기능
└── README.md           # 프로젝트 문서
```

## 🚀 사용 방법

1. **로컬에서 실행**
   ```bash
   # 프로젝트 폴더로 이동
   cd CURSOR_portfolio
   
   # 간단한 HTTP 서버 실행 (Python 3)
   python -m http.server 8000
   
   # 또는 Node.js의 http-server 사용
   npx http-server
   ```

2. **브라우저에서 열기**
   - `index.html` 파일을 직접 브라우저에서 열어도 됩니다.
   - 또는 위의 방법으로 로컬 서버를 실행한 후 `http://localhost:8000` 접속

## 🎨 커스터마이징 가이드

### 색상 변경

`styles.css` 파일의 `:root` 변수를 수정하여 색상을 변경할 수 있습니다:

```css
:root {
    --primary-color: #6366f1;      /* 주 색상 */
    --secondary-color: #8b5cf6;    /* 보조 색상 */
    --text-dark: #1f2937;          /* 텍스트 어두운 색 */
    --text-light: #6b7280;         /* 텍스트 밝은 색 */
    /* ... */
}
```

### 프로젝트 정보 수정

`index.html` 파일에서 프로젝트 카드 섹션을 찾아 내용을 수정하세요:

```html
<div class="project-card">
    <div class="project-content">
        <h3 class="project-title">프로젝트 제목</h3>
        <p class="project-description">프로젝트 설명</p>
        <!-- ... -->
    </div>
</div>
```

### 연락처 정보 수정

`index.html` 파일의 Contact 섹션에서 연락처 정보를 수정하세요:

```html
<div class="contact-item">
    <strong>이메일</strong>
    <p>your.email@example.com</p>
</div>
```

### 폼 제출 기능 추가

현재 폼은 클라이언트 사이드에서만 동작합니다. 실제로 이메일을 보내려면:

1. **서버 사이드 스크립트 추가** (PHP, Node.js 등)
2. **이메일 서비스 API 연동** (EmailJS, Formspree 등)
3. **백엔드 API 연동**

예시 (EmailJS 사용):
```javascript
// script.js에 추가
emailjs.sendForm('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', contactForm)
    .then(() => {
        alert('메시지가 성공적으로 전송되었습니다!');
    });
```

## 📱 반응형 브레이크포인트

- **모바일**: 480px 이하
- **태블릿**: 768px 이하
- **데스크톱**: 768px 이상

## 🌐 브라우저 호환성

- Chrome (최신 버전)
- Firefox (최신 버전)
- Safari (최신 버전)
- Edge (최신 버전)

## 📝 라이선스

이 프로젝트는 자유롭게 사용하고 수정할 수 있습니다.

## 🤝 기여

버그 리포트나 기능 제안은 언제든 환영합니다!

## 📧 문의

프로젝트에 대한 질문이나 제안이 있으시면 이슈를 등록해주세요.

---

**Made with ❤️ using HTML, CSS, and JavaScript**

