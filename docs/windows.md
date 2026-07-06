# Windows 설치 가이드

Windows에서는 PowerShell 또는 Windows Terminal을 기준으로 시작합니다.

## 1. 환경 확인

PowerShell에서 실행합니다.

```powershell
$PSVersionTable
systeminfo
git --version
node --version
npm --version
winget --version
```

명령이 실패하면 그 결과를 AI 에이전트에게 그대로 보여주세요.

## 2. Codex CLI 설치

공식 Codex CLI 문서 기준 Windows 설치 방법입니다.

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

대안:

```powershell
npm install -g @openai/codex
```

설치 확인:

```powershell
codex --version
codex
```

## 3. Claude Code CLI 설치

공식 Claude Code 문서 기준 Windows PowerShell 설치 방법입니다.

```powershell
irm https://claude.ai/install.ps1 | iex
```

Windows CMD를 쓰는 경우:

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

대안:

```powershell
npm install -g @anthropic-ai/claude-code
```

설치 확인:

```powershell
claude --version
claude
```

## 4. Windows에서 자주 막히는 부분

- PowerShell 실행 정책
- 관리자 권한
- PATH 반영 지연
- Node.js 또는 npm 미설치
- 회사/학교 PC의 보안 정책

설치 후 명령을 찾지 못하면 터미널을 닫고 다시 열어보세요.
