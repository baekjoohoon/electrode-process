# 이어받기 프롬프트 (제1회 해커톤: 랜딩톤 · 전극 공정 페이지)

> 이 파일을 읽은 세션은 **아래 사실을 먼저 재검증**하고 이어서 작업한다. 2026-12-01 기준으로 확인한 값이다.

## 0. 마감

- 제출 마감: **2026-12-04 24:00 KST** (3일 남음) · 결과 12/5 공개, 12/6 발표
- **마감까지 폼 수정·철회 가능** → 이미 제출된 상태이고, 남은 건 "개선 또는 그대로 두기"

## 1. 현재 제출 상태 (검증 완료)

| 항목 | 값 |
|---|---|
| 제목 | `건조에서 갈린다` (8/120자) |
| 설명 | 659자 — 페이지 디자인 중심 (공정 해설 없음). 전문은 `docs/submission.md` |
| 저장소 | `https://github.com/baekjoohoon/electrode-process` |
| 데모 URL | `https://electrode-process.baekjoohoon.workers.dev` |
| 이미지 5장 | `01-hero.jpg` · `02-mixing.jpg` · `03-coating.jpg` · `04-drying.jpg` · `05-calendering.jpg` (1번이 커버=히어로로 확인됨) |
| 영상 | 53초 · 1440×900 · 무음 · 7.6MB — **초당 1프레임 캡처라 6배속 타임랩스** |
| 편집 폼 | `hackathon.parallax.kr/rounds/cmw91br1o0009pj5gyr5e85pp/submit` (로그인 세션 있음) |
| 공개 페이지 | `hackathon.parallax.kr/rounds/cmw91br1o0009pj5gyr5e85pp/submissions/cmwvjkrdl001a10lbxrkjkuyg` |

**먼저 확인할 것**: 라이브가 200이고 86KB대인지, `/v2`가 404인지, 편집 폼의 제목·설명 길이가 위와 같은지, 공개 페이지에 새 문장이 뜨는지. (사용자는 캐시 때문에 옛 문장을 볼 수 있다 → Ctrl+Shift+R 안내)

## 2. 산출물 (로컬)

- 작업 폴더: `C:/AI_Agent/제1회 해커톤 랜딩톤`
- 페이지: `public/index.html` (단일 파일, 2,133줄, 외부 라이브러리 0)
- 자산: `docs/electrode-demo.mp4`, `docs/screenshots/*.png|jpg`
- 문서: `docs/submission.md`(폼 값·검증 기록), `README.md`(구현 설명·라이선스)
- 초안(서빙 안 됨): `docs/v2-draft.html`, `docs/mocks/` · 참고 캡처: `docs/refs/`(gitignore, 외부 사이트)
- 배포: `npx wrangler deploy -c wrangler.jsonc` (Worker `electrode-process`, `assets.directory: public`)
- 로컬 서버: `node tools/serve.mjs "C:/AI_Agent/제1회 해커톤 랜딩톤" 8899` → `http://127.0.0.1:8899/public/index.html`

## 3. 페이지 구조 (2,133줄 단일 파일)

- 섹션: `#hero` → `#stage-mixing` → `#stage-coating` → `#stage-drying` → `#stage-calendering` → `#stage-summary`
- 히어로: 압력 스위치 `#sw-atm`(101 kPa) / `#sw-vac`(6 kPa), 큰 비율 `#h-ratio`(5.66× ↔ 2.19×), 상태문 `#h-state`
- 슬라이더: `#m-rpm`(30~180) `#c-gap`(8~28) `#c-spd`(6~54) `#d-temp`(60~150) `#d-press`(5~101) `#k-gap`(58~105)
- 건조 챔버 버튼: `#dp-atm` / `#dp-vac130` (외 1개), 믹싱 리셋 `#m-reset`
- 엔진 상수(실측): 믹싱 84×84 유체 + 입자 20,000(모바일 12,000) / 코팅 160×44 / 건조 140×84 / 압연 입자 288 / 히어로 캔버스 입자 8,000
- 디버그 훅: `__bat.probe()` `__bat.layout()` `__bat.overflow()` `__bat.externalLinks()` `__bat.freeze(bool)` `__bat.bench(n)` `__bat.errors`
  (⚠️ `sim()` · `textRects()` · `setScene()` 은 **없다** — 이전 버전에만 있었다)

## 4. 도구 사용법 (이 환경에서 실제로 되는 것)

