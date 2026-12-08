# 헤더 편집기 D

Tesso 스토어프론트 헤더 편집기 프로토타입. 빌드 없는 단일 파일(`index.html`, HTML·CSS·JS 전부 포함) + `assets/`(히어로 이미지 2장).

- 라이브: https://noah-815.github.io/tesso-header-editor-d/
- 저장소: https://github.com/noah-815/tesso-header-editor-d (`main` 브랜치 루트가 GitHub Pages로 배포됨)
- **원본은 이 폴더(iCloud)의 `index.html`.** 저장소는 배포용 복사본이다. 수정은 항상 여기서 하고, 저장소로 복사해 배포한다.

## 배포

배포용 클론이 없으면 먼저 한 번 받는다 (GitHub 인증 필요: `gh auth login`).

```bash
git clone https://github.com/noah-815/tesso-header-editor-d.git ~/tesso-header-editor-d
```

배포 순서:

1. `cd ~/tesso-header-editor-d && git pull -q` — 다른 컴퓨터에서 배포한 내용을 먼저 받는다.
2. 이 폴더의 `index.html`(그리고 바뀌었다면 `assets/`)을 클론에 복사한다.
3. `git add -A && git commit -m "<무엇을 바꿨는지>" && git -c http.postBuffer=524288000 push -q origin main`
   - push가 끊기면 같은 명령으로 다시 시도한다.
4. 반영 확인: 이번 변경에만 있는 문자열(새 주석 등)이 라이브에 보일 때까지 기다린다. 보통 1분 안쪽이다.
   ```bash
   until curl -s "https://noah-815.github.io/tesso-header-editor-d/?t=$RANDOM" | grep -q "<고유 문자열>"; do sleep 10; done; echo live
   ```
5. 사용자에게는 강력 새로고침(⌘⇧R)을 안내한다. GitHub Pages는 페이지를 최대 10분 캐시한다.

배포 전에 `git diff --stat`으로 클론의 `index.html`이 원본과 다른지 확인한다. 클론 쪽이 더 최신이면(다른 컴퓨터에서 직접 고친 경우) 원본에 먼저 반영한다.

## 작업 방식

- 사용자는 한국어로 요청한다. 답도 한국어로, 짧게 한다.
- 수정 → 미리보기에서 확인 → 배포 순서. 사용자가 "수정하고 배포해"라고 하면 확인까지 마치고 배포한다.
- 로컬 미리보기: 이 폴더를 정적 서버로 띄운다(예: `python3 -m http.server 8175`). 띄울 때는 `.claude/launch.json`과 preview 도구를 쓴다.
- 앱 내장 브라우저 패널이 숨겨져 있으면 CSS 전환과 ResizeObserver가 멈춘다. 그때는 실제 Chrome에서 확인하거나 `getAnimations().forEach(a => a.finish())`로 끝 상태를 본다.
- 미리보기는 `scale()`로 축소된다. 1px 선은 일반 해상도 화면에서 사라질 수 있다. 검색창 선은 `--hair` 변수로 최소 1화면 픽셀을 보장한다(`basePane`).

## 코드 구조 (index.html)

