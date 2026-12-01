# 웹서비스설계 실습 3 Docker 이미지와 컨테이너

13주차 Docker 실습 시작 상태인 v1입니다.

```sh
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
```

브라우저에서 http://127.0.0.1:18381 에 접속하면 `Release v1 is online.`이 표시됩니다.

실습 06에서 HTML 문구를 v2로 변경하고 별도 이미지와 컨테이너를 만들어 비교합니다.
