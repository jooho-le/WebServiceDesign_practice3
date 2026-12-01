# 웹서비스설계 실습 3 Docker 이미지와 컨테이너

202116786 이주호 · 웹서비스설계 (2) 한국어 분반 · 실습일 2026-12-01

제공된 Nginx 예제로 이미지 빌드, 포트 연결, 파일 격리, 재시작과 재생성, v1→v2 변경을 실제 로컬 Docker Engine에서 확인했습니다. 현재 `index.html`은 **v2**입니다.

## 제출 파일

- [실습 보고서 PDF](report/202116786_이주호_웹설13_Docker.pdf): 예상·명령·실제 결과·해석·캡처 포함
- [편집 가능한 Word 보고서](report/202116786_이주호_웹설13_Docker.docx): 제공된 양식 사용
- `Dockerfile`, `.dockerignore`, `index.html`: 빌드 파일
- [원본 실행 로그](evidence/logs/), [명령별 원본 데이터](evidence/data/), [화면 캡처](evidence/screenshots/)

Docker 이미지 파일 자체는 제출하지 않습니다. 실습 컨테이너와 이미지 태그는 07단계에서 정리했습니다.

## 실제 실행 환경

| 항목 | 환경 |
| --- | --- |
| OS / CPU | macOS 26.6 (25G72) / Apple Silicon arm64 |
| Docker Desktop | 4.99.0 (245822) |
| Docker Client / Server Engine | 29.9.3 / 29.9.3 |
| 컨테이너 환경 | Linux arm64 |
| 기본 이미지 | nginx:1.28-alpine |
| A / B / v2의 호스트 포트 | 18381 / 18382 / 18383 |
| 컨테이너 포트 / 바인딩 주소 | 모두 TCP 80 / 127.0.0.1 |
| 볼륨·바인드 마운트 | 사용하지 않음, A·B Mounts=[] |

포트 변경은 없었습니다. Nginx 로그 시각은 UTC(+0000), 기록 시각은 한국시간(+09:00)입니다.

## 현재 v2 빠르게 실행하기

Docker Desktop 또는 Docker Engine을 실행한 뒤 새로 복제한 저장소에서 진행합니다. 같은 이름의 컨테이너와 포트 사용 여부를 먼저 확인합니다.