- `ROLES`: 편집 패널의 컬러 항목. 각 항목은 `key`, 피그마 `token`, `label`/`labelBy`(헤더별 이름), `on`(헤더+페어별 PC·모바일 적용), `to`(실제로 칠해지는 내부 색 키)로 이뤄진다.
- `effColors()`가 역할 값을 내부 색 키로 펼치고, `tokenVars()`가 CSS 변수로 만든다.
- 헤더 유형은 `state.desk`(Set 01–14), 모바일 페어는 `state.set`(A, B, … N)이다. CSS는 `.frame[data-desk="08"]`, `.frame.m[data-pair="L"]` 식으로 나뉜다.
- 미리보기 상태: `setView('default' | 'menu' | 'search', { solid })`. `KEEP_MEDIA`는 호버해도 헤더 겹침 컬러를 유지하는 헤더(04·10·11–14), `KEEP_SCROLLED`는 스크롤 뒤에도 유지하는 헤더(04·10) 목록이다.
- 로고 depth(`#depthLogo`, 피그마 Builder 4307:210264): 밝은/어두운 로고 슬롯. `state.logoFiles.light|dark`(처음엔 `assets/logo/logo-light|dark.png`가 들어간 상태, 업로드하면 blob URL)이 `tokenVars()`에서 `--logo-bg`/`--logo-mask`(헤더 겹침 땐 `--logo-media-*`)로 바뀐다. 슬롯이 비면 헤더의 로고 자리는 비워 둔다(자리는 유지).
- 미리보기 화면 보기(`#viewSeg`, 피그마 4307:212652): 함께 · 데스크탑 · 모바일. `viewMode`에 따라 `fitStage()`가 보이는 화면만 맞춘다(1배율 1920×1080 · 390×844 이하). 토글은 항상 보인다(비교용 보기 토글 없음/있음 스위치는 삭제).
- 미리보기 배율(A~C 공통): 함께 보기에서는 데스크탑 1920×1080 · 모바일 390×844를 **하나의 배율 k**로 줄이고 늘린다. k = min((가용폭 − gap) / (1920 + 390), 가용높이 / 1080, 1). 한 화면만 볼 때는 그 화면 기준으로 같은 식.
- 상점 메뉴 표기 depth(`#depthUmenu`, 피그마 4412:293437 패널 · 4412:345353 메뉴): 설명 + 드롭다운(영문 - 첫 글자만 대문자(기본) · 모두 대문자 · 모두 소문자 · 국문). 아이콘은 `assets/umenu/`. 선택값 `umenu`가 미리보기 유틸리티 메뉴명(Search · Sign in · Bag (0) · Account · Menu · Close, `[data-ut]`)에 적용된다: 영문은 `.frame[data-umenu]`로 text-transform을 덮어쓰고(디자인별 대문자 스타일보다 우선), 국문은 검색 · 로그인 · 장바구니 (0) · 마이페이지 · 메뉴 · 닫기로 글자를 바꾼다. 아이콘과 한 요소에 있는 글자는 `<span data-ut>`로 감싼다. Account는 현재 헤더들에서 아이콘뿐이라 글자로 보이는 곳이 없다. 미리보기는 항상 로그인 전 헤더(Sign in)로 보여준다: 로그인 전/후 토글은 유저 결정으로 없앴다(`loggedIn`은 false 고정). 14S 모바일 하위 메뉴의 'Back'은 유저 결정으로 그대로 둔다.
- 첫 화면 메뉴 순서(피그마 4412:394018): 메뉴 · 로고 · 색상 · 사이즈 · 스크롤 · 상점 메뉴 표기 방식. 메뉴명은 '컬러'가 아니라 '색상'.
- 상점 메뉴 표기 변경 시: 글자가 바뀌는 `[data-ut]`(`utShows`로 이전/새 표기 비교) 중 지금 화면에 보이는 것(`utOnScreen`)을 색상 패널 하이라이트(`hlDraw`)로 1.2초 보여주고 페이드아웃(`utFlash`). 펼친 메뉴(드로어 · 모바일 메뉴 패널)에도 바뀌는 글자가 있으면 헤더 바에 글자가 있어도 전역 `setView('menu')`로 프리뷰를 메뉴 상태로 바꾸고(B안 토글 선택도 같이, A/C 공통, 되돌리지 않음) 0.5초 뒤 바 + 메뉴 안 글자를 함께 하이라이트. 이미 메뉴 상태면 바로 하이라이트. 보기 토글로 숨긴 화면은 계산에서 뺀다.
- 드롭다운 아래 헤더 유형별 안내 문구는 유저 결정으로 없앴다. `utProbe()`(기본 · 메뉴 · 검색을 잠깐씩 돌며 데스크톱/모바일 헤더 바 · 펼친 메뉴의 글자 상점 메뉴를 모음, 디자인별 캐시)는 하이라이트가 메뉴를 펼칠지 정하는 데만 쓴다.
- 스크롤 화면에서는 어떤 헤더 디자인이든 미리보기 우측 상단 '헤더 표시' 옵션(`#displayWrap`)을 숨긴다(index.html · scroll.html 공통).
- 스크롤 depth(`#depthScroll`, 피그마 4412:345859 패널 · 4412:345755 메뉴): 설명 + 드롭다운(아이콘 없음, 왼쪽 여백 13px), 상점 메뉴 표기와 같은 `.um-*` 스타일. `scrollMode`: 'reveal' '내릴 때 숨기고, 올릴 때 보이기'(기본) | 'fixed' '항상 보이기 (상단 고정)'. 옵션을 다른 값으로 바꾸면 보이는 프리뷰가 함께 자동 데모(맨 위 → 400px 아래 600ms → 400ms 정지 → 150px 위 400ms → 400ms 정지 → 맨 위, 모바일은 844/1080 비율)를 재생한다: `scrollDemoOn` 동안 실제 스크롤 로직이 유저 스크롤처럼 돈다. 같은 값 재선택 · 패널 열기 · prefers-reduced-motion이면 재생 안 함, 프리뷰 휠·터치·클릭·키 입력이나 옵션 재변경이면 즉시 취소(재변경은 새로 시작). reveal이면 미리보기를 손으로(휠·터치·키) 아래로 스크롤할 때 헤더가 위로 숨고(`.frame.is-hdr-away`, `translate` .2s), 위로 스크롤하면 다시 나온다. 에디터가 하는 스크롤(화면 자동 보기, B안 기본·스크롤)과 메뉴·검색이 열린 상태에서는 숨기지 않는다. 08·09 플로팅 헤더는 띄운 간격까지 같이 숨긴다.
- 로컬 미리보기 서버는 iCloud 폴더를 직접 못 읽는다: 스크래치패드로 rsync한 복사본을 띄운다.
- 수정은 고유 문자열 치환(일치 1회 확인)으로 하는 게 안전하다. 파일이 커서 비슷한 규칙이 많다.

