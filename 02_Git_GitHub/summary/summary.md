# Git·GitHub 기초 및 협업

## Day 2 Git·GitHub 기초 및 버전 관리

### 오늘 배운 내용

- 파일을 수정할 때마다 사본을 만들면 어떤 부분을 왜 바꿨는지 파악하기 어렵다. Git으로 변경 이력을 남기면 두 버전을 비교하고 필요한 시점의 내용을 복원할 수 있다.
- Git은 내 컴퓨터에서 파일의 변경 이력을 관리하는 도구이고, GitHub는 원격 저장소에 그 이력을 올려 다른 사람과 공유하고 협업할 수 있는 서비스다.
- AI 실험에서는 학습률과 같은 설정을 바꿀 때 코드와 실험 결과를 커밋별로 연결해 두면 어떤 조건에서 성능이 달라졌는지 추적하기 쉽다.

### 핵심 개념

- **Git의 세 영역**은 작업 폴더, 스테이징 영역, 로컬 저장소다. 작업 폴더에서 파일을 수정하고, `git add`로 다음 기록에 포함할 내용을 고른 뒤, `git commit`으로 로컬 저장소에 한 버전을 남긴다.
- **파일 상태**는 `git status`로 확인한다. 새 파일은 `Untracked`, 커밋할 준비가 된 변경은 `Staged`로 표시된다. 커밋 후 변경이 없는 파일은 `Unmodified`, 다시 수정한 파일은 `Modified` 상태가 된다.
- **이력 확인**에는 `git log --oneline`을 사용한다. `git diff`는 아직 스테이징하지 않은 변경을, `git diff --staged`는 다음 커밋에 들어갈 변경을 보여 준다.
- **원격 저장소**를 처음 복제할 때는 `git clone`, 로컬 커밋을 올릴 때는 `git push`를 사용한다. `git fetch`는 원격 이력을 가져오고, `git pull`은 가져온 변경을 현재 브랜치에 통합한다.

### 실습 내용

1. VS Code 터미널에서 `pwd`와 `ls`로 현재 위치와 폴더 내용을 확인하고, `git config`로 커밋에 사용할 이름과 이메일을 설정한다.
2. `~/sesac/git-practice` 폴더에서 `git init`으로 저장소를 만든다. `about-me.md`에 이름과 관심 분야를 적고 첫 커밋을 남긴다.

   ```bash
   git status
   git add about-me.md
   git commit -m "docs: 자기소개와 관심 분야 작성"
   git log --oneline
   ```

3. 취미 추가, 과정 목표 작성, 좋아하는 책 추가, 책 제목 오타 수정을 각각 커밋한다. 첫 커밋까지 총 5개의 기록을 확인하고 `git diff HEAD~1 HEAD`로 마지막에 고친 오타를 찾는다.
4. `private-memo.txt`를 만든 뒤 `.gitignore`에 파일명을 추가한다. 추가 전후에 `git status`를 실행해 새 파일 목록에서 메모가 사라지는지 확인한다.
5. GitHub에 빈 저장소를 만들고 `git remote add origin <저장소URL>`로 연결한다. `git push -u origin main`을 실행한 뒤 GitHub에서 파일과 커밋 이력을 확인한다.
6. `~/sesac`으로 돌아가 템플릿으로 만든 `portfolio` 저장소를 복제한다. `README.md`의 Growth Log에서 Before 항목을 작성해 커밋하고 푸시한다. GitHub 웹에서 수정한 내용은 로컬에서 `git pull`로 반영한다.

### 새롭게 알게 된 점

