# 첫 작업 실행

설치가 끝났다면 작은 작업부터 실행합니다.

## 테스트용 폴더 만들기

```bash
mkdir joon-ai-first-test
cd joon-ai-first-test
```

Windows PowerShell:

```powershell
mkdir joon-ai-first-test
cd joon-ai-first-test
```

## Codex CLI에서 요청하기

```bash
codex
```

요청문:

```text
이 폴더에 초보자용 README.md를 만들어 주세요.
내용은 이 폴더의 목적, 오늘 배운 것, 다음에 해볼 작업 3가지로 구성해 주세요.
파일을 만들기 전에 어떤 파일을 만들지 먼저 알려주세요.
```

## Claude Code CLI에서 요청하기

```bash
claude
```

요청문:

```text
이 폴더에 초보자용 README.md를 만들어 주세요.
내용은 이 폴더의 목적, 오늘 배운 것, 다음에 해볼 작업 3가지로 구성해 주세요.
파일을 만들기 전에 어떤 파일을 만들지 먼저 알려주세요.
```

## 성공 기준

- CLI가 정상 실행됩니다.
- 현재 폴더를 인식합니다.
- README.md를 만들기 전에 계획을 설명합니다.
- 파일 생성 후 내용을 확인할 수 있습니다.