## 피그마

헤더 디자인과 컬러 토큰 표: https://www.figma.com/design/soAfFmttvqUf6p2DYcMduE/-0_Current--00_Header?node-id=7777-203609

## 실행 취소 · 다시 실행 (top bar)
- `#undoBtn` / `#redoBtn` sit left of 취소 · 적용; ⌘Z / ⇧⌘Z (or ⌘Y) outside text fields.
- History is JSON snapshots of `HIST_KEYS` (desk, set, colors, logo, overlap, tone, logoFiles, logoOv), committed 400ms after `renderAll()`; page / preview view are not recorded.
- Switching to another header design resets the history: undo/redo only covers edits within the same header, never back to the previous design.
- Logo blob URLs are never revoked so undoing a delete restores the image.

## 편집 대상 표시 (colour picker open → boxes on the preview)
- `hlShow(key)` runs from `openPicker`, `hlHide()` from `closePicker`. Blue boxes sit in a fixed `.hl-layer` (z 40, under the picker).
- No hand-made mapping: `hlProbe` swaps `state.colors[key]` for a test colour, re-renders, and keeps the elements whose computed colours changed, then puts the colour back in the same frame (`.is-probing` turns transitions off).
- An inherited colour counts only on an element with its own text or an svg icon. Border and outline colours count only where a line is drawn. It probes again 450ms later, after the menu or search finishes opening, and boxes follow the elements every frame.