- `git add`를 실행한 뒤 같은 파일을 다시 수정하면 한 파일에 스테이징된 변경과 아직 스테이징되지 않은 변경이 함께 존재할 수 있다. 두 번째 수정까지 커밋하려면 다시 `git add`를 해야 한다.
- 이미 추적 중인 파일은 `.gitignore`에 추가해도 계속 추적된다. AI 프로젝트에서는 처음부터 `.env`와 `data/`를 제외하고, 데이터 준비 방법은 `README.md`에 적어 두는 것이 좋다.
- 이때 git 의 관리에서 빼는 명령어는 `git rm --cached test.md` 이다. 이렇게 하면 로컬 컴퓨터에서 파일은 삭제되지 않고 이후 `git commit -m "개인 메모 파일을 추적 대상에서 제외"` 하게 되면 더이상 git hub 저장소에 올라가지 않는다.
- 터미널 사용 팁과 커밋 메시지 유형

### 터미널 사용 팁

| 상황 | 키 또는 명령어 | 사용 방법 |
| --- | --- | --- |
| 이전에 입력한 명령을 다시 쓰고 싶을 때 | `↑` / `↓` | 위쪽 방향키로 이전 명령을 찾고, 아래쪽 방향키로 더 최근 명령을 찾는다. 원하는 명령이 나오면 `Enter`로 실행한다. |
| 터미널 화면을 정리하고 싶을 때 | `clear` | 화면을 비운다. 이전에 입력한 명령은 방향키로 다시 찾을 수 있다. |
| 실행 중인 명령을 중단하고 싶을 때 | `Ctrl` + `C` | 두 키를 동시에 눌러 실행 중인 명령에 중단을 요청한다. |
| `git log` 등을 실행한 뒤 화면 아래에 `:` 또는 `(END)`가 보일 때 | `q` | `q`를 눌러 긴 출력 내용을 보여 주는 화면에서 빠져나온다. |
| 현재 폴더를 VS Code로 열고 싶을 때 | `code .` | `code` 뒤에 한 칸을 띄우고 현재 폴더를 뜻하는 점(`.`)을 입력한다. |

## 커밋 메시지 유형

커밋 메시지는 `유형: 변경 내용` 형식으로 작성한다. 콜론 뒤에 한 칸을 띄우고 무엇을 바꿨는지 짧고 구체적으로 적는다.

| 유형 | 의미 | 사용 예시 |
| --- | --- | --- |
| `feat` | 새로운 기능 추가 | `feat: 회원가입 기능 추가` |
| `fix` | 오류 수정 | `fix: 로그인 오류 수정` |
| `docs` | 문서 작성 및 수정 | `docs: 자기소개 파일 수정` |
| `style` | 코드 동작에 영향을 주지 않는 서식 변경 | `style: 코드 들여쓰기 정리` |
| `refactor` | 기능 변경 없이 코드 구조 개선 | `refactor: 중복 코드 정리` |
| `test` | 테스트 코드 작성 및 수정 | `test: 로그인 테스트 추가` |
| `chore` | 설정, 빌드 등 기타 작업 | `chore: 개발 환경 설정` |

### 커밋 명령어 예시

자기소개 파일을 수정하고 저장한 뒤 다음 명령을 실행한다.

```bash
git add about-me.md
git commit -m "docs: 자기소개 파일 수정"
```

### 어려웠던 점

- 수정한 내용을 남겨 두고 커밋 대상에서만 빼는 경우와 수정 자체를 취소하는 경우가 헷갈렸다. 전자는 `git restore --staged about-me.md`를 사용한다. 후자는 `git restore about-me.md`를 사용하며, 스테이징하지 않은 수정 내용이 사라지므로 먼저 `git diff`로 확인해야 한다.
- GitHub에서 직접 수정한 뒤 로컬에서 바로 푸시하면 왜 거절될 수 있는지 이해하기 어려웠다. 원격에만 있는 커밋이 있다면 먼저 해당 변경을 가져와 로컬 작업과 합친 뒤 푸시해야 한다.

### 추가로 공부할 내용

