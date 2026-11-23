# workspaDECO

## 1. 프로젝트 개요

본 프로젝트는 개발 워크스테이션 구축을 목표로 한다.

Windows 환경에서 터미널과 Git을 활용하고, Docker를 이용하여 웹 서버 컨테이너를 제작 및 운영한다.

주요 수행 내용은 다음과 같다.

- 터미널 기본 명령어 및 파일 관리 실습
- Linux 파일 및 디렉토리 권한 관리
- Git 및 GitHub 사용 환경 구축
- Docker 설치 및 기본 운영 명령어 실습
- Dockerfile 기반 커스텀 웹 서버 이미지 제작
- 포트 매핑을 통한 웹 서버 접속 검증
- 바인드 마운트 및 Docker 볼륨 영속성 검증

## 2. 개발 환경

| 항목 | 환경 |
|---|---|
| OS | Windows 11 Pro (64-bit) |
| OS Version | 10.0.26300 |
| Editor | Visual Studio Code |
| Terminal | VSCode Integrated Terminal |
| Shell | Windows PowerShell 5.1 |
| Git | 2.56.0.windows.4 |
| Docker | 29.9.3 |
| Docker Engine | Docker Desktop |
| Docker Context | desktop-linux |
| Container OS | Linux (WSL2 기반) |
| Architecture | x86_64 |
| Python | 3.12.10 |

## 3. 수행 항목 체크리스트

- [ ] 터미널 기본 명령어 실습
- [ ] 파일 및 디렉토리 권한 확인과 변경
- [ ] Docker 설치 및 기본 점검
- [ ] Docker 이미지 및 컨테이너 운영
- [ ] hello-world 및 Ubuntu 컨테이너 실행
- [ ] Dockerfile 기반 커스텀 이미지 제작
- [ ] 포트 매핑 및 웹 서버 접속 검증
- [ ] 바인드 마운트 검증
- [ ] Docker 볼륨 영속성 검증
- [ ] Git 설정 및 GitHub 연동

## 4. 개발 환경 점검

### 4.1 Git 버전 확인

```powershell
git --version
```

실행 결과:

```text
git version 2.56.0.windows.4
```

### 4.2 Docker 버전 확인

```powershell
docker --version
```

실행 결과:

```text
Docker version 29.9.3, build 5457199
```

### 4.3 Docker 엔진 작동 확인

```powershell
docker info
```

확인 결과:

- Docker Client 및 Server 정보 정상 출력
- Server Version: 29.9.3
- OSType: linux
- Architecture: x86_64
- Kernel: WSL2 기반 Linux
- Docker Engine 연결 정상 확인

### 4.4 Python 버전 확인

```powershell
python --version
```

실행 결과:

```text
Python 3.12.10
```

## 5. 프로젝트 저장소

GitHub Repository: https://github.com/hyeyeong3/workspaDECO

---

*본 문서는 프로젝트 수행 과정에 따라 지속적으로 업데이트한다. 최종 수정 끝난 뒤에 확인 용으로 이 문장 삭제*