- 브라우저: `ego-browser nodejs < script.mjs` (heredoc 아님, 파일 리다이렉트). 매 호출 새 프로세스 → 매번 새 `.mjs` 작성. 끝에 `await page.close()` 필수(페이지 예산 초과 방지).
- **캡처 함정**: `page.screenshot`·`Page.captureScreenshot(fromSurface:true)`는 창이 화면에 없으면 15초 타임아웃. **Ego 브라우저를 재시작하면 정상화**된다(이전에 두 번 복구됨). `fromSurface:false`는 "성공"하지만 **같은 프레임만 반환**(MD5 동일)하니 쓰지 말 것. 프레임이 정지했는지 확인하려면 `probe().t`가 실시간으로 증가하는지 본다(백그라운드면 0.04배속).
- **이미지 판정(내 눈 대용)**: `judge(state, questions, images=[경로])` / `judge_batch`. 반드시 ① 1400px 이하 **JPEG로 축소**해 전달(2MB PNG는 전송이 끊김) ② `bool`/`choice` 구조화 질문 + criteria ③ 파일명을 중립화한 **블라인드** ④ 알면서 거짓인 함정 질문 1개. 이 방식으로 wide/tall·원형·적색·제목·커버 순서를 맞게 판독했다(오탐도 있으니 단정 금지).
- **미학 판단 금지**: 나에게 눈은 없다. "예쁘다/멋있다"는 말을 하지 말고, 측정값(겹침 0·넘침 0·오류 0·간격 px·폰트 px)과 센서의 구조화 답변만 보고한다.
- 파일 수정은 `edit`/`write`, 커밋은 `git -c user.name=baekjoohoon -c user.email=baekjoohoon@gmail.com commit`.

## 5. 남은 선택지 (우선순위)

1. **영상 재촬영(선택)** — 현재 6배속 타임랩스다. Ego를 재시작해 실시간 캡처가 되면 20~24초 실시간본으로 교체하는 게 가장 값어치 있다. 안 되면 사용자가 직접 녹화한 파일을 받아 인코딩(`ffmpeg -i in -c:v libx264 -pix_fmt yuv420p -crf 20 -movflags +faststart out.mp4`) 후 폼에 교체 업로드.
2. 모바일 스크린샷 추가는 **불가**(이미지 5/5 사용 중). 바꾸려면 1장 삭제 후 업로드 — 폼의 각 이미지에 × 버튼과 ←/→ 순서 버튼이 있다.
3. 12/5 공개 후: 온라인 투표(최대 100점)는 로그인 방문자 투표 — 링크 공유 외에 할 일 없음.
4. 그 외에는 **손대지 않는 것이 기본**. 사용자가 명시적으로 요청할 때만 수정한다.

## 6. 지켜야 할 규칙

- **한 장**: 다른 주소로 넘어가는 페이지 금지(초과 1장당 −1점). `/v2`가 404인 상태를 유지하고, `public/`에 새 HTML을 두지 말 것.
- **저작권**: 외부 자료는 라이선스 확인 + 출처 표기. 현재 외부 자원 0, Pretendard OFL 1.1 자체 호스팅(`LICENSE-Pretendard.txt`).
- **무단 변경 금지**: 폼 저장은 즉시 공개 페이지에 반영된다. 큰 변경(제목·설명·미디어 교체)은 사용자 확인 후.
- 사용자 선호: 한국어, 짧고 근거 중심, 과장·변명 없음. "참고"는 하되 **베끼지 말 것**(사용자가 명시적으로 지적한 사항).

## 7. 실패 기록 (반복 금지)

1. 프레임 루프에서 미정의 변수(`dt`)·TDZ(`primeLeft`)로 페이지가 첫 프레임부터 죽은 적 있음 → 루프 첫 줄 `requestAnimationFrame` 재등록 + 본문 `try/catch`.
2. **글자를 데이터 그림 위에 얹어** "겹친다"는 지적을 받음 → 글자 영역과 그림 영역을 분리하고 간격을 px로 검증.
3. 비전 모델의 "8/10" 같은 점수를 근거로 쓴 적 있음 → 판정은 구조화 질문으로만, 미학은 사용자 몫.
4. "안전 기준선 먼저 제출" 제안은 사용자가 거부("둘 다 쓰레기") → 제출은 완성본으로만.
5. 참고 페이지(FDE톤)의 서명(거대 슬로건·마퀴·웜뉴트럴)을 그대로 옮겨 "너무 유사하다" 지적 → 최종본은 쿨 블루블랙+구리, 마퀴 없음, 최대 요소를 실시간 측정값으로 바꿔 해소.

## 8. 시작 절차 (새 세션이 할 일)

1. 이 파일과 `docs/submission.md`를 읽는다.
2. 라이브·`/v2`·git 상태·폼 값을 위 표와 대조한다(다르면 사용자에게 보고).
3. 사용자에게 **"현재 제출 완료 상태이고, 남은 것은 영상 재촬영(선택)과 대기"** 임을 한 줄로 알린다.
4. 지시가 있으면 그 범위만 수정 → 검증(오류 0·넘침 0·겹침 검사·`probe().t` 실시간) → 배포 → 푸시 → 폼 재저장 → 공개 페이지에서 재확인.
