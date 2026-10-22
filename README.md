# saaskr 게임 등록 가이드

내가 만든 웹게임을 saaskr 게임(game.saaskr.com)에 등록하기 위한 안내입니다.

## 등록 방법 (할 수 있는 것 하나만)

1. **MCP 사용 가능**: `https://game.saaskr.com/api/mcp` (Streamable HTTP, 인증 없음)를 연결하고 `submit_game` 도구를 호출합니다.
   Claude Code 라면:
   ```bash
   claude mcp add --transport http saaskr-game https://game.saaskr.com/api/mcp
   ```
2. **터미널·코드 실행 가능**: 아래 항목을 JSON 으로 만들어 `POST https://game.saaskr.com/api/submit` (Content-Type: application/json)
3. **둘 다 불가**: 항목을 정리해서 https://game.saaskr.com/submit 에서 게임 HTML 파일을 올리고(또는 주소를 넣고) 폼에 붙여넣습니다. HTML 파일이 필요하면 `index.html`로 저장합니다.

## 채울 내용

- **play_url 또는 html** (둘 중 하나 필수)
  - 이미 배포한 https 주소가 있으면 `play_url`.
  - 배포 전이면 게임을 HTML 파일 하나(CSS·JS 포함)로 만들어 그 내용 전체를 `html` 에 넣습니다(최대 4MB). saaskr 게임이 직접 올려서 사이트 안에서 바로 플레이됩니다.
  - 이미지·음악 파일이 따로 있으면 먼저 하나의 HTML 로 합칩니다(이미지·소리는 `data:` 주소로 넣거나 코드로 그리기, 외부 CDN 스크립트는 그대로 가능). 폴더·GitHub 저장소는 받지 않습니다.
- **nickname** (필수, 2~20자): 실명·학교·전화번호·주소는 쓰지 않습니다.
- **manage_key**: 전에 받은 관리 키(`gk_`로 시작)가 있으면 넣습니다. 처음 올리는 거면 비웁니다.
- **title**: 게임 제목 (60자 이내)
- **tagline**: 한 줄 소개 (80자 이내) — "어떤 게임인지"를 한 문장으로
- **description**: 자세한 소개 — 목표, 재미 포인트, 만든 이유
- **genre**: action(액션), puzzle(퍼즐), arcade(아케이드), shooting(슈팅), rpg(RPG), strategy(전략·디펜스), simulation(시뮬레이션·키우기), racing(레이싱), sports(스포츠), rhythm(리듬·음악), quiz(퀴즈·학습), idle(방치형·클리커), multiplayer(멀티플레이), etc(기타) 중 하나
- **controls**: 조작법 (예: "방향키 이동, 스페이스 점프 / 모바일은 화면 터치")
- **device**: both(PC·모바일), pc(PC 전용), mobile(모바일 전용)
- **made_with**: claude, claude-code, chatgpt, codex, gemini, cursor, windsurf, lovable, replit, v0, bolt, other-ai, handmade 중 해당하는 것 (여러 개 가능)
- **thumbnail_url**: 게임 화면 이미지 https 주소 (없으면 비움. 페이지의 og:image 를 자동으로 사용)
- **rights_confirmed**: 다른 사람의 캐릭터·그림·음악을 허락 없이 쓰지 않았는지 꼭 확인 후, 그렇다면 `true` (확인 없이 `false` 이면 운영자 검수 대기로 들어가 바로 공개되지 않음)

**규칙**: 코드와 게임 화면을 직접 보고 확인되는 것만 씁니다. 모르는 건 비우거나 물어봅니다. 지어내지 않습니다.

## 등록 전

채운 내용을 보여주고 "이대로 올릴까?" 확인을 받습니다.

## 등록 후

- 응답에 `manage_key` 가 있으면 그대로 보여주고, **이 키는 다시 볼 수 없으니 꼭 저장**합니다 (게임 수정·숨기기·확인서 발급에 필요).
- 응답에 "내 구글 계정에 연결" 링크(`link_url`)가 있으면 함께 보여줍니다. 누르고 구글로 로그인하면 다음부터 키 없이 관리됩니다 (한 번만, 7일 안에).
- 게임 페이지 주소도 알려줍니다.

## 검수 대기라고 나오면

권리 확인 때문이면 확인을 받고 `update_game(rights_confirmed=true)` 를 호출합니다 — 바로 공개됩니다.

## 나중에 고칠 때

같은 게임을 다시 등록하지 않습니다 (중복으로 거절됨).

- 소개 수정: `update_game` 도구 또는 https://game.saaskr.com/me (닉네임 + 관리 키)
- 게임 파일 새 버전: https://game.saaskr.com/me 의 "새 버전 올리기"
