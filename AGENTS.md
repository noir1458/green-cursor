# Green Cursor

catalog.json과 styles/green-cursor/DESIGN.md를 먼저 읽는다. Green Cursor 0.1.0의 기본 테마는 dark다.

- 정확한 값은 DESIGN.md, 공통 UI는 styles/green-cursor/components.css가 원본이다.
- 예시 배치는 examples/green-cursor/assets/site.css, 페이지는 scripts/build-pages.py, 문서 내용은 examples/green-cursor/docs.json에서 수정한다.
- node scripts/export.mjs green-cursor와 python3 scripts/build-pages.py로 생성 파일을 갱신한다.
- 모든 표면은 불투명하게 유지한다. 흐림·글자 발광·스캔라인·배경 애니메이션을 추가하지 않는다.
- 한글 본문 18px와 충분한 대비를 유지한다. 영문 제목과 라벨에는 고정폭 서체를 사용한다.
- README·문서·폼·카드뉴스·미리보기에는 디자인 관련 내용만 넣는다. 작업 대화·개인 배경·관심사를 반영하지 않는다.
- 완료 전 npm run check와 npm test를 실행한다. 모바일·초점·오류·테마·터미널 데모를 확인한다.
- 새 스타일은 별도 ID의 draft로 추가하고 기존 스타일을 덮어쓰지 않는다.
