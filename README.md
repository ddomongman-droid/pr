# AI 실무 전문가 · 개인 브랜딩 모바일 랜딩 페이지

AI 활용이 막막한 직장인을 위한 개인 브랜딩 모바일 랜딩 페이지입니다.  
HTML, CSS, JS 단일 파일로 구성되어 별도 설치 없이 바로 실행할 수 있습니다.

---

## 실행 방법

`index.html` 파일을 브라우저에서 열면 바로 확인할 수 있습니다.

```
index.html 더블 클릭 → 기본 브라우저에서 열림
```

모바일 화면으로 보려면 브라우저 개발자 도구(F12) → 기기 아이콘(Toggle device toolbar)을 클릭하세요.

---

## 페이지 구성

| 섹션 | 내용 |
|---|---|
| Hero | 프로필 아바타, 이름, 한 줄 소개, 키워드 배지 |
| Overview | AI 활용 철학 소개 |
| Content Cards | 3가지 주제 카드 |
| CTA | 커피챗 신청 버튼 |
| Footer | 카피라이트 |

### 콘텐츠 주제

1. **AI 워크 스마트** — 실전 AI 활용법 & 성공 사례
2. **AI 동료 만들기** — No-code/Low-code 업무 자동화
3. **AI로 데이터 인사이트 발견** — 데이터 분석 & 시각화

---

## 커스텀 방법

### 이름 변경

`index.html`에서 `<!-- 이름 변경: 여기 -->` 주석이 붙은 3곳을 수정합니다.

```html
<!-- 변경 전 -->
<title>AI 실무 전문가 · 홍길동</title>
<h1>안녕하세요,<br /><span>홍길동</span>입니다.</h1>
<p>© 2026 <span>홍길동</span></p>

<!-- 변경 후: 홍길동 → 실제 이름 -->
```

### 커피챗 링크 변경

`index.html`에서 `<!-- 커피챗 링크 변경: ... -->` 주석 아래의 `href` 값을 수정합니다.

```html
<a href="https://forms.gle/32TtHAKp8gC2YmSYA" ...>
  커피챗 신청하기
</a>
```

### 컬러 테마 변경

`index.html` 상단 `:root` CSS 변수에서 `--primary` 값만 바꾸면 전체 색상이 변경됩니다.

```css
:root {
  --primary: #7C3AED;        /* 메인 퍼플 → 원하는 색으로 교체 */
  --primary-light: #A78BFA;
  --primary-lighter: #EDE9FE;
  --primary-dark: #5B21B6;
}
```

---

## 기술 스택

- HTML5
- CSS3 (CSS Variables, Flexbox, Grid, Keyframe Animation)
- Vanilla JavaScript (IntersectionObserver)
- Google Fonts — Noto Sans KR

## 파일 구조

```
pr/
└── index.html   # 모든 HTML, CSS, JS가 포함된 단일 파일
└── README.md
```
