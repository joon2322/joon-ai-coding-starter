# 환경 확인 체크리스트

설치 전에 먼저 현재 PC 상태를 확인합니다.

## AI 에이전트에게 요청할 말

```text
제 PC에 AI 코딩 CLI를 설치하기 전에 환경을 확인해 주세요.
운영체제, CPU 종류, 터미널, Git, Node.js, npm, Homebrew 또는 winget 사용 가능 여부를 확인하고 결과를 표가 아니라 짧은 목록으로 정리해 주세요.
아직 설치는 하지 말고, 어떤 설치 경로가 가장 적합한지만 추천해 주세요.
```

## 확인할 항목

- 운영체제: macOS, Windows, Linux, WSL
- CPU: Apple Silicon, Intel, x64, arm64
- 터미널: Terminal, PowerShell, Windows Terminal, WSL shell
- Git 설치 여부
- Node.js 설치 여부
- npm 설치 여부
- 패키지 매니저: Homebrew, winget, apt 등
- 관리자 권한 문제
- 회사 또는 학교 PC의 보안 제한 여부

## 확인 명령 예시

Mac 또는 Linux/WSL:

```bash
uname -a
git --version
node --version
npm --version
```

Windows PowerShell:

```powershell
$PSVersionTable
git --version
node --version
npm --version
winget --version
```

명령이 실패해도 괜찮습니다. 실패 결과를 그대로 AI 에이전트에게 보여주면 됩니다.
