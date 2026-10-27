# Green Cursor

검정 배경·선명한 녹색·굵은 고정폭 제목·직각 경계로 구성한 **터미널 디자인 시스템**입니다. 불투명한 표면 위에서 글자와 조작 상태를 분명하게 구분합니다.

`green-cursor` · **v0.1.0** · 정적 HTML / CSS / JavaScript

![Green Cursor — 검정과 녹색의 터미널 디자인](previews/green-cursor/v0.1.0/first-look.jpg)

[전체 소개](previews/green-cursor/v0.1.0/overview-desktop.jpg) · [모바일](previews/green-cursor/v0.1.0/overview-mobile.jpg) · [디자인 문서](previews/green-cursor/v0.1.0/documents-desktop.jpg) · [컴포넌트](previews/green-cursor/v0.1.0/components-desktop.jpg) · [카드뉴스](previews/green-cursor/v0.1.0/carousel-desktop.jpg) · [밝은 대체 테마](previews/green-cursor/v0.1.0/documents-light.jpg)

## 디자인 기준

| 요소 | 기본값과 규칙 |
| --- | --- |
| 기본 테마 | 어두운 테마 |
| 배경 / 표면 | `#080C09` / `#0E1711`, 불투명 색상 |
| 본문 / 보조 글자 | `#DCEBE0` / `#9AB5A1` |
| 녹색 강조 | `#72FF8D`, 제목·주요 행동·선택 상태 |
| 서체 | 영문 제목·라벨은 고정폭, 한글 문단은 시스템 고딕 |
| 글자 | 전시 88px · 페이지 제목 48px · 절 제목 30px · 본문 18px |
| 본문 행간 / 읽기 열 | 1.85 / 최대 720px |
| 전체 너비 / 바깥 여백 | 1200px / 데스크톱 40px · 모바일 20px |
| 간격 | 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96px |
| 형태 | 직각 모서리 · 1px 경계 · 사각 커서 |
| 표면 효과 | 불투명 표면, 글자 발광·흐림·배경 애니메이션 없음 |

긴 문단은 밝은 본문색으로, 제목·분류·선택은 녹색으로 구분합니다. 상태에는 색과 라벨을 함께 사용합니다. 키보드 초점은 별도의 외곽선으로 표시합니다.

정확한 값과 사용 규칙은 [DESIGN.md](styles/green-cursor/DESIGN.md)에 있습니다. 상단 토큰은 밝은 대체 테마, `dark-colors`는 기본 어두운 테마입니다. 외부 폰트를 불러오지 않으며 운영체제에 따라 글자 모양이 달라질 수 있습니다.

## 화면과 구성 요소

예시는 색상·타이포그래피·레이아웃·컴포넌트·상태를 설명합니다.

| 화면 | 확인할 내용 |
| --- | --- |
| [스타일 소개](examples/green-cursor/index.html) | 팔레트·서체·경계·디자인 탐색용 터미널 |
| [디자인 문서 목록](examples/green-cursor/documents.html) | 검색·분류·빈 결과·목록 위계 |
| [색상 문서](examples/green-cursor/article.html) | 배경·본문·강조·상태의 역할 |
| [글자 문서](examples/green-cursor/article-type.html) | 고정폭 제목·고딕 본문·읽기 너비 |
| [구조 문서](examples/green-cursor/article-layout.html) | 직각 경계·간격·초점·반응형 배치 |
| [컴포넌트](examples/green-cursor/components.html) | 버튼·입력·선택·오류·완료 |
| [카드뉴스](examples/green-cursor/carousel.html) | 디자인 원칙 3장과 편집 가능한 SVG |

터미널은 `help`, `palette`, `type`, `layout`, `docs`, `clear`로 디자인 항목을 탐색하는 브라우저 데모입니다. 실제 시스템 명령을 실행하지 않습니다.

폼은 컴포넌트 이름·분류·표시 범위·상태 라벨의 조작을 보여줍니다. 입력값과 테마 선택은 현재 브라우저에 저장합니다.

![Green Cursor — 디자인 문서 본문](previews/green-cursor/v0.1.0/article-desktop.jpg)

## 실행과 수정

저장소에서 다음 명령을 실행하고 `http://localhost:8080`을 엽니다.

```sh
python3 -m http.server 8080 --directory examples/green-cursor
```

DESIGN.md와 공통 UI 원본을 수정한 뒤 생성 파일을 갱신합니다.

```sh
node scripts/export.mjs green-cursor
python3 scripts/build-pages.py
npm run check
npm test
```

내보내기·검증에는 Node.js 20 이상, 페이지 생성에는 Python 3를 사용합니다. 화면 실행에는 외부 패키지가 필요하지 않습니다.

## 파일 안내

| 경로 | 내용 |
| --- | --- |
| [DESIGN.md](styles/green-cursor/DESIGN.md) | 디자인 값과 사용 이유의 원본 |
| [components.css](styles/green-cursor/components.css) | 재사용 가능한 UI와 상태 스타일 |
| [docs.json](examples/green-cursor/docs.json) | 디자인 문서 콘텐츠 |
| `examples/green-cursor/assets/site.css` | 예시 화면 배치 |
| `examples/green-cursor/downloads/` | DESIGN.md와 어두운 팔레트 SVG |
| `previews/green-cursor/v0.1.0/` | 실제 화면 캡처 |
| [guides](guides/) | 문서·웹 UI·카드뉴스 적용 기준 |
| [catalog.json](catalog.json) | 스타일 ID·버전·경로 |

[AGENTS.md](AGENTS.md)의 수정 순서와 [CONTRIBUTING.md](CONTRIBUTING.md)의 스타일 관리 기준을 따릅니다. [검증 기록](VERIFICATION.md)과 [변경 기록](CHANGELOG.md)을 함께 관리합니다.