- 연습용 저장소에서 `git reset --soft HEAD~1`과 `git revert HEAD`를 각각 실행해 커밋 이력과 스테이징 상태가 어떻게 달라지는지 비교해 보기.
- 로컬과 GitHub에서 같은 줄을 다르게 수정한 뒤 충돌을 해결하고, 최종 파일에 필요한 변경이 모두 반영됐는지 확인해 보기.

---

# Git 실습 노트 | 커밋 되돌리기와 병합 충돌 해결하기

자기소개에 추가한 목표 한 줄을 다른 커밋으로 옮기고 싶을 때와, 이미 공유한 목표를 취소하고 싶을 때는 어떤 명령을 써야 할까? 같은 파일로 두 상황을 비교한 뒤, 내 컴퓨터와 GitHub에서 서로 다르게 고친 문장을 하나로 합쳐 보자.

> Windows에서는 Git Bash, macOS에서는 터미널을 사용한다. Git 작성자 이름과 이메일이 설정되어 있다고 가정한다. 두 실습은 서로 독립적이다. 각각 기존 프로젝트 밖에서 시작하고, 같은 이름의 폴더가 있다면 새 이름을 사용한다.

## 1. 같은 커밋을 두 가지 방법으로 되돌리기

**수정한 내용을 그대로 두고 커밋을 다시 만들려면** `git reset --soft HEAD~1`을 사용한다. **이미 공유한 커밋의 효과를 취소하려면** 보통 `git revert HEAD`로 취소 기록을 추가한다. 여기서 `HEAD`는 현재 커밋이고 `HEAD~1`은 그 커밋의 첫 번째 부모다.

### 1-1. 기준이 될 커밋 두 개 만들기

~~~bash
mkdir undo-lab
cd undo-lab
git init -b main
echo "관심 분야는 의료 영상 분석이다." > about-me.md
git add about-me.md
git commit -m "A. 관심 분야 작성"

echo "목표는 영상 분류 모델 구현이다." >> about-me.md
git add about-me.md
git commit -m "B. 학습 목표 추가"
git log --oneline
git status --short
~~~

`>`는 파일 내용을 새로 쓰고, `>>`는 끝에 한 줄을 덧붙인다. 지금은 커밋 B까지 기록했으므로 파일에 두 줄이 있고, `git status --short`에는 아무것도 나오지 않는다.

두 명령을 같은 브랜치에서 연달아 실행하면 두 번째 명령의 대상이 달라진다. 그래서 **커밋 B를 가리키는 브랜치 두 개**를 미리 만든다. 원래의 `main`도 B에 그대로 남는다.

~~~bash
git branch soft-lab
git branch revert-lab
~~~

### 1-2. reset --soft로 목표 문장을 다시 커밋할 수 있게 만들기

~~~bash
git switch soft-lab
git reset --soft HEAD~1
git log --oneline
git status --short
git diff --staged
git diff
cat about-me.md
~~~

현재 브랜치가 가리키는 커밋은 A로 이동했다. 그런데 스테이징 영역과 작업 폴더에는 여전히 B의 두 문장이 있다. 그래서 Git은 A에 없는 두 번째 문장을 **다음 커밋에 담을 변경**으로 표시한다.

- `git status --short`의 결과는 `M  about-me.md`다. 첫 번째 칸의 `M`은 수정한 내용이 스테이징됐다는 뜻이다.
- `git diff --staged`에는 `+목표는 영상 분류 모델 구현이다.`가 보인다.
- `git diff`는 비어 있다. 작업 폴더와 스테이징 영역의 내용이 같기 때문이다.

비교 결과를 확인했으면 다음 실습으로 넘어가기 전에 아래 명령으로 다시 커밋한다. 이미 스테이징되어 있으므로 추가 수정이 없다면 `git add`는 생략할 수 있다.

~~~bash
git commit -m "B2. 의료 영상 분류 실습 목표 작성"
~~~

### 1-3. revert로 목표 문장을 취소한 기록 남기기

~~~bash
git switch revert-lab
git revert --no-edit HEAD
git log --oneline
git status --short
git show HEAD -- about-me.md
cat about-me.md
~~~

