# 일러스트 아틀리에 (illustration-atelier) · 운영자 전용

텀블벅 [소년찬가] 창작 일러스트 앤솔로지(https://tumblbug.com/childhymn1010) 13인 작가의 화풍·컬러·구도·조명과 **원화 갤러리**를 한곳에 모은 김경환 님 전용 도감입니다.

`https://whdhrdus07-beep.github.io/illustration-atelier/`

## 🔒 운영자 모드 + 서버 PIN 게이트 (2026-12-29 보안 전환)

- 사이트를 열면 방문자 화면에는 패밀리 바 · `🔄 동기화` · `💬 피드백` 버튼과 `🔒 운영자 전용 아카이브입니다` 잠금 안내만 보입니다.
- **운영자 모드**(`?owner=1`, `#owner`, `hwani_owner_mode=1`, 🔄 동기화 운영자 PIN 인증, `Ctrl/Cmd+Shift+P`, 패밀리 바 라벨 5번 클릭)는 화면만 여는 스위치예요. **데이터는 서버 PIN 검증을 통과해야만 받아요.**
- `data/vault.json` 과 `assets/artists/**` · `assets/project/**`(제3자 작가 작품 · 개인 열람용)는 공개 저장소에서 제거했어요(`.gitignore` · git 히스토리에는 남아 있음 — 아래 참고).
- 대신 운영자 모드에서 `atelier-sync` 의 `action=private_data&key=illustration_vault&pin=<PIN>` 을 호출해, PIN 이 맞을 때만 비공개 Drive 폴더의 `illustration_vault.json` (vault JSON + 작품 86장의 base64 `mediaData`)을 받아 화면을 채워요.
  - PIN 은 🔄 동기화 창에서 한 번 인증하면 `localStorage` `atelier.syncPin` 에 저장돼요. PIN 이 없거나 틀리면 잠금 화면에 `🔐 서버 PIN 인증이 필요해요` 안내가 뜨고 데이터는 아무것도 받지 않아요.
  - `fetch("data/vault.json")` 같은 정적 폴백은 없어요(파일 자체가 404).
- `hwaniowner` 이벤트와 `html.hwani-owner` 클래스 변화로 잠금 안내와 아틀리에 화면이 새로고침 없이 즉시 전환됩니다. 상단 `🔒 운영자 모드 끄기` 또는 `🔓 운영자 모드` 배지로 끕니다.
- 이전 `data/vault.enc.json` 암호문은 저장소에서 제거했고 로컬 `.tmp/vault.enc.json.bak`에만 남겨 두었습니다.

## 탭
1. **참여 일러스트레이터 도감** — 13인 카드. 작가명, 계열 배지, 화풍 한 줄, 대표 컬러 팔레트(클릭 복사), 키워드 태그, 선·채색·구도·조명, 대표작, 무기 해석, **원화 갤러리(썸네일 → 클릭 시 라이트박스, ←/→ 이동, 원본 게시물 링크)**, `📥 수집 정보`(플랫폼별 접근 결과·프로필 소개·저작권 표시), AI 프롬프트 복사, 즐겨찾기, 작가별 메모.
2. **화풍·컬러·구도 분석** — 프로젝트 요약, **〈소년찬가〉 프로젝트 썸네일(대표 커버) + 앤솔로지 미리보기 사진**, 화풍 계열 4분류, 컬러 톤 분포, 구도·시점 패턴, 조명 패턴, 13인 비교 매트릭스, 경환 님 취향 접점, 배워 둘 레퍼런스 포인트 체크리스트, 함께한 사람들.
3. **내 레퍼런스 서랍** — 작가·화풍·링크·태그·메모를 직접 추가·수정·삭제. 검색 지원.

## 원화 수집 (2026-12-18 갱신)

- 총 **78장**
  - 2026-12-17: 작가별 텀블벅 참여작가 페이지 2장 + 각 작가의 X 게시물(짜잔은 포스타입 1장 추가) = 65장
  - 2026-12-18: 텀블벅 프로젝트 페이지(https://tumblbug.com/childhymn1010)의 참여 작가 섹션에서 작가별 **프로필 그림** 1장 = 13장
  - 대표 커버 1장과 앤솔로지 미리보기 7장(표지 목업·펼친 면·로고·작가 썸네일 그리드·내지 미리보기·상세 사양·선물 구성)은 분석 탭 맨 위에 넣었습니다.
- 프로젝트 페이지의 작가별 수록 페이지 2장은 이미 카드에 있던 참여작가 페이지와 같은 그림이라(픽셀 차이 0.2~0.8) 중복으로 보고 넣지 않았습니다. 판단은 `.tmp/build_project_images.py`가 지각 서명으로 자동으로 합니다.
- 원본은 `refs/artists/{작가슬러그}/`, `refs/artists/{작가슬러그}/project/`, `refs/project/`(WebP, 최대 폭 760px)에 있고 **`.gitignore` 대상**입니다. 사이트가 읽는 사본은 `assets/`(로컬 전용 · gitignore)와 `data/vault.json`(로컬 전용 · gitignore)이었고, 2026-12-29 부터는 둘 다 공개 저장소에서 빠져 비공개 Drive `illustration_vault.json` 으로만 내려와요(로컬 파일은 그대로 남아 있어요).
- 수집 메타데이터(작가·이미지 목록·출처 URL·설명)는 `data/artists_collected.json`(평문, gitignore)과 `data/vault.json`(평문, gitignore)에 있습니다. 분석 탭의 프로젝트 이미지 8장은 `assets/project/…` 경로를 가리키고, 런타임에 `mediaData` 의 data URL 로 바뀌어 표시됩니다.
- 접근 결과는 카드의 `📥 수집 정보`에 그대로 적었습니다. 예: 쪼모이 X 계정은 게시물 3개·그림 0이라 텀블벅 2점만, 깨갱 인스타그램은 페이지 없음, 3O·진호 인스타그램은 게시물 0.

## 저작권

- 원화 저작권은 각 작가에게 있습니다. 이 페이지는 **개인 열람용**이고, 이미지 재배포·2차 사용은 하지 않습니다.
- 김틸린·깨갱은 프로필에 `AI 학습 금지 / 무단 복제·편집 금지`를 명시하고 있습니다. 해당 작가 이미지는 AI 학습·생성에 쓰지 마세요.

## 구조
- `index.html` — 방문자 잠금 안내 + 운영자 모드 게이트 + 카드/분석/서랍 UI. vault 는 `atelier-sync` `private_data(key=illustration_vault)` 에서 서버 PIN 통과 시에만 fetch.
- `data/vault.json` · `assets/` — 로컬 전용(gitignore, 공개 저장소에 없음). 비공개 Drive 업로드본 `illustration_vault.json` 으로 서빙.
- `refs/`, `data/artists_collected.json`, `.tmp/` — 작업용 원본·평문 빌드 소스, gitignore.
- 즐겨찾기·메모·서랍 저장 키: `ia.fav.v1`, `ia.memo.v1`, `ia.drawer.v1`, `ia.learn.v1`, 테마 `ia.theme`, 운영자 모드 `hwani_owner_mode`. 상단 🔄 동기화(`atelier-sync.gs`, `site_key: "illustration-atelier"`).
- ⚠️ 2026-12-29 이전 커밋의 git 히스토리에는 예전 `data/vault.json`·`assets/**` 가 남아 있어요(강제 푸시·히스토리 재작성은 하지 않음). 저장소를 Private 으로 바꾸거나 히스토리를 정리하면 완전히 가려져요.

## 출처
- 작가 이름·SNS·소개 문구·무기 해석: 텀블벅 프로젝트 페이지의 작가 소개 카드와 각 작가의 공개 프로필(2026-12-18 확인). 프로젝트 수치(3,158,000원·263%·121명·12-18 23:59 마감)도 같은 날 확인.
- 선·채색·구도·조명·팔레트 서술: 모은 원화를 보고 쓴 감상. 작가의 공식 설명과 다를 수 있음.
