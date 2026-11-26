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
- [x] 파일 및 디렉토리 권한 변경 실습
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

## 6) Docker hello-world 이미지 및 컨테이너 실행 실습

### 실습 목적

Docker가 정상적으로 설치되고 실행되는지 확인하기 위해 `hello-world` 이미지를 다운로드하고 컨테이너를 실행하였다.

### 1. hello-world 컨테이너 실행

**실행 명령어**

```powershell
docker run hello-world
```

**실행 결과**

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
Pull complete

Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**결과 해석**

- 로컬 컴퓨터에 `hello-world` 이미지가 없어서 Docker Hub에서 이미지를 다운로드하였다.
- 다운로드한 이미지를 바탕으로 컨테이너를 생성하고 실행하였다.
- `Hello from Docker!` 메시지가 출력되어 Docker가 정상적으로 작동하는 것을 확인하였다.
- `hello-world` 프로그램은 메시지를 출력한 뒤 작업을 마치므로 컨테이너도 실행 후 종료된다.

### 2. 이미지 및 컨테이너 상태 확인

**① 이미지 목록 확인**

```powershell
docker images
```

**실행 결과**

```text
IMAGE                ID
hello-world:latest   e2ac70e7319a
```

`hello-world:latest` 이미지가 로컬 컴퓨터에 정상적으로 저장된 것을 확인하였다.

**② 전체 컨테이너 목록 확인**

```powershell
docker ps -a
```

**실행 결과**

```text
CONTAINER ID   IMAGE         COMMAND    STATUS
42fd299a8d51   hello-world   "/hello"   Exited (0) 7 minutes ago
```

`Exited (0)`은 컨테이너가 정상적으로 종료되었다는 의미이다. 종료된 컨테이너도 `docker ps -a` 명령어를 통해 확인할 수 있었다.

### 3. 실습을 통해 알게 된 점

- **이미지(Image)**는 컨테이너를 생성할 때 사용하는 기반이다.
- **컨테이너(Container)**는 이미지를 바탕으로 생성되어 실행되는 환경이다.
- `docker run`은 이미지를 이용해 컨테이너를 생성하고 실행한다.
- `docker images`는 로컬에 저장된 이미지 목록을 확인한다.
- `docker ps -a`는 실행 중인 컨테이너뿐 아니라 종료된 컨테이너도 확인한다.
- 컨테이너는 실행할 프로그램의 작업이 끝나면 종료될 수 있으며, 종료되었다고 해서 자동으로 삭제되는 것은 아니다.

### 실습 증거

![Docker hello-world 실행 및 이미지·컨테이너 확인](screenshots/helloWorld.png)

## 7) Ubuntu 컨테이너 실행 및 종료 실습

### 실습 목적

Docker를 이용해 Ubuntu 컨테이너를 실행하고, 컨테이너 내부에서 기본 Linux 명령어를 사용해 보았다. 또한 컨테이너의 종료와 실행 상태 유지의 차이를 확인하였다.

### 1. Ubuntu 컨테이너 실행 및 내부 명령어 실습

**실행 명령어**

```powershell
docker run -it --name ubuntu-practice ubuntu bash
```

- `docker run`: 이미지를 이용해 컨테이너 생성 및 실행
- `-it`: 터미널에서 직접 명령어를 입력할 수 있도록 설정
- `--name ubuntu-practice`: 컨테이너 이름 지정
- `ubuntu`: 사용할 이미지
- `bash`: 컨테이너 내부에서 실행할 셸

Ubuntu 이미지가 로컬에 없었기 때문에 Docker Hub에서 이미지를 다운로드한 후 컨테이너를 실행하였다.

**컨테이너 내부에서 실행한 명령어**

```bash
whoami
pwd
ls
echo "Hello from Ubuntu Container!"
```

**실행 결과 및 확인 사항**

- `whoami`: 현재 사용자 계정이 `root`임을 확인하였다.
- `pwd`: 현재 위치가 최상위 디렉토리(`/`)임을 확인하였다.
- `ls`: Ubuntu의 기본 디렉토리 목록을 확인하였다.
- `echo`: 입력한 문자열이 정상적으로 출력되는 것을 확인하였다.

### 2. 컨테이너 종료 상태 확인

Ubuntu 내부에서 다음 명령어를 실행하였다.

```bash
exit
```

