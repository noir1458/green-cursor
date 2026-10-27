---
{
  "name": "Green Cursor",
  "description": "불투명한 검정 배경·선명한 녹색·굵은 고정폭 제목·직각 경계의 터미널 디자인 시스템. 버전 0.1.0. 기본 테마는 dark-colors다.",
  "colors": {
    "background": "#f1f8f1",
    "surface": "#ffffff",
    "surface-raised": "#e0eddf",
    "text": "#112e1b",
    "muted": "#405e48",
    "line": "#b6cbb6",
    "control-border": "#58745e",
    "accent": "#216b35",
    "accent-soft": "#daeddf",
    "on-accent": "#ffffff",
    "focus": "#124d23",
    "danger": "#a12d22",
    "success": "#216b35",
    "terminal-text": "#174c26",
    "code-background": "#e0eddf",
    "code-text": "#12381e"
  },
  "typography": {
    "display": {
      "fontFamily": "SFMono-Regular, Consolas, Liberation Mono, Menlo, monospace",
      "fontSize": "88px",
      "fontWeight": 700,
      "lineHeight": 1.05,
      "letterSpacing": "-0.07em"
    },
    "h1": {
      "fontFamily": "SFMono-Regular, Consolas, Liberation Mono, Menlo, monospace",
      "fontSize": "48px",
      "fontWeight": 700,
      "lineHeight": 1.3,
      "letterSpacing": "-0.05em"
    },
    "h2": {
      "fontFamily": "Arial, Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif",
      "fontSize": "30px",
      "fontWeight": 700,
      "lineHeight": 1.45,
      "letterSpacing": "-0.035em"
    },
    "body": {
      "fontFamily": "Arial, Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif",
      "fontSize": "18px",
      "fontWeight": 400,
      "lineHeight": 1.85,
      "letterSpacing": "-0.015em"
    },
    "small": {
      "fontFamily": "Arial, Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif",
      "fontSize": "14px",
      "fontWeight": 400,
      "lineHeight": 1.7,
      "letterSpacing": "0em"
    },
    "mono": {
      "fontFamily": "SFMono-Regular, Consolas, Liberation Mono, Menlo, monospace",
      "fontSize": "14px",
      "fontWeight": 400,
      "lineHeight": 1.7,
      "letterSpacing": "0em"
    }
  },
  "spacing": {
    "xs": "4px",
    "sm": "8px",
    "md": "12px",
    "lg": "16px",
    "xl": "24px",
    "2xl": "32px",
    "3xl": "48px",
    "4xl": "64px",
    "5xl": "96px"
  },
  "rounded": {
    "none": "0px"
  }
}
---

## Overview

Green Cursor는 검정 배경과 녹색 강조, 굵은 고정폭 제목과 직각 경계로 구성한 CLI 계열 디자인 시스템이다. 스타일 ID는 `green-cursor`, 버전은 `0.1.0`이다. 기본 테마는 어두운 테마다. 문서·웹 UI·카드뉴스에서 같은 팔레트와 상태 문법을 사용한다.

## Colors

상단 JSON 형식 YAML front matter는 밝은 대체 테마의 값이다. 기본 화면은 아래 dark-colors를 사용한다. background는 전체 바탕, surface와 surface-raised는 구분된 불투명 표면, text는 본문, muted는 보조 설명이다. accent는 주요 행동과 선택 상태, on-accent는 녹색 채움 위의 글자다.

terminal-text는 터미널 예시의 녹색 글자다. 긴 본문은 밝은 text를 사용하고, 강조와 분류는 녹색으로 구분한다. 오류는 danger와 설명 문구, 완료는 success와 결과 안내를 함께 제공한다. line은 장식 구분선, control-border는 조작 요소의 경계다.

```json dark-colors
{
  "background": "#080c09",
  "surface": "#0e1711",
  "surface-raised": "#142119",
  "text": "#dcebe0",
  "muted": "#9ab5a1",
  "line": "#2b4332",
  "control-border": "#65816d",
  "accent": "#72ff8d",
  "accent-soft": "#152f1c",
  "on-accent": "#071109",
  "focus": "#9effae",
  "danger": "#ffb39b",
  "success": "#72ff8d",
  "terminal-text": "#9affac",
  "code-background": "#0b140e",
  "code-text": "#cdeed4"
}
```

