# Linux/WSL 설치 가이드

Linux 또는 Windows WSL 환경에서는 배포판과 권한 상태를 먼저 확인합니다.

## 1. 환경 확인

```bash
cat /etc/os-release
uname -m
git --version
node --version
npm --version
```

WSL인지 확인하려면:

```bash
uname -a
```

출력에 `microsoft` 또는 `WSL`이 보이면 WSL 환경입니다.

## 2. Codex CLI 설치

공식 Codex CLI 문서 기준 Mac/Linux 설치 방법입니다.

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

대안:

```bash
npm install -g @openai/codex
```

설치 확인:

```bash
codex --version
codex
```

## 3. Claude Code CLI 설치

공식 Claude Code 문서 기준 macOS, Linux, WSL 설치 방법입니다.

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

대안:

```bash
npm install -g @anthropic-ai/claude-code
```

설치 확인:

```bash
claude --version
claude
```

설치가 성공했는데 `claude` 명령을 찾지 못하면 `~/.local/bin`이 PATH에 없을 수 있습니다.

```bash
export PATH="$HOME/.local/bin:$PATH"
claude --version
```

## 4. 권한 오류가 날 때

`EACCES`, `permission denied`가 나오면 바로 `sudo npm install -g`로 밀어붙이지 말고 AI 에이전트에게 오류를 보여주세요.

권한 문제는 Node.js 설치 방식, npm global 경로, WSL 권한 상태에 따라 해결 방법이 달라집니다.