```sh
git clone https://github.com/jooho-le/WebServiceDesign_practice3.git
cd WebServiceDesign_practice3
docker version
docker ps -a --filter name=wsd13ko-
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

http://127.0.0.1:18383 에서 `Release v2 is online.`을 확인합니다.

## v1과 v2 변경 기록

최초 커밋 `65a3679`는 v1 시작 코드입니다. 최종 코드에서는 다음 h1 문구 한 줄만 변경했습니다. Dockerfile과 `.dockerignore`는 제공된 내용을 유지했습니다.

```diff
-  <h1>Release v1 is online.</h1>
+  <h1>Release v2 is online.</h1>
```

```dockerfile
FROM nginx:1.28-alpine
COPY index.html /usr/share/nginx/html/index.html
```

## 00부터 07까지 재현하기

새로 복제한 저장소에서 처음부터 실험하는 절차입니다. 빠른 실행과는 별도의 절차이므로 빠른 실행을 먼저 했다면 그때 만든 `wsd13ko-v2`의 증거를 저장하고 해당 컨테이너만 정리한 뒤 시작합니다. 각 단계 전에 결과를 예상하고, 실제 출력과 캡처를 저장한 뒤 다음 단계로 이동합니다. 아래 명령은 실제 사용한 명령이며 ID·시각·이미지 크기는 환경에 따라 달라질 수 있습니다.

### 00 준비

현재 HTML은 v2이므로 최초 커밋의 v1으로 바꾸고 시작합니다.

```sh
git show 65a3679:index.html > index.html
docker version
ls -la Dockerfile .dockerignore index.html
docker ps -a --filter name=wsd13ko-
```

Client와 Server가 모두 표시되어야 합니다. 포트 충돌이 있으면 호스트 포트만 변경하고 URL과 기록에도 같은 값을 사용합니다.

### 01 이미지 빌드와 A 실행

빌드 후 http://127.0.0.1:18381 에서 v1을 확인합니다.

예상: FROM은 Nginx 기반 이미지를 지정하고 COPY는 빌드 시점 HTML을 복사한다. A는 v1 문구를 제공할 것으로 예상한다.

```sh
docker pull nginx:1.28-alpine
docker build -t wsd13ko:v1 .
docker image ls wsd13ko
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker ps --filter name=wsd13ko-
docker inspect --format '{{.Id}}' wsd13ko-a
```

실제 결과: wsd13ko:v1 빌드와 A 실행이 성공했다. v1 이미지 ID는 15f4180d5118, A의 ID는 121768bcad86이다. 브라우저 http://127.0.0.1:18381 에서 Release v1 is online.을 확인했다.

이미지는 실행에 필요한 파일과 설정을 묶은 읽기 전용 기준이고, 컨테이너는 그 이미지로 생성한 실행 단위이다. FROM은 nginx:1.28-alpine을 기반으로 선택하고 COPY는 빌드할 때의 index.html을 Nginx 문서 경로에 넣었다. Nginx 실행 설정은 기반 이미지에서 가져왔다. [1]

### 02 요청 로그와 포트

브라우저에서 http://127.0.0.1:18381/?visit=1 과 http://127.0.0.1:18381/?visit=2 를 각각 열고 한 번씩 새로고침한 뒤 로그를 확인합니다.

예상: visit=1과 visit=2 요청 경로가 로그에 기록되고 호스트 18381이 컨테이너 80에 연결될 것으로 예상한다.

```sh
docker logs --tail 30 wsd13ko-a
docker port wsd13ko-a
```

실제 결과: 브라우저 visit=1은 02:17:15 UTC에 200, 새로고침은 02:17:16 UTC에 304였다. visit=2는 02:17:17 UTC에 200과 304가 기록됐다. 304는 변경되지 않은 문서를 캐시에서 재사용한 정상 응답이다. 자동 확인용 Python-urllib 요청은 별도로 200이었다. favicon.ico의 404는 아이콘 파일이 없는 별도 요청이다. docker port의 실제 출력은 80/tcp -> 127.0.0.1:18381이었다.

127.0.0.1은 호스트의 루프백 주소, 18381은 호스트 포트, 80은 컨테이너 안 Nginx의 TCP 포트이다. HTTP 주소에서 포트를 생략하면 기본 80을 사용하므로 이번 18381 연결과 다르다. [2]

### 03 중지와 시작

stop 다음에는 http://127.0.0.1:18381/?step=3 으로 새 요청을 보내 실패를 확인합니다. start 다음에는 같은 주소를 새로고침합니다.

예상: A를 중지하면 ID는 유지되고 상태는 exited가 되며 새로운 HTTP 요청은 실패할 것으로 예상한다. 기존 A를 시작하면 ID가 유지되고 웹 요청에 다시 응답할 것으로 예상한다.

```sh
docker inspect --format '{{.Id}} {{.State.Status}}' wsd13ko-a
docker stop wsd13ko-a
docker ps -a --filter name=wsd13ko-
docker inspect --format '{{.Id}} {{.State.Status}}' wsd13ko-a
```

이 상태에서 http://127.0.0.1:18381/?step=3 으로 접속해 실패 화면과 상태·ID를 저장합니다. 그 뒤 아래 명령으로 다시 시작하고 같은 주소를 새로고침합니다.

```sh
docker start wsd13ko-a
docker ps -a --filter name=wsd13ko-
docker inspect --format '{{.Id}} {{.State.Status}}' wsd13ko-a
```

실제 결과: 실행 전·중지 후·시작 후 ID가 같았고 상태는 running → exited → running으로 바뀌었습니다. 중지 중 새 요청은 연결이 거부됐으며 시작 후 v1이 다시 표시됐습니다.

중지는 기존 컨테이너의 실행 상태를 바꾸고 시작은 그 컨테이너를 다시 실행한다. 세 시점의 ID가 같으므로 새 컨테이너를 만든 것이 아니다. 이미 열어 둔 화면은 화면이나 캐시가 남을 수 있어 새 URL 요청으로 확인했다.

### 04 같은 이미지의 파일 격리

B의 http://127.0.0.1:18382 도 확인합니다. B에서 파일 읽기가 실패하는 것은 의도한 결과입니다.

예상: A와 B의 컨테이너 ID는 다르고 이미지 ID는 같다. A의 파일은 B에 없을 것으로 예상한다.

```sh
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
docker inspect --format '{{.Name}} {{.Id}} {{.Image}}' wsd13ko-a wsd13ko-b
docker port wsd13ko-b
docker exec wsd13ko-a sh -c 'echo made-in-A > /tmp/note.txt'
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
docker inspect --format '{{.Name}} mounts={{json .Mounts}}' wsd13ko-a wsd13ko-b
```

실제 결과: A=121768bcad86, B=113f81376c48로 컨테이너 ID는 다르지만 이미지 ID는 모두 15f4180d5118이었다. A는 made-in-A, B는 No such file or directory를 출력했다. B의 종료 코드 1은 예상한 파일 부재 결과이다. A·B 웹페이지는 모두 v1이었다.

같은 v1 이미지에서 만들어도 각 컨테이너의 쓰기 계층은 별개이다. docker exec의 sh -c 명령이 A 안에서 파일을 생성했기 때문에 B에는 생기지 않았다. 두 컨테이너의 Mounts=[]로 별도 볼륨이나 바인드 마운트를 연결하지 않았음을 확인했다. [3]

### 05 재시작과 재생성

재시작의 ID·파일 증거를 저장한 뒤 stop/rm/run으로 진행합니다. B는 그대로 둡니다.

예상: A를 재시작해도 같은 컨테이너 ID와 made-in-A 파일 내용이 유지될 것으로 예상한다. A를 삭제 후 같은 이름으로 만들면 ID가 바뀌고 /tmp/note.txt는 없을 것으로 예상한다.

```sh
docker inspect --format '{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
docker restart wsd13ko-a
docker inspect --format '{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