## Typography

영문 전시 제목은 88px 고정폭 700, 페이지 제목은 48px 고정폭 700을 기본으로 한다. 한글 제목·본문·입력은 시스템 고딕을 사용한다. 본문은 18px, 행간 1.85, 보조 글자는 14px를 기본으로 한다. 한글을 억지로 영문 고정폭 글자에 맞추지 않는다.

외부 폰트 요청 없이 SFMono-Regular·Consolas·Liberation Mono·시스템 고딕을 사용한다. 운영체제에 따라 서체가 달라질 수 있다. 700px 이하에서 전시 제목은 52px, 페이지 제목은 34px로 줄이고 본문 18px를 유지한다.

## Layout

전체 콘텐츠는 최대 1200px, 읽기 열은 최대 720px다. 바깥 여백은 데스크톱 40px, 모바일 20px다. 간격은 4·8·12·16·24·32·48·64·96px를 사용한다. 소개는 두 열, 목록은 번호·분류·제목·설명, 본문은 읽기 열과 목차로 구성한다. 모바일은 한 열로 재배치한다.

코드와 넓은 표만 영역 안에서 가로 스크롤한다. 글자·초점·긴 링크가 페이지 전체를 밀어내지 않는지 확인한다.

## Surfaces & Shapes

모든 기본 표면은 불투명하다. 모서리는 0px, 경계는 1px를 기본으로 한다. 흐림·배경 필터·글자 발광·스캔라인·비처럼 떨어지는 문자 효과는 포함하지 않는다. 커서 모양은 단단한 사각형으로 표현한다. 움직임 없이도 터미널의 인상을 유지한다.

## Components

- 버튼: 주요 행동은 녹색 채움과 짙은 글자, 보조 행동은 어두운 표면과 분명한 경계로 구성한다. 최소 높이 44px를 확보한다.
- 링크: 본문 링크는 밑줄, 제목 링크는 제목 전체를 하나의 영역으로 제공한다.
- 입력: 고딕 16px 이상, 라벨과 도움말을 가까이 둔다. 오류는 문구와 테두리로 표시하고 입력으로 초점을 이동한다.
- 상태: `[선택됨]`, `[완료]`처럼 라벨을 함께 표시한다. 색만으로 상태를 설명하지 않는다.
- 초점: 3px focus 외곽선과 4px 간격을 사용한다. 선택된 채움과 키보드 초점을 구분한다.
- 터미널: 디자인 항목만 탐색하는 브라우저 데모다. help·palette·type·layout·docs·clear만 처리한다. 서버 명령을 실행하지 않는다.
- 테마: 어두운 테마가 기본이다. 밝은 대체 테마를 선택할 수 있으며 현재 브라우저에 저장한다.

## Do's and Don'ts

Do: 녹색은 제목·강조·상태에 사용하고 긴 본문은 밝은 글자로 유지한다. 고정폭 라벨과 분명한 경계를 반복한다. 한글·영문·숫자·긴 코드와 모바일을 확인한다.

Don't: 글자에 번지는 그림자를 추가하지 않는다. 정보 뒤로 움직이는 문자나 촘촘한 무늬를 넣지 않는다. 모든 설명을 작고 어두운 녹색으로 표시하지 않는다. 가짜 활동 기록이나 보안 화면을 장식으로 넣지 않는다.

## Medium adaptations

문서·블로그는 guides/blog.md, 웹 UI는 guides/webapp.md, 카드뉴스는 guides/carousel.md를 읽는다. 읽기 너비·글자 크기·정보량은 각 매체에 맞춰 조정한다.

## Example content

README·문서·폼·이미지는 색상·타이포그래피·레이아웃·컴포넌트·상태만 설명한다. 작업 대화·개인 배경·관심사를 예시에 반영하지 않는다. 문서 원본은 examples/green-cursor/docs.json이다.

## Format

DESIGN.md는 JSON 형식 YAML front matter와 설명을 함께 관리한다. dark-colors는 이 저장소의 테마 확장이다. 생성된 CSS를 직접 수정하지 않고 원본에서 다시 내보낸다.