`git revert HEAD`에 `--no-edit`를 붙이면 편집기를 열지 않고 기본 커밋 메시지를 사용한다. Git은 B에서 추가한 목표 문장을 제거하고 그 결과를 새 커밋 C로 기록한다. `git show`에서 목표 문장 앞의 `-`를 확인할 수 있다. 파일에는 관심 분야 한 줄만 남는다.

### 1-4. 실행 직후의 차이 한눈에 보기

아래 표의 이력은 오래된 순서다. `reset` 열은 B2로 다시 커밋하기 **전**의 상태를 나타낸다.

| 확인 항목 | 시작 상태 | `reset --soft HEAD~1` 직후 | `revert HEAD` 직후 |
| --- | --- | --- | --- |
| 현재 브랜치 이력 | A → B | A | A → B → C |
| 현재 커밋의 파일 | 두 줄 | 한 줄 | 한 줄 |
| 스테이징 영역의 파일 | 두 줄 | 두 줄 | 한 줄 |
| 작업 폴더의 파일 | 두 줄 | 두 줄 | 한 줄 |
| 다음 커밋에 담긴 변경 | 없음 | 목표 한 줄 추가 | 없음 |

**두 경우 모두 현재 커밋의 파일은 한 줄이다.** 차이는 작업 폴더에 목표가 남아 있는지, 취소한 사실이 이력에 기록되는지에 있다. 이미 다른 사람이 가져간 커밋이라면 기존 이력을 유지하는 `revert`가 협업하기 편하다.

## 2. 로컬과 GitHub에서 같은 줄을 고쳐 충돌 해결하기

이번에는 한쪽에서 관심 분야를 구체화하고 다른 쪽에서 학습 목표를 추가한다. 최종 문장에는 **의료 영상 분석**과 **분류 모델 구현**이 모두 남아야 한다.

### 2-1. 공통 출발점 만들기

GitHub에서 README, 라이선스, .gitignore를 추가하지 않은 빈 연습용 저장소 `merge-lab`을 만든다. 새 터미널을 기존 저장소 밖에서 열고 `YOUR_ID`를 본인 GitHub 아이디로 바꿔 실행한다.

~~~bash
mkdir merge-lab
cd merge-lab
git init -b main
echo "관심 분야는 인공지능이다." > about-me.md
git add about-me.md
git commit -m "자기소개 초안 작성"
git remote add origin https://github.com/YOUR_ID/merge-lab.git
git push -u origin main
~~~

### 2-2. 같은 줄에서 두 버전 만들기

1. **GitHub 웹**에서 `main`의 `about-me.md`를 열고 편집 버튼을 누른다. 첫 줄 전체를 아래 문장으로 교체하고 `main`에 직접 커밋한다.

   > 관심 분야는 인공지능이며, 목표는 분류 모델 구현이다.

2. **로컬 터미널**에서는 아직 `pull`하지 않는다. 같은 첫 줄을 아래처럼 바꾸고 로컬에 커밋한다.

~~~bash
echo "관심 분야는 의료 영상 분석이다." > about-me.md
git add about-me.md
git commit -m "관심 분야를 의료 영상 분석으로 구체화"
~~~

공통 초안에서 출발한 두 커밋이 같은 문장을 다르게 수정했다. Git은 어떤 표현을 채택해야 두 사람의 의도가 모두 살아나는지 판단할 수 없다.

### 2-3. 원격 변경을 확인하고 병합하기

~~~bash
git fetch origin
git log --oneline --graph --all --decorate
git merge origin/main
~~~

`fetch`는 원격 이력을 받아 로컬의 `origin/main`을 갱신한다. 현재 파일은 그대로다. 이어서 `merge`를 실행하면 두 버전을 합치다가 `CONFLICT (content)` 메시지와 함께 멈춘다. 이 실습에서는 의도한 결과다.

