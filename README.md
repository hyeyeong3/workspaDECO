# workspaDECO

## 1) 실행 환경

- OS: Windows 11 Pro (64-bit)
- Shell: Windows PowerShell 5.1
- Editor: Visual Studio Code
- Git: 2.56.0.windows.4
- Docker: 29.9.3
- Docker Engine: Docker Desktop
- Container OS: Linux (WSL2 기반)
- Python: 3.12.10
- ubuntu 26.04.1. LTS

## 2) 수행 체크리스트

- [x] 터미널 기본 조작 및 작업 폴더 구성
- [ ] 파일 및 디렉토리 권한 변경 실습
- [ ] Ubuntu 컨테이너 실행 및 실습
- [x] Git 설치 및 사용자 정보 설정
- [x] Git 저장소 초기화 및 commit
- [x] GitHub 원격 저장소 연결 및 push
- [x] Docker 설치 및 실행 상태 점검
- [ ] hello-world 컨테이너 실행
- [ ] Dockerfile 기반 커스텀 웹 서버 이미지 빌드
- [ ] 포트 매핑을 통한 웹 서버 접속 검증
- [ ] 바인드 마운트를 통한 파일 변경 반영
- [ ] Docker 볼륨을 이용한 데이터 영속성 검증
- [ ] VS Code Git 연동 및 사용 확인

## 3) 수행 로그 (발췌)

### 3-1. 작업 폴더 확인

```powershell
pwd
```

출력:
```text
C:\Users\eohye30389\workspaDECO
```

### 3-2. 개발 환경 확인

```powershell
git --version
docker --version
python --version
```

출력:
```text
git version 2.56.0.windows.4
Docker version 29.9.3, build 5457199
Python 3.12.10
```

### 3-3. Git 저장소 초기화 및 파일 등록

```powershell
git init
git branch -M main
git add README.md
git status
```

### 3-4. Git 사용자 정보 설정

```powershell
git config --global user.name
git config --global user.email
```

출력:
```text
hyeyeong3
eohye3@gmail.com
```

### 3-5. 첫 번째 commit 생성

```powershell
git commit -m "Initial commit"
```

### 3-6. GitHub 원격 저장소 연결 및 업로드

```powershell
git remote add origin https://github.com/hyeyeong3/workspaDECO.git
git pull origin main --allow-unrelated-histories --no-rebase
git push -u origin main
```

## 4) 트러블슈팅

### 문제 1. Git Clone 실패

- 원인: Clone 대상 폴더에 README.md 파일이 이미 존재하여 폴더가 비어 있지 않았음.
- 오류 메시지:

```text
fatal: destination path '.' already exists and is not an empty directory.
```

- 해결: 기존 파일을 보존하기 위해 `git init`을 사용하여 로컬 폴더를 Git 저장소로 초기화하고 GitHub 원격 저장소를 직접 연결함.

### 문제 2. Git Push 거부

- 원인: 로컬 저장소와 GitHub 원격 저장소의 commit 이력이 서로 달랐음.
- 오류 메시지:

```text
! [rejected] main -> main (fetch first)
```

- 해결: `git pull` 명령어에 `--allow-unrelated-histories --no-rebase` 옵션을 사용하여 서로 다른 이력을 병합함. README 충돌을 해결하고 병합 commit을 생성한 후 push를 완료함.

## 5) Ubuntu를 통한 권한 변경 실습

### 1. 실습 목적
Ubuntu Linux 환경에서 파일과 디렉토리의 권한을 확인하고 변경하는 방법을 학습한다. `chmod` 명령어를 사용하여 사용자별 접근 권한을 설정하고, 변경 전후의 차이를 비교한다.

### 2. 권한의 기본 개념

Linux에서는 파일과 디렉토리의 권한을 세 가지 사용자 유형으로 구분한다.

| 구분 | 의미 |
|---|---|
| User | 파일 또는 디렉토리의 소유자 |
| Group | 해당 그룹에 속한 사용자 |
| Other | 소유자와 그룹에 속하지 않는 나머지 사용자 |

권한 기호는 다음과 같다.

| 기호 | 의미 | 숫자 |
|---|---|---:|
| r | Read (읽기) | 4 |
| w | Write (쓰기) | 2 |
| x | Execute (실행 및 디렉토리 접근) | 1 |
| - | 권한 없음 | 0 |

권한은 User, Group, Other 순서로 표시되며, 각 권한 숫자를 더하여 설정할 수 있다.

### 3. 파일 권한 변경 실습

- 대상: `permission-demo.txt`
- 사용 명령어: `chmod 640 permission-demo.txt`

![Ubuntu 권한 변경 실습 스크린샷](screenshots/ubuntuSilsub.png)

**권한을 640으로 설정한 이유**

파일 소유자는 읽기와 쓰기가 가능하도록 `rw-(6)` 권한을 부여하고, 그룹에는 읽기만 가능한 `r--(4)` 권한을 부여했다. 그 외 사용자에게는 권한을 부여하지 않았다.

이를 통해 파일 소유자의 수정 권한을 유지하면서 다른 사용자의 불필요한 접근을 제한하는 방법을 실습했다.

### 4. 디렉토리 권한 변경 실습

- 대상: `permission-demo-dir`
- 사용 명령어: `chmod 750 permission-demo-dir`

**권한을 750으로 설정한 이유**

디렉토리 소유자에게는 읽기, 쓰기, 접근이 가능한 `rwx(7)` 권한을 부여했다. 그룹에는 읽기와 접근이 가능한 `r-x(5)` 권한을 부여하고, 그 외 사용자에게는 권한을 부여하지 않았다.

이를 통해 디렉토리 소유자의 관리 권한을 유지하면서 다른 사용자의 접근을 제한하는 방법을 실습했다.

### 5. 실습 결과

| 대상 | 변경 전 | 변경 후 |
|---|---|---|
| permission-demo.txt | `644` (`-rw-r--r--`) | `640` (`-rw-r-----`) |
| permission-demo-dir | `755` (`drwxr-xr-x`) | `750` (`drwxr-x---`) |

**주요 사용 명령어**

- `mkdir`: 디렉토리 생성
- `touch`: 빈 파일 생성
- `cd`: 작업 디렉토리 이동
- `ls -l`: 파일의 상세 정보 및 권한 확인
- `ls -ld`: 디렉토리 자체의 상세 정보 및 권한 확인
- `chmod`: 파일 및 디렉토리 권한 변경

실습 전후의 터미널 실행 화면은 아래 증거 자료에 첨부한다.

## 6) GitHub 저장소

- Repository: https://github.com/hyeyeong3/workspaDECO
- Branch: main

---

본 문서는 개발 워크스테이션 구축 과정을 수행하면서 지속적으로 업데이트한다.