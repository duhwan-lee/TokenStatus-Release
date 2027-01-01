# TokenStatus — Release

Claude · GPT(Codex) · Gemini · Antigravity의 **잔여 사용량**을 macOS 메뉴바에 표시하는 앱의 배포 빌드.

<p align="center">
  <img src="docs/screenshot.png" alt="TokenStatus 메뉴바 스크린샷" width="380">
</p>

## 다운로드

최신 빌드는 **[Releases](https://github.com/duhwan-lee/TokenStatus-Release/releases/latest)** 에서 받으세요 (Apple Silicon).

| 버전 | 파일 |
|---|---|
| 0.2.20 (최신, 공증) | [TokenStatus-0.2.20.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.20/TokenStatus-0.2.20.dmg) |
| 0.2.19 (공증) | [TokenStatus-0.2.19.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.19/TokenStatus-0.2.19.dmg) |
| 0.2.18 (공증) | [TokenStatus-0.2.18.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.18/TokenStatus-0.2.18.dmg) |
| 0.2.17 (공증) | [TokenStatus-0.2.17.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.17/TokenStatus-0.2.17.dmg) |
| 0.2.16 (공증) | [TokenStatus-0.2.16.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.16/TokenStatus-0.2.16.dmg) |
| 0.2.15 (공증) | [TokenStatus-0.2.15.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.15/TokenStatus-0.2.15.dmg) |
| 0.2.14 (공증) | [TokenStatus-0.2.14.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.14/TokenStatus-0.2.14.dmg) |
| 0.2.13 (공증) | [TokenStatus-0.2.13.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.13/TokenStatus-0.2.13.dmg) |
| 0.2.12 (공증) | [TokenStatus-0.2.12.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.12/TokenStatus-0.2.12.dmg) |
| 0.2.11 (공증) | [TokenStatus-0.2.11.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.11/TokenStatus-0.2.11.dmg) |
| 0.2.10 (공증) | [TokenStatus-0.2.10.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.10/TokenStatus-0.2.10.dmg) |
| 0.2.9 (공증) | [TokenStatus-0.2.9.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.9/TokenStatus-0.2.9.dmg) |
| 0.2.8 (공증) | [TokenStatus-0.2.8.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.8/TokenStatus-0.2.8.dmg) |
| 0.2.7 (공증) | [TokenStatus-0.2.7.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.7/TokenStatus-0.2.7.dmg) |
| 0.2.6 (공증) | [TokenStatus-0.2.6.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.6/TokenStatus-0.2.6.dmg) |
| 0.2.5 (공증) | [TokenStatus-0.2.5.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.5/TokenStatus-0.2.5.dmg) |
| 0.2.4 (공증) | [TokenStatus-0.2.4.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.4/TokenStatus-0.2.4.dmg) |
| 0.2.3 (공증) | [TokenStatus-0.2.3.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.3/TokenStatus-0.2.3.dmg) |
| 0.2.2 (공증) | [TokenStatus-0.2.2.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.2/TokenStatus-0.2.2.dmg) |
| 0.2.1 | [TokenStatus-0.2.1.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.1/TokenStatus-0.2.1.dmg) |
| 0.2.0 | [TokenStatus-0.2.0.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.2.0/TokenStatus-0.2.0.dmg) |
| 0.1.0 | [TokenStatus-0.1.0.dmg](https://github.com/duhwan-lee/TokenStatus-Release/releases/download/v0.1.0/TokenStatus-0.1.0.dmg) |

> DMG는 레포에 직접 두지 않고 Release asset으로만 관리합니다.

## 설치

1. 최신 DMG를 열고 `TokenStatus.app` 을 `Applications` 로 드래그.
2. **더블클릭으로 실행** — 0.2.2부터 Apple 공증(notarized)이 적용되어 별도 우회 없이 바로 열립니다.
3. 메뉴바 우측 상단에 사용량이 표시됩니다.

> 0.2.1 이하는 미공증이라 첫 실행 시 `xattr -dr com.apple.quarantine /Applications/TokenStatus.app` 우회가 필요합니다.

## 동작 전제 (각자 본인 계정 기준, 안 된 항목은 N/A)

- **Claude** : Claude Code 로그인 (첫 키체인 팝업에서 "항상 허용"). 기준은 **Claude Code CLI 로그인**이라 Claude 데스크톱 앱 계정과 다를 수 있습니다 — 카드에 표시된 계정을 확인하고, 다르면 "계정 변경"으로 맞추세요.
- **GPT** : Codex CLI(`codex`) 설치 + 로그인 (앱이 `codex app-server`로 라이브 조회)
- **Gemini** (앱 한도) : 드롭다운 Gemini 카드에서 "Google 로그인" 1회 (앱 안 로그인 창). Chrome/Safari 쿠키는 읽지 않으며, 세션은 앱 전용 키체인 항목에만 저장됩니다.
- **Antigravity** : 드롭다운에서 "Antigravity 로그인" 1회 (브라우저 동의). `agy` 설치 불필요 — 앱이 자체 로그인.

> 0.2.9까지의 "Gemini" 표시는 실제로 Antigravity 한도였습니다. 0.2.10부터 Gemini 앱 한도(G)와 Antigravity 한도(A)를 따로 보여줍니다.

## Claude 계정 여러 개 (0.2.16부터)

1. Claude 카드에서 **"계정 추가"** 를 누르고, 브라우저에서 추가할 계정으로 로그인합니다. 브라우저가 이미 다른 계정으로 로그인되어 있으면 먼저 계정을 바꾸세요.
2. 계정별 사용량이 한 카드에 나란히 나오고, 메뉴바에도 계정마다 표시됩니다. 카드의 글자(`C…`)를 누르면 최대 2자로 바꿀 수 있습니다.

> 추가한 계정은 따로 보관되어 터미널의 Claude Code 로그인은 바뀌지 않습니다. 계정 옆 ⋯의 "계정 빼기"를 누르면 그 로그인도 함께 지웁니다. Claude 데스크톱 앱에 저장된 로그인은 읽지 않습니다.

## 세션 막대 (0.2.15부터, 기본 꺼짐)

Claude · GPT(Codex) · Gemini(0.2.17부터) **데스크톱 앱**의 세션 상태를 항상 위에 떠 있는 막대로 보여줍니다. `답변 대기 / 진행 중 / 처리 완료` 수가 보이고, 숫자를 누르면 카드가, 카드를 누르면 해당 세션이 열립니다.

1. 드롭다운에서 **"세션 막대"** 를 켭니다.
2. Claude, GPT, Gemini 중 볼 앱에서 **"연결"** 을 누릅니다.
   - **Claude**: `~/.claude/settings.json`에 상태를 기록하는 훅을 추가합니다. 대화 내용은 저장하지 않으며, "연결 해제"를 누르면 추가한 것만 지웁니다.
   - **GPT**: ChatGPT 앱이 남기는 Codex 작업 기록(`~/.codex`)을 읽기만 합니다. Codex 설정은 바꾸지 않습니다.
   - **Gemini**: Gemini 앱이 남기는 기록을 읽고, 대화 제목과 상태는 Gemini 카드의 Google 로그인으로 받습니다. 제목은 저장하지 않고 대화 내용은 읽지 않습니다. 앱 안의 Antigravity 작업도 함께 나오며, 이 카드를 누르면 Gemini 앱만 앞으로 나옵니다.

막대에 마우스를 올리면 톱니 버튼이 나옵니다(0.2.18부터). 여기서 모양(기본 / 짧게 / 숫자만 / 세로), 크기, 색과 Claude의 버튼 질문을 `답변 대기`에 두는 기간을 고릅니다.

Claude 앱을 여러 개 띄워 쓰면(0.2.16부터) 앱별로 구분해 해당 앱에서 세션을 엽니다. 처음 한 번 뜨는 "TokenStatus가 Claude를 제어하도록 허용" 창에서 허용해 주세요.

> 터미널에서 실행한 Claude Code, Codex, Gemini CLI, `agy`와 일반 ChatGPT 대화, 웹이나 휴대폰에서 한 Gemini 대화는 표시하지 않습니다.

## 카드 접기 (0.2.17부터)

드롭다운에서 카드 이름을 누르면 한 줄로 접히고 남은 %만 보입니다. 접어도 수집과 메뉴바 표시는 그대로입니다.

## 요구 사항

- macOS 14+ / Apple Silicon (arm64)
- 데이터는 각 제공자 공식 API로만 전송되며 제3자로 보내지 않습니다.
