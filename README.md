# Joon AI Coding Starter

처음 AI 코딩 도구를 쓰는 사람이 이 링크 하나로 시작할 수 있게 만든 공개 스타터입니다.

목표는 명령어를 외우게 하는 것이 아니라, 데스크탑앱의 AI 에이전트가 사용자의 PC 환경을 먼저 확인하고 그 환경에 맞는 네이티브 CLI 도구를 안전하게 세팅하도록 돕는 것입니다.

## 먼저 이렇게 시작하세요

CLI, 터미널, Node.js, Git을 잘 모른다면 바로 설치 명령어를 따라 하지 마세요.

먼저 ChatGPT 또는 Claude 데스크탑앱을 열고 아래 문장을 그대로 붙여넣으세요.

```text
이 GitHub 레포의 README와 docs/ 폴더를 기준으로 제 PC 환경을 먼저 확인해 주세요.
운영체제, CPU 종류, 터미널 사용 가능 여부, Git 설치 여부, Node.js 설치 여부, 패키지 매니저, 관리자 권한 문제를 확인한 다음 제 환경에 맞는 AI 코딩 CLI 도구 설치 순서를 안내해 주세요.
한 번에 많이 진행하지 말고, 각 단계가 끝날 때마다 성공 여부를 확인해 주세요.
가능하면 Codex CLI와 Claude Code CLI 중 제 환경에 맞는 도구부터 세팅해 주세요.
```

## 이 레포가 도와주는 것

- 내 PC 환경 확인하기
- Mac, Windows, Linux/WSL에 맞는 설치 흐름 고르기
- Codex CLI 설치하기
- Claude Code CLI 설치하기
- 설치 후 첫 테스트 작업 실행하기
- 막혔을 때 AI 에이전트에게 오류를 전달하는 방법 익히기

## 추천 진행 순서

1. [환경 확인 체크리스트](docs/environment-check.md)를 먼저 진행합니다.
2. 운영체제에 맞는 문서를 엽니다.
   - [Mac 설치 가이드](docs/mac.md)
   - [Windows 설치 가이드](docs/windows.md)
   - [Linux/WSL 설치 가이드](docs/linux-wsl.md)
3. [첫 작업 실행](docs/first-task.md)을 따라 합니다.
4. 막히면 [문제 해결](docs/troubleshooting.md)을 확인합니다.

## AI 에이전트용 입구

데스크탑앱, Codex, Claude Code, ai-ws 같은 에이전트는 아래 문서부터 읽으면 됩니다.

- [AGENTS.md](AGENTS.md)
- [.ai-ws/HANDOFF.md](.ai-ws/HANDOFF.md)
- [.ai-ws/STATUS.md](.ai-ws/STATUS.md)

## 공식 설치 문서 기준

이 레포의 설치 안내는 아래 공식 문서를 기준으로 작성했습니다.

- Codex CLI: https://github.com/openai/codex
- Claude Code: https://docs.anthropic.com/en/docs/claude-code/overview
- Claude Code advanced setup: https://docs.anthropic.com/en/docs/claude-code/setup

공식 문서는 바뀔 수 있습니다. 설치가 실패하면 에이전트에게 위 공식 링크를 다시 확인하게 하세요.

## 레포 운영 원칙

이 레포는 "처음 시작하는 입구"입니다.

프롬프트 모음, 업무 자동화 예제, 웹앱 템플릿, iOS 템플릿처럼 목적이 다른 자료가 커지면 별도 레포로 분리합니다. 이 레포는 계속 초보자가 처음 들어오는 관문으로 유지합니다.