## A안 / B안 / C안 (top-bar switch `#planSwitch`, `colorPlan` 'tabs' | 'fixed' | 'list')
- 2026-12-08 순서 교체: 버튼은 A안 · 기본/스크롤('fixed', 기본값 — 스크립트 끝에서 이 버튼을 click()) → B안 · 탭('tabs') → C안. 아래와 코드 주석의 'A안 = 탭, B안 = 기본/스크롤'은 예전 이름이라 'tabs' = 지금 B안, 'fixed' = 지금 A안으로 읽을 것.
- Layout (all plans): editor panel 300px, stage padding 24px 20px, preview gap 16px.
- C안 · 목록: the original single list (헤더 겹침 group above 헤더).
- B안 · 기본/스크롤 ('fixed'): A안's tabs plus a scroll-locked preview (`body.plan-fixed .scroller {overflow:hidden}`, `body.fixed-open .frame {pointer-events:none}` only in 메뉴 · 검색 so hover / clicks can't close them (검색 keeps `.sf` clickable to clear / type the keyword; `clearForced` / `viewReleased` are no-ops in B); 기본 · 스크롤 stay interactive). `#scrollSeg` 기본 · 메뉴 · 검색 · 스크롤 (`FIXED_SV`) next to `#viewSeg` calls `setView(sv)`; shown only in the 색상 depth (leaving it resets the preview to 기본); `syncScrollSeg()` runs inside the global `setView`.
- B안's lock (no scroll, toggle-held menu · search) applies only in the 색상 depth (`fixedOn()`, CSS scoped to `[data-depth="depthColor"]`); other menus scroll and interact as usual. Entering / leaving 색상 resets the preview to 기본.
- B안 hides all preview tags: the state tags above the frames and the 메뉴 펼쳤을 때 뒤 화면 overlay tag (`body.plan-fixed :is(.ptag-row, .ptag-ov)`).
- B안 panel groups follow the toggle (`body[data-fixed-sv]`): 「메뉴 펼쳤을 때 뒤 화면」 (`.item-group.is-backdrop`) only in 메뉴 · 검색.
- B안 picker sync: opening a swatch stores `pickBase` (the toggle state before it). Menu · search items force their screen and the toggle follows (`setView` → `fixedSv`); bar items show in `pickBase`. Moving to another swatch keeps `pickBase` (`closePicker(true)`). Any close (Esc, outside, same swatch) returns preview + toggle to `pickBase`. Pressing the toggle with the picker open clears `pickBase` and closes it.
- B안 panel: no tab buttons (`body.plan-fixed #colorTabs` hidden). `fixedSv` (last toggle view) picks the tab via `fixedTab()`: 기본 on an overlapping page → 미디어 위 헤더, 메뉴 · 검색 · 스크롤 or no overlap → 일반 헤더 (Set 04 · 10 stay 미디어 위). In B, `autoShow` keeps the preview in `fixedSv` instead of jumping to the item's view (same view → the item's opts, e.g. 2depth / empty field), and `goToTagState` only matches the tone.
- 스크롤 view (all plans): `scrollY(scroller, dev)` scrolls to `PAGES[page].scrollAt` [image width, y]: past the intro section, with the header cutting across a product image / card so it reads as mid-scroll (Main 1500/1150, Shop 1400/700, 상품 상세 400/200 for D/M).
- A안 · 탭 (default): `#colorTabs` 일반 헤더 / 미디어 위 헤더 (Figma 4339:216012) plus a tab description. Driven by `body.has-ctabs` and `body[data-ctab]`.
  - Only for a header that can overlap (`DESKS[desk].overlap`); any other header shows the list as before.
  - The tab defaults to 미디어 위 헤더 when the page is shown overlapped, else 일반 헤더 (`syncColorTabs`, run from `syncDisplay` and on opening the depth).
  - A tab picked by hand holds until the design, page or overlap changes.

## 현재 헤더 상태 태그 (preview only, never in the storefront markup)
- Shown only while the 색상 depth is open (`body[data-depth="depthColor"]`) and only for a header that can overlap (`body.no-ptags` otherwise). Each pane gets `.ptag-row` (absolute, just above its frame) with a `.ptag` button. Inside the frame there is also `.ptag-ov` 「메뉴 펼쳤을 때 뒤 화면」 (bottom-right, `pointer-events: none`).
- State comes from what is drawn: `.hdr.on-media` → `mediaTone()` (어두운/밝은), else 일반 헤더. The overlay is on when a `.dim` / `.m-dim` matches `DIM_ON` (the same selectors as the preview CSS).
- Updates come from a MutationObserver on the frame and header classes, plus `renderAll`, `syncEditor`, `syncColorTabs` and `openDepth`. Each update is batched in a microtask, not rAF, so it still runs while the pane is hidden.
- Tag click → `goToTagState`: opens 색상 and sets the tab and `mediaSide`. In A안/B안 (tabs), a panel state that differs from the preview fades the tag (.6); there is no 「○○ 보기」 link.
- Set 04 · 10 keep their 미디어 위 look after scrolling (`KEEP_SCROLLED`), so their tag stays on 미디어 위 when scrolled.

