# 🤖 AI 뉴스 리포트 대시보드

인공지능 분야의 최신 뉴스를 한눈에 보고, 관심 주제로 맞춤 리포트를 생성하는 대시보드 웹앱입니다.  
HTML · CSS · JavaScript만으로 제작되어 별도 서버나 설치 없이 바로 실행됩니다.

🔗 **Live Demo**: `https://<your-github-username>.github.io/ai-news-report`

---

## 주요 기능

### 1. AI 리포트 생성기
- 관심 주제를 직접 입력하거나 추천 칩(LLM 동향 · 로보틱스 · AI 규제 등)을 클릭
- **리포트 생성** 버튼을 누르면 아래 4가지 요소가 담긴 카드가 자동 생성됩니다
  - **제목** — 입력 주제 기반 리포트 제목
  - **핵심 요약** — 해당 분야 핵심 동향 요약문
  - **주요 키워드** — 관련 핵심 키워드 5개
  - **인사이트 3가지** — 분야별 심층 시사점
- 생성된 리포트는 `localStorage`에 자동 저장되며 새로고침 후에도 유지됩니다 (최대 10개)

### 2. 최신 뉴스 피드
- LLM · 비전 AI · 로보틱스 · 정책/규제 · 비즈니스 · AI 안전 분야 카드형 뉴스
- 카테고리 필터 버튼으로 원하는 분야만 필터링
- 키워드 실시간 검색 지원
- 카드 클릭 시 상세 내용 모달 팝업

### 3. 오늘의 AI 타임라인
- 시간순 주요 AI 뉴스 이벤트 정리

### 4. 대시보드 통계
- 총 기사 수 · LLM 뉴스 수 · 화제 기사 · 평균 중요도 지표 카드

---

## 실행 방법

### 방법 1 — 파일 직접 열기 (로컬)
```bash
# 저장소 클론
git clone https://github.com/<your-github-username>/ai-news-report.git

# 폴더 이동 후 index.html 파일을 브라우저로 열기
cd ai-news-report
# Windows: start index.html
# Mac:     open index.html
```
> 별도 서버 설치 없이 `index.html` 파일을 더블클릭하면 바로 실행됩니다.

### 방법 2 — GitHub Pages 배포
1. 이 저장소를 GitHub에 Push합니다.
2. GitHub 저장소 → **Settings** → **Pages** 메뉴로 이동합니다.
3. **Branch** 를 `main` , 폴더를 `/ (root)` 로 설정하고 **Save** 를 클릭합니다.
4. 잠시 후 `https://<your-github-username>.github.io/ai-news-report` 에서 접속 가능합니다.

### 방법 3 — VS Code Live Server
```bash
# VS Code에서 index.html 열기 후
# 우클릭 → "Open with Live Server" 클릭
```

---

## 기술 스택

| 항목 | 내용 |
|------|------|
| 언어 | HTML5 · CSS3 · Vanilla JavaScript |
| 스타일 | CSS Variables, Grid, Flexbox |
| 저장소 | localStorage (브라우저 내장) |
| 외부 의존성 | 없음 (CDN 불필요) |
| 지원 브라우저 | Chrome · Firefox · Safari · Edge 최신 버전 |

---

## 폴더 구조

```
ai-news-report/
├── index.html   # 전체 앱 (HTML + CSS + JS 단일 파일)
└── README.md    # 실행 방법 및 기능 설명
```

---

## 스크린샷

> 배포 후 스크린샷을 이곳에 추가하세요.

---

## 라이선스

MIT License