~~~bash
git status --short
cat about-me.md
~~~

`UU about-me.md`는 양쪽에서 수정한 파일의 충돌이 아직 해결되지 않았다는 뜻이다. 기본 설정에서는 다음과 같은 표시가 생긴다.

~~~text
<<<<<<< HEAD
관심 분야는 의료 영상 분석이다.
=======
관심 분야는 인공지능이며, 목표는 분류 모델 구현이다.
>>>>>>> origin/main
~~~

이 병합에서 구분선 위쪽은 현재 로컬 브랜치의 문장이고 아래쪽은 GitHub에서 가져온 문장이다. 위쪽만 고르면 목표가 사라지고 아래쪽만 고르면 구체적인 관심 분야가 사라진다.

### 2-4. 두 의도를 한 문장으로 합치기

VS Code에서 `about-me.md`를 열고 충돌 표시와 두 문장을 모두 아래 한 줄로 교체한 뒤 저장한다.

~~~text
관심 분야는 의료 영상 분석이며, 목표는 분류 모델 구현이다.
~~~

~~~bash
git add about-me.md
git diff --cached --check
git diff --cached HEAD -- about-me.md
git diff --cached origin/main -- about-me.md
git status
~~~

- `git add`는 직접 편집한 결과를 스테이징하고 파일의 충돌을 해결한 것으로 표시한다.
- `git diff --cached --check`는 새로 들어간 충돌 표시나 공백 오류를 검사한다. 출력이 없어도 문장의 의미까지 확인해 주지는 않는다.
- `HEAD`와 비교하면 **분류 모델 구현 목표**가 추가됐고, `origin/main`과 비교하면 **의료 영상 분석**으로 분야가 구체화됐는지 확인할 수 있다.

두 변경을 모두 확인했다면 병합을 마무리한다.

~~~bash
git commit -m "자기소개에 의료 영상 분석 관심 분야와 분류 모델 구현 목표 통합"
git push origin main
~~~

### 2-5. 최종 파일과 원격 저장소 검증하기

~~~bash
git fetch origin
git status --short
git diff HEAD origin/main -- about-me.md
git show origin/main:about-me.md
git log --oneline --graph -5
~~~

- [ ] `git status --short`에 미해결 충돌이나 미커밋 변경이 표시되지 않는다.
- [ ] `git diff HEAD origin/main -- about-me.md`의 출력이 없다. 로컬과 원격의 커밋에서 해당 파일 내용이 같다.
- [ ] `git show`로 확인한 원격 파일에는 관심 분야와 목표가 모두 담긴 문장이 한 번만 나온다.
- [ ] GitHub 웹에서 새로고침해도 같은 문장이 보이고 충돌 표시가 없다.

> **병합을 처음부터 다시 하고 싶다면** 병합 커밋을 만들기 전에 `git merge --abort`를 실행한다. 진행 중인 충돌 해결 작업이 사라질 수 있으므로 남겨 둘 문장은 먼저 따로 복사한다. 이 실습에서는 로컬 변경을 미리 커밋했으므로 병합 직전의 로컬 커밋으로 돌아가 다시 `git merge origin/main`을 실행할 수 있다.

## 복습 질문

1. `reset --soft` 직후 `git diff`가 비어 있는데도 다시 커밋할 수 있는 이유는 무엇일까?
2. 충돌 편집 후 `git status`에서 `UU`가 사라지면 필요한 내용이 모두 보존됐다고 판단해도 될까?

**정답**  
1. 작업 폴더와 스테이징 영역은 같지만 현재 커밋과 스테이징 영역이 다르다. 커밋할 내용은 `git diff --staged`로 확인한다.
2. `UU`가 사라졌다는 사실은 Git이 파일을 해결된 상태로 처리했다는 뜻이다. 두 버전의 의도가 남아 있는지는 각각의 원본과 최종 문장을 비교해야 한다.
