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

## 2) 수행 체크리스트

- [x] 터미널 기본 조작 및 작업 폴더 구성
- [ ] Linux 파일 및 디렉토리 권한 변경 실습
- [x] Git 설치 및 사용자 정보 설정
- [x] Git 저장소 초기화 및 commit
- [x] GitHub 원격 저장소 연결 및 push
- [x] Docker 설치 및 실행 상태 점검
- [ ] hello-world 컨테이너 실행
- [ ] Ubuntu 컨테이너 실행 및 실습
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

## 5) GitHub 저장소

- Repository: https://github.com/hyeyeong3/workspaDECO
- Branch: main

---

본 문서는 개발 워크스테이션 구축 과정을 수행하면서 지속적으로 업데이트한다.