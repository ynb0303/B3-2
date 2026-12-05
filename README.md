# Git 커밋·PR 초안 생성기

Git 변경 내용을 OpenAI API에 보내고, 변경 요약과 커밋 제목 또는 PR 초안을 터미널에 출력하는 Python 프로그램입니다. 초안을 읽어 본 다음 필요한 부분을 고쳐 사용합니다.

## 설치

Python 3.10 이상, Git, OpenAI API 키가 필요합니다. 추가 Python 패키지는 설치할 필요가 없습니다.

```bash
git clone https://github.com/ynb0303/B3-2.git
cd B3-2
python --version
git --version
```

## API 키 설정

OpenAI API 키를 발급한 뒤, 프로그램을 실행할 터미널에서 환경변수를 지정합니다. 아래 값은 자리표시자입니다. Bash에서는 입력 내역에 키가 남지 않도록 첫 번째 방법을 사용할 수 있습니다.

```bash
read -rsp 'OpenAI API key: ' AI_API_KEY
export AI_API_KEY
printf '\n'
```

PowerShell에서는 다음과 같이 지정합니다.

```powershell
$env:AI_API_KEY = "YOUR_KEY"
```

## 실행

저장소 루트에서 기존 파일을 수정하거나 새 파일을 `git add`한 후 실행합니다. `python` 명령이 없는 환경에서는 `python3`를 사용합니다.

```bash
python main.py commit --safe-mode
python main.py pr --context "처음 사용하는 사람을 위해 실행 예시를 추가했습니다."
python main.py pr --model gpt-4.1-mini --temperature 0.3 --max-tokens 1000
python main.py --help
```

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `--model` | `gpt-4.1-mini` | Chat Completions에서 JSON 모드와 temperature를 지원하는 모델 |
| `--temperature` | `0.2` | 표현의 다양성. 0~2 범위 |
| `--max-tokens` | `800` | 응답 토큰 상한. API의 `max_completion_tokens`로 전달 |
| `--context` | 제공되지 않음 | 코드만 보고 알기 어려운 변경 이유나 요구사항 |
| `--safe-mode` | 켜짐 | 마스킹 및 길이 제한. `--no-safe-mode`로 끌 수 있음 |

`git status`에서 변경 파일을 확인하고 `git diff --cached`와 `git diff`로 스테이징된 변경과 작업 폴더 변경을 각각 읽습니다. 아직 스테이징하지 않은 새 파일은 이름만 수집합니다. 출력은 현재 작업 중인 변경을 설명하므로, 여러 커밋으로 이미 완료한 브랜치 전체의 PR을 작성할 때는 실제 GitHub 변경 목록과 대조해야 합니다.

## 출력 예시

아래는 README에 실행 예시를 추가한 상황을 가정해 작성한 예시입니다.

```text
[INFO] Git status 수집 완료 (1개 파일)
[INFO] Git diff 수집 완료 (9줄, 구분 헤더 포함)
[INFO] AI API 요청 중 (호출 횟수: 1)

--- 변경 요약 ---
README에 실행 예시를 추가했습니다.

--- Commit Message ---
docs: README에 실행 예시 추가

[완료] 변경 내용과 대조한 뒤 사용해 주세요.
```

```text
--- 변경 요약 ---
README에 실행 예시를 추가했습니다.

--- PR Title ---
docs: 커밋·PR 생성 명령 예시 추가

--- PR Body ---
## Why
- 처음 이용하는 사람이 실행 명령을 쉽게 찾을 수 있도록 합니다.

## What
- README에 commit과 pr 명령 예시를 추가했습니다.

## How to Test
- README의 명령을 실행해 커밋 제목과 PR 초안이 표시되는지 확인합니다.

[완료] 변경 내용과 대조한 뒤 사용해 주세요.
```

변경이 없는 경우 `[INFO] 변경 사항이 없습니다.`가 표시됩니다. 키가 없으면 `AI_API_KEY 환경변수가 설정되지 않았습니다.`가 표시됩니다.

## 검토와 비용

- 안전 모드는 이메일, 일부 토큰 접두어, 비밀번호·키·토큰 등의 대입 패턴을 가립니다. 파일 목록은 최대 4,000자, diff는 최대 200줄 및 12,000자까지 전송합니다. 전송 전에 Git diff와 `--context`를 직접 확인하고 민감한 변경은 실행 대상에서 빼 주세요. 패턴에 맞지 않는 정보가 남을 수 있습니다.
- 초안 생성 시 한 번만 요청합니다. 변경이 없거나 키가 없으면 요청 횟수는 0회입니다. 사용량은 입력과 출력 토큰에 따라 달라지므로 작은 변경 단위로 실행하세요.
- 커밋 제목은 프롬프트에서 50자 이내를 권장하고 프로그램에서 최대 72자로 줄입니다. PR 제목 상한은 80자입니다. PR 본문의 섹션과 불릿은 Python이 출력하며, 빈 섹션은 “확인 필요”로 표시합니다.
- 출력한 제목과 본문을 실제 변경 내용과 대조하세요. 특히 테스트 절차와 테스트를 실제로 수행한 결과를 구분해 작성하세요.

## PR 작업 흐름

`git switch -c docs/readme-example`로 브랜치를 만들고 파일을 수정합니다. 커밋하기 전에 `commit`과 `pr`을 각각 실행해 두 초안을 확보합니다. 제목을 검토해 직접 커밋하고 브랜치를 push한 뒤, GitHub에서 PR을 열고 검토한 내용을 붙여 넣습니다.

[발표 대본](PRESENTATION.md) · [미션 체크리스트](CHECKLIST.md) · [OpenAI Chat Completions API 문서](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)