재시작 전후의 ID·파일 결과와 캡처를 먼저 저장합니다. 그 다음 아래 명령으로 삭제 후 재생성을 비교합니다.

```sh
docker stop wsd13ko-a
docker rm wsd13ko-a
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker inspect --format '{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
docker inspect --format '{{.Name}} {{.Id}} {{.State.Status}}' wsd13ko-b
```

실제 결과: 재시작 전후 A=121768bcad86, 파일=made-in-A가 유지됐다. 삭제 후 새 A=d17d97ede6a2로 바뀌었고 파일 읽기는 종료 코드 1이었다. B=113f81376c48는 기존 ID로 running 상태를 유지했다.

재시작은 동일 컨테이너의 프로세스를 다시 실행하므로 ID와 쓰기 계층의 파일이 유지됐다. 삭제 후 재생성은 이름만 재사용하는 새 컨테이너이므로 ID가 바뀌고, v1 이미지에 없는 note.txt도 없었다. 이번 결과는 별도 저장소 없이 컨테이너 쓰기 계층에 저장한 파일에 관한 것이다. [3, 4]

### 06 v1에서 v2로 변경

먼저 index.html의 h1을 Release v2 is online.으로 바꾸어 저장합니다. 빌드하기 전에 http://127.0.0.1:18381/?step=6 에서 기존 A가 v1인지 확인합니다. v2 실행 후 18381의 v1과 18383의 v2를 비교합니다.

예상: 로컬 HTML만 v2로 바꾸어도 COPY로 만든 기존 A의 페이지는 v1을 유지할 것으로 예상한다. v2를 빌드하고 새 컨테이너를 실행하면 A는 v1, 18383의 새 컨테이너는 v2를 제공할 것으로 예상한다.

```sh
git diff -- index.html
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
docker image ls wsd13ko
docker image inspect --format '{{.RepoTags}} {{.Id}}' wsd13ko:v1 wsd13ko:v2
docker ps --filter name=wsd13ko-
docker inspect --format '{{.Name}} {{.Id}} {{.Image}}' wsd13ko-a wsd13ko-b wsd13ko-v2
```

