# 문제 해결

## 먼저 할 일

오류 메시지를 요약하지 말고 그대로 복사해서 AI 에이전트에게 보여주세요.

```text
아래 오류를 보고 원인을 추정해 주세요.
제 운영체제와 설치 방식에 맞춰 가장 가능성 높은 해결 방법부터 한 단계씩 안내해 주세요.
아직 삭제나 초기화 명령은 실행하지 말고 먼저 설명해 주세요.
```

## 자주 나는 문제

### command not found

설치는 됐지만 PATH가 반영되지 않았을 수 있습니다.

- 터미널을 닫고 다시 엽니다.
- 설치 위치가 PATH에 들어있는지 확인합니다.
- AI 에이전트에게 `which codex`, `which claude`, Windows에서는 `where.exe codex`, `where.exe claude` 결과를 보여줍니다.

Claude Code native installer가 성공했는데 `claude` 명령을 찾지 못하면 먼저 아래를 확인합니다.

```bash
export PATH="$HOME/.local/bin:$PATH"
claude --version
```

이 명령으로 해결되면 AI 에이전트에게 사용하는 shell 설정 파일에 PATH를 영구 반영해 달라고 요청하세요.

### Node.js 또는 npm 없음

npm 설치 방식을 쓰려면 Node.js와 npm이 필요합니다.

하지만 Codex CLI와 Claude Code는 공식 standalone 설치 경로도 제공하므로, 초보자는 standalone 설치가 더 단순할 수 있습니다.

### 권한 오류

`EACCES`, `permission denied`, 관리자 권한 오류가 나오면 바로 강제 설치하지 마세요.

먼저 AI 에이전트에게 오류와 운영체제를 보여주고, 권한을 바꾸는 방식이 적절한지 확인합니다.

### 회사/학교 PC 제한

보안 정책 때문에 설치 스크립트, 실행 파일, 로그인, 네트워크 접속이 막힐 수 있습니다.

이 경우 개인 PC, WSL, 별도 개발 환경, 웹/데스크탑앱 중심 사용을 검토합니다.