## 프리뷰 페이지 (Figma 4347:223248 샘플 화면)
- The page select offers Main (`home-dark`, dark hero), Shop (`home-light`, light hero) and 상품 상세 (`sub`, no hero). The keys are kept because the tone and overlap logic uses `home-<tone>`.
- Each page is one full-page image per device in `assets/pages/{main,shop,pdp}-{d,m}.jpg`, exported from Figma at 1× and converted to JPEG 80. `.shot-d` / `.shot-m` are switched by `.frame.m`.

## Switching header design (all plans)
- Applying another design in the 다른 헤더 디자인 보기 dialog calls `resetColors()` (shared with 설정 초기화): every colour, blur and the logo colour go to the new design's defaults; edits on the previous design don't carry over.

## Header motion
- Header colour changes and the menu / search / dim fades share one timing (.2s ease), so the bar and the opened panel change colour together. Keep new header transitions on .2s.
- Highlight: a hit nested in another highlighted surface is dropped only if it also sits inside it on screen (`hlInside`), so the Set 01 / 05 · 06 dropdown (in the bar's markup, drawn below it) gets its own box.
- Highlight surface boxes (not text · icons) that touch or overlap in the same frame merge into one (bar + opened menu / search panel = one outline).
- B안 faded items: `visProbe()` switches the panes through 기본 · 스크롤 · 메뉴 · 검색 for one moment and probes every listed item (the highlight's colour-swap test + `hlDrawn`), giving `{ key: { view: [pane index] } }`, cached per design · page (~0.5s). `syncDim()` (end of `syncEditor`, `setView`, `setViewMode`, `closePicker`) fades (`.citem.is-off`, .5) items the current state draws on none of the shown panes. No 「○○에서 보여요」 hint (removed). 대비 경고 rows keep full opacity; the open picker's item is never faded.

## scroll.html (스크롤 옵션 A/B 비교용 별도 파일)
- index.html을 복사해 만든 파일. 열면 바로 스크롤 화면. 상단 바의 색상 A/B/C 토글은 숨기고(색상은 A안 · 탭) 그 자리에 `#scrollUiSwitch`(A안 · 드롭다운 / B안 · 섬네일)를 둔다. `body[data-scroll-ui]`로 전환. 미리보기 보기 토글(`#viewSeg`, 함께 · 데스크탑 · 모바일)은 유저 요청으로 숨겼다(항상 함께 보기).
- B안(`#scCards`, 라디오 그룹): 옵션 카드 비주얼은 피그마 10555:225216(item/dialog/panel/option) — 회색(#f6f7f9) 124px 컨테이너 하단 가운데에 작은 데스크톱 화면(168×102, 위 모서리 둥글게, 그림자 — 레이아웃만 피그마 참고). 화면 안: 헤더 바(로고 · 가운데 메뉴 · 아이콘 점), 와이어프레임 인트로(글자 · 버튼 없는 회색 블록), 섹션 제목 · 4열 상품 그리드 · 이미지 섹션(넓은 이미지 블록 하나), 아래 가운데 옵션명 12px. 선택: 1.5px #1a66ff 테두리 · 옵션명 SemiBold 검정 / 미선택: 옵션명 Regular #667080. 옵션 위아래 배치, 간격 32px. 호버(키보드 포커스)하면 섬네일 안 미니 페이지가 내려갔다 · 멈춤 · 조금 올라옴 · 멈춤 · 맨 위(2.6초 반복)로 스크롤하고, '내릴 때 숨기고…' 카드는 헤더가 숨었다 다시 나온다(CSS keyframes `scPage` / `scHdr`, reduced-motion이면 정지). 카드로 고르면 드롭다운과 같은 값이 바뀌지만, 오른쪽 프리뷰 자동 데모는 재생하지 않는다(유저 결정: 섬네일이 동작을 보여줌).
- index.html의 다른 변경은 이 파일에 자동으로 반영되지 않는다.

## shopmenu.html (상점 메뉴 표기 데모용 별도 파일)
- index.html을 복사해 만든 파일. 열면 바로 상점 메뉴 표기 화면. 나머지는 index.html과 같다(index.html 변경은 자동 반영 안 됨).