실제 결과: 로컬 파일만 수정한 직후 A의 HTTP 응답은 200/v1이었다. v2 빌드 직후에도 기존 A는 200/v1이었다. 새 컨테이너 7499ff31a9f6를 실행한 뒤 18381의 v1과 18383의 v2를 브라우저에서 비교했다.

COPY는 빌드 시점 파일을 이미지에 넣는 과정이다. 로컬 파일만 수정하거나 v2 이미지만 빌드해도 기존 A의 이미지와 파일은 자동 교체되지 않았다. 수정 파일 저장, 새 이미지 빌드, 새 이미지로 컨테이너 실행, 해당 포트로 접속하는 순서가 필요했다. [1]

### 07 증거 저장 후 정리

필요한 모든 출력과 캡처를 저장한 다음 이 실습 자원만 정리합니다.

예상: 실습 컨테이너 3개와 태그 2개는 없어지고 로컬 파일과 nginx 기반 이미지는 남을 것으로 예상한다.

```sh
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
docker image ls nginx:1.28-alpine
```

실제 결과: docker ps -a --filter name=wsd13ko-와 docker image ls wsd13ko는 제목 행만 남았다. ID만 출력하는 추가 확인 명령의 결과도 빈 문자열이었다. nginx:1.28-alpine 기본 이미지(a8b39bd9cf0f), Dockerfile, .dockerignore, 수정한 index.html, README와 실험 기록·캡처는 남았다. 컨테이너와 이미지 태그 정리는 로컬 소스 파일을 삭제하지 않았다.



## 실제 ID 비교

아래 표는 앞 12자리입니다. 전체 ID와 종료 코드는 원본 TXT·JSON에 보관했습니다.

| 대상 | 실제 ID |
| --- | --- |
| 최초 A / 중지·시작 / 재시작 | `121768bcad86` |
| B | `113f81376c48` |
| 삭제 후 재생성 A | `d17d97ede6a2` |
| v2 컨테이너 | `7499ff31a9f6` |
| v1 이미지 | `15f4180d5118` |
| v2 이미지 | `86916bbe3160` |

## 오류 해결과 AI 활용

처음 Docker Server 연결이 실패해 Docker Desktop을 시작하고 Client와 Server가 모두 표시되는지 재확인했습니다. 304는 브라우저 캐시 재사용, favicon.ico의 404는 예제에 아이콘 파일이 없기 때문이며 본문 요청과 구분했습니다. B·재생성 A의 파일 부재는 정상 실험 결과입니다.

OpenAI Codex를 Docker 개념·명령어 확인, 로컬 실습 자동 실행·화면 캡처·결과 검토, 보고서·README 정리에 활용했습니다. 저장소 주소·제출 정보와 보고서 수정 방향은 직접 정했습니다. 실습 기록은 실제 실행 로그·화면을 근거로 정리했으며, 명령 출력 화면의 TXT·JSON 원본도 함께 보관했습니다. [원본 데이터 검증 결과](evidence/data/verification.json)에서 14개 확인 항목을 볼 수 있습니다.

본인이 직접 검증한 내용: 보고서와 원본 로그를 대조하여 18381의 v1 화면과 18383의 v2 화면, A의 made-in-A 출력과 B의 파일 부재 결과, 재시작 전후 A의 동일 ID와 삭제 후 재생성한 A의 변경된 ID를 확인했습니다.

## 참고 자료

- 제공된 과제안내.html, Week13_Docker_Lab_KO.html, 보고서 양식과 제출 체크리스트
- [1 Dockerfile overview](https://docs.docker.com/build/concepts/dockerfile/)
- [2 Port publishing and mapping](https://docs.docker.com/engine/network/port-publishing/)
- [3 Storage](https://docs.docker.com/engine/storage/)
- [4 docker container restart](https://docs.docker.com/reference/cli/docker/container/restart/)

공식 문서 확인일: 2026-12-01. 제출물은 GitHub 저장소 URL과 캡처를 포함한 PDF 보고서입니다.