컨테이너에서 빠져나온 뒤 PowerShell에서 다음 명령어로 상태를 확인하였다.

```powershell
docker ps
docker ps -a
```

**확인 결과**

- `docker ps`: 실행 중인 컨테이너가 표시되지 않았다.
- `docker ps -a`: `ubuntu-practice` 컨테이너가 `Exited (0)` 상태로 표시되었다.

이를 통해 메인 프로세스인 Bash가 종료되면 해당 컨테이너도 종료된다는 것을 확인하였다.

### 3. 백그라운드에서 실행 상태 유지하기

컨테이너가 계속 실행되도록 다음 명령어를 사용하였다.

```powershell
docker run -d --name ubuntu-keepalive ubuntu sleep infinity
```

- `-d`: 컨테이너를 백그라운드에서 실행
- `sleep infinity`: 프로세스가 종료되지 않고 계속 대기하도록 설정

이후 다음 명령어로 실행 상태를 확인하였다.

```powershell
docker ps
```

`ubuntu-keepalive` 컨테이너가 `Up` 상태로 표시되는 것을 확인하였다.

### 4. docker exec를 이용한 컨테이너 내부 명령어 실행

실행 중인 컨테이너에 새로운 Bash 셸을 실행하기 위해 다음 명령어를 사용하였다.

```powershell
docker exec -it ubuntu-keepalive bash
```

컨테이너 내부에서 다음 명령어를 실행하였다.

```bash
whoami
echo "I am inside a running container!"
exit
```

**확인 결과**

Bash 셸에서 `exit`를 입력하여 빠져나온 뒤 다시 다음 명령어를 실행하였다.

```powershell
docker ps
```

`ubuntu-keepalive` 컨테이너가 여전히 `Up` 상태임을 확인하였다.

이는 `docker exec`로 실행한 Bash만 종료되었으며, 컨테이너의 메인 프로세스인 `sleep infinity`는 계속 실행되고 있기 때문이다.

### 5. 컨테이너 직접 종료하기

실행 중인 컨테이너를 직접 종료하기 위해 다음 명령어를 사용하였다.

```powershell
docker stop ubuntu-keepalive
```

이후 다음 명령어로 상태를 확인하였다.

```powershell
docker ps
docker ps -a
```

**확인 결과**

- `docker ps`: 실행 중인 컨테이너 목록에 `ubuntu-keepalive`가 표시되지 않았다.
- `docker ps -a`: `ubuntu-keepalive`가 `Exited (137)` 상태로 표시되었다.

이를 통해 `docker stop` 명령어로 실행 중인 컨테이너를 직접 종료할 수 있음을 확인하였다.

### 6. 실습을 통해 알게 된 점

- `docker run -it`: 컨테이너를 실행하고 터미널에 직접 진입할 수 있다.
- `exit`: 현재 실행 중인 셸을 종료한다. 컨테이너의 메인 프로세스가 종료되면 컨테이너도 함께 종료될 수 있다.
- `-d`: 컨테이너를 백그라운드에서 실행한다.
- `docker exec`: 실행 중인 컨테이너 내부에서 별도의 프로세스를 실행한다.
- `docker stop`: 실행 중인 컨테이너를 종료한다.
- `docker ps`: 현재 실행 중인 컨테이너를 확인한다.
- `docker ps -a`: 종료된 컨테이너까지 확인한다.

이번 실습을 통해 컨테이너는 단순히 내부 터미널에서 빠져나온다고 항상 종료되는 것이 아니며, 컨테이너의 메인 프로세스가 실행 중인지에 따라 상태가 달라진다는 점을 이해하였다.

### 실습 증거

**① Ubuntu 컨테이너 실행 및 종료 상태 확인**

![Ubuntu 컨테이너 내부 명령어 실행 및 종료 확인](screenshots/ubudockerEX.png)

**② docker exec 실행 후 컨테이너 상태 유지 확인**

![docker exec로 진입한 후에도 컨테이너가 실행 중인 모습](screenshots/upAfterEXdockerUbu.png)

**③ docker stop을 이용한 컨테이너 직접 종료**

![docker stop 실행 및 컨테이너 종료 상태 확인](screenshots/stopdockerubu.png)


## 6) GitHub 저장소

- Repository: https://github.com/hyeyeong3/workspaDECO
- Branch: main

---

본 문서는 개발 워크스테이션 구축 과정을 수행하면서 지속적으로 업데이트한다.