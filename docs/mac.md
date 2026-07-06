# Mac 설치 가이드

Mac에서는 먼저 터미널과 기본 도구 상태를 확인합니다.

## 1. 환경 확인

```bash
sw_vers
uname -m
git --version
node --version
npm --version
brew --version
```

`node`, `npm`, `brew`가 없을 수 있습니다. 없으면 AI 에이전트에게 결과를 보여주고 다음 단계를 정하게 하세요.

## 2. Codex CLI 설치

공식 Codex CLI 문서 기준 설치 방법입니다.

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

대안:

```bash
npm install -g @openai/codex
```

Homebrew를 쓰는 경우:

```bash
brew install --cask codex
```

설치 확인:

```bash
codex --version
codex
```

## 3. Claude Code CLI 설치

공식 Claude Code 문서 기준 권장 설치 방법입니다.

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

## 4. 막히면

오류 메시지를 줄이지 말고 그대로 AI 에이전트에게 전달하세요.

```text
아래 오류를 기준으로 원인을 먼저 설명하고, 제 Mac 환경에 맞는 해결 순서를 한 단계씩 안내해 주세요.
```
