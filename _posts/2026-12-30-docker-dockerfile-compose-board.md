---
layout: post
title: "\"내 컴퓨터에선 되는데요\"를 끝내기 - Dockerfile, 멀티 스테이지 빌드, Docker Compose로 게시판 서비스 한 번에 띄우기"
date: 2026-12-30 15:00:00 +0900
series: "Docker·AWS"
categories: [DevOps]
tags: [docker, dockerfile, docker-compose, nginx, devops]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

부트캠프 `18_Docker-AWS` 강의 1일차(`01_Docker`)를 정리한 글이다. 실습 대상은 Spring Boot 백엔드 + Next.js 프론트엔드 + MySQL로 된 간단한 게시판(board)이다.

수업은 이 질문으로 시작했다. **지금까지 프로젝트 하나를 실행하려면 무엇을 설치해야 했나?**

| 순서 | 설치 / 준비 |
|------|-------------|
| 1 | JDK 설치 |
| 2 | Node.js 설치 |
| 3 | IntelliJ 설치 |
| 4 | VSCode 설치 |
| 5 | Spring Boot App 만들기 |
| 6 | MySQL 설치 |
| 7 | Next.js / React App 만들기 |
| 8 | Loki 설치 |
| 9 | Grafana 설치 |
| 10 | Prometheus 설치 |

지난 몇 주 동안 실제로 이 10단계를 다 거쳤다. 특히 Observability 수업 때는 Prometheus, Loki, Grafana를 각각 내려받아 실행 경로를 설정 파일마다 맞춰야 했다.

## 문제 상황 (Task)

강사님이 문제를 두 단계로 짚었다.

**문제 1. 다른 사람 컴퓨터에서도 내 프로젝트를 보여 주고 싶다면?**
→ 답: 위의 10단계를 그 컴퓨터에서 **반복**한다. JDK 버전이 다르거나, MySQL 비밀번호가 다르거나, Windows와 Mac의 줄바꿈이 다르면 "내 컴퓨터에선 되는데요"가 된다.

**문제 2. 그러면 여러 사람이 동시에 접근했을 때 데이터 공유가 가능한가?**
→ 각자 자기 PC에 MySQL을 깔았으니 데이터도 제각각이다.

정리하면 과제는 이렇다.

1. 운영체제와 설치 상태에 상관없이 **언제나 같은 실행 결과**를 낸다.
2. 백엔드, 프론트엔드, DB, 프록시처럼 여러 프로그램을 **명령 하나로** 함께 띄운다.
3. 비밀번호 같은 값은 코드에 남기지 않는다.

## 해결 과정 (Action)

### 1. Docker란: 실행 환경째로 격리해서 옮긴다

> Docker는 사용자의 운영체제 / 기타 하드웨어 등등 설정에 구애받지 않고 언제나 같은 실행 결과를 낼 수 있게 만드는 격리 기술이다.

```mermaid
flowchart LR
    subgraph C["Docker Container"]
        APP["App<br/>+ JRE / Node<br/>+ 라이브러리"]
    end
    C --> MAC["Mac<br/>(Docker Engine)"]
    C --> WIN["Windows<br/>(Docker Engine)"]
    C --> LINUX["Linux 서버<br/>(Docker Engine)"]
```

앱만 옮기는 게 아니라 **앱이 돌아가는 데 필요한 것(Java, Node, 라이브러리, 설정)을 통째로** 묶어서 옮긴다. 받는 쪽에는 Docker Engine 하나만 있으면 된다.

수업에서 "무조건 기억"하라고 한 **Docker 핵심 키워드 6개**다.

| 키워드 | 뜻 | 비유 |
|--------|-----|------|
| **Dockerfile** | image를 만들기 위한 명령어 모음 파일 | 요리 레시피 |
| **image** | 컨테이너 안에서 실행되는 주체 (읽기 전용 꾸러미) | 완성된 밀키트 |
| **container** | image를 실행시키는 격리 공간 | 밀키트를 조리 중인 냄비 |
| **volume** | 컨테이너를 종료해도 유지되는 저장 공간 | 냉장고 |
| **network** | 컨테이너 사이의 연결을 정의 | 주방 안 통로 |
| **compose** | 여러 container를 동시에 실행하는 오케스트레이션 | 코스 요리 주문서 |

### 2. 포트 매핑: localhost:8000이 컨테이너의 80으로

처음 헷갈린 건 포트였다. nginx 컨테이너로 연습한 그림이다.

```mermaid
flowchart LR
    B["브라우저<br/>localhost:8000"] -->|"-p 8000:80"| P["8000 (내 PC)"]
    subgraph ENGINE["Docker Engine"]
        subgraph WEB["container: web"]
            N["nginx :80"]
        end
    end
    P --> N
```

```bash
docker run -d --name web -p 8000:80 nginx:alpine   # 내 PC 포트 : 컨테이너 포트
```

컨테이너는 격리되어 있어서 **안에서 80번을 열어도 밖에서는 보이지 않는다.** `-p 내PC:컨테이너`로 구멍을 뚫어 줘야 한다. Dockerfile의 `EXPOSE`는 "이 앱이 쓰는 포트"를 적어 두는 **메모**일 뿐, 실제로 여는 것은 `-p`라는 점도 강의 코드 주석에 적혀 있었다.

### 3. Spring 앱을 이미지로: jar와 Dockerfile

Spring 앱을 실행하려면 먼저 `.jar`가 필요하다. `./gradlew bootJar`를 하면 `build/libs/board-0.0.1-SNAPSHOT.jar`가 생긴다. **앱을 실행할 수 있는 하나의 압축 파일로 만들어 둔 것**이다. 이 jar와 Java만 있으면 어디서든 `java -jar`로 실행된다.

그럼 "jar를 만들고 + Java를 깔고 + 실행하는" 과정을 Dockerfile에 적으면 된다. 백엔드 폴더 맨 위에 `Dockerfile`을 새로 만든다.

```dockerfile
# backend/Dockerfile (강의 코드, 주석 일부 생략)

# ===== 빌드용: 소스 코드 → jar =====
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app

# 빌드 설정 파일만 먼저 복사. 잘 바뀌지 않는 것을 위에 두어야 캐시를 다시 쓸 수 있음
COPY gradlew build.gradle settings.gradle ./
COPY gradle ./gradle

# Windows에서 저장한 파일의 줄바꿈(CRLF)을 리눅스용으로 바꾸고, 실행 권한을 줌
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew

# 라이브러리 목록 확인. 위의 설정 파일이 바뀔 때만 다시 실행됨
RUN ./gradlew dependencies --no-daemon

# 자주 바뀌는 소스 코드는 아래에. 소스만 고치면 여기부터 다시 실행됨
COPY src ./src
RUN ./gradlew bootJar --no-daemon

# ===== 실행용: 이 부분만 최종 이미지가 됨 =====
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar

RUN mkdir uploads && chown 1000 uploads
USER 1000        # 관리자(root)가 아닌 일반 사용자로 실행. 공격당해도 피해가 작음

EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

이 짧은 파일 안에 세 가지 설계가 들어 있다.

#### ① 멀티 스테이지 빌드: JDK로 만들고 JRE로 실행한다

```mermaid
flowchart LR
    subgraph S1["1단계 build (버려짐)"]
        JDK["eclipse-temurin:21-jdk"] --> SRC["소스 + Gradle"] --> JAR["app.jar"]
    end
    subgraph S2["2단계 실행 (최종 이미지)"]
        JRE["eclipse-temurin:21-jre"] --> J2["app.jar 만 복사"]
    end
    JAR -->|"COPY --from=build"| J2
```

| 구분 | 빌드용 (1단계) | 실행용 (2단계, 최종) |
|------|---------------|---------------------|
| 베이스 | JDK (컴파일러 포함) | JRE (실행만) |
| 들어 있는 것 | 소스, Gradle, 라이브러리 캐시 | **jar 하나** |
| 최종 이미지에 | 포함 안 됨 | 포함 |

소스 코드와 Gradle 캐시가 최종 이미지에 남지 않아서 이미지가 작아지고, **소스 코드가 배포물에 섞여 나가지 않는다.**

#### ② 레이어 캐시: 잘 안 바뀌는 것을 위에

Docker는 Dockerfile의 명령 한 줄마다 **레이어**를 만들고, 바뀌지 않은 레이어는 다시 실행하지 않는다. 그래서 `build.gradle`(가끔 바뀜)을 먼저 복사해 의존성을 받고, `src`(자주 바뀜)는 나중에 복사한다. 코드 한 줄 고쳤다고 라이브러리를 처음부터 다시 받지 않는다.

#### ③ Windows 줄바꿈 함정

`RUN sed -i 's/\r$//' gradlew`가 왜 있는지 궁금했다. Windows에서 저장한 `gradlew`는 줄 끝이 CRLF(`\r\n`)라서, 리눅스 컨테이너 안에서 실행하면 `/bin/sh^M: bad interpreter` 같은 오류로 실패한다. 블로그 저장소에 커밋할 때마다 보던 "LF will be replaced by CRLF" 경고가 여기서 실제 문제가 된다.

### 4. .dockerignore: 빌드에 넣지 않을 것

이미지 빌드 시 **제외할 파일**을 적는 파일이다. `.gitignore`의 Docker 버전이다.

```text
# backend/.dockerignore (강의 코드)
.git
.gradle
.idea
build
uploads
out
.env
*.md
.github
deploy
compose.yaml
nginx.conf
```

| 이유 | 예 |
|------|-----|
| **속도 개선** | `build`, `.gradle`, `node_modules`처럼 큰 폴더를 Docker에 보내지 않는다 |
| **노출되면 안 되는 것** | `.env`(DB 비밀번호)가 이미지 안에 들어가면, 이미지를 받은 누구나 꺼내 볼 수 있다 |

프론트엔드도 같다. `node_modules`와 `.next`를 빼고, 컨테이너 안에서 `npm ci`로 다시 설치한다.

### 5. 프론트엔드 이미지: Next.js standalone

프론트엔드 Dockerfile도 같은 멀티 스테이지 구조다.

```dockerfile
# frontend/Dockerfile (강의 코드, 핵심만)
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci                                  # lock 파일 버전 그대로 설치
COPY . .
RUN mkdir -p public && npm run build

FROM node:24-alpine
WORKDIR /app
ENV NODE_ENV=production HOSTNAME=0.0.0.0 PORT=3000
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
USER node
CMD ["node", "server.js"]
```

`next.config.mjs`에 `output: "standalone"`을 넣으면 Next.js가 **실행에 필요한 파일만 모은 서버**를 만든다. `node_modules` 전체를 복사하지 않아도 된다. `HOSTNAME=0.0.0.0`은 "컨테이너 밖에서 오는 요청도 받는다"는 뜻이다. 기본값(localhost)이면 컨테이너 안에서만 접속된다.

### 6. 컨테이너끼리는 localhost가 아니다

강사님 그림에서 X 표시가 붙은 부분이다. 백엔드 컨테이너에서 DB 주소를 `localhost:3306`으로 적으면 **연결이 안 된다.**

```mermaid
flowchart LR
    subgraph ENGINE["Docker Engine (network: board_default)"]
        subgraph M["container: mysql"]
            DB["mysql :3306"]
        end
        subgraph B["container: backend"]
            SP["spring :8080"]
        end
    end
    SP -->|"mysql:3306 ✔"| DB
    SP -.->|"localhost:3306 ✘ (자기 자신)"| SP
```

컨테이너마다 자기만의 네트워크 공간이 있어서, 백엔드 컨테이너 안의 `localhost`는 **백엔드 컨테이너 자기 자신**이다. 거기엔 MySQL이 없다. 같은 Compose 네트워크 안에서는 **서비스 이름(`mysql`)이 주소**가 된다.

```yaml
SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/app   # localhost가 아니라 서비스 이름 mysql
```

### 7. Docker Compose: 네 개의 컨테이너를 명령 하나로

이제 백엔드, 프론트엔드, MySQL, nginx를 한 번에 띄운다. `docker run`을 네 번 치고 네트워크와 볼륨을 따로 만드는 대신, `compose.yaml` 하나에 적는다.

```yaml
# backend/compose.yaml (강의 코드, 주석 일부 생략)
name: board

services:
  nginx:                                    # AWS 의 ALB 역할
    image: nginx:alpine
    ports: ["80:80"]                        # 밖으로 열린 유일한 포트
    volumes: ["./nginx.conf:/etc/nginx/conf.d/default.conf:ro"]
    depends_on:
      frontend: { condition: service_started, restart: true }
      backend: { condition: service_started, restart: true }

  frontend:                                 # ports 없음 → nginx 를 거쳐야만 접속
    build: ../frontend

  backend:
    build: .
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/app
      SPRING_DATASOURCE_USERNAME: app
      SPRING_DATASOURCE_PASSWORD: "${DB_PASSWORD:?.env 파일에 DB_PASSWORD를 적어 주세요}"
      APP_ENV: "${APP_ENV:-local}"
    volumes: ["uploads:/app/uploads"]       # 첨부 사진 보관 (2일차에는 S3)
    depends_on:
      mysql: { condition: service_healthy } # MySQL 이 준비된 뒤에 켬

  mysql:                                    # AWS 의 RDS 역할. ports 없음 → 밖에서 접속 불가
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: app
      MYSQL_USER: app
      MYSQL_PASSWORD: "${DB_PASSWORD}"
      MYSQL_ROOT_PASSWORD: "${DB_PASSWORD}"
    volumes:
      - mysql-data:/var/lib/mysql           # 컨테이너를 지워도 DB 데이터가 남음
      - ./db/schema.sql:/docker-entrypoint-initdb.d/1-schema.sql:ro
      - ./db/data.sql:/docker-entrypoint-initdb.d/2-data.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uapp -p$$MYSQL_PASSWORD"]
      interval: 5s
      retries: 20

volumes:
  mysql-data:
  uploads:
```

```mermaid
flowchart LR
    U["브라우저<br/>localhost"] -->|":80"| NG["nginx"]
    subgraph NET["network: board_default"]
        NG -->|"/api/*"| BE["backend :8080"]
        NG -->|"/ 나머지"| FE["frontend :3000"]
        BE -->|"mysql:3306"| DB["mysql :3306"]
    end
    DB --- V1[("volume<br/>mysql-data")]
    BE --- V2[("volume<br/>uploads")]
```

키워드 6개가 이 파일 하나에 전부 들어 있다.

| 키워드 | compose.yaml에서 |
|--------|------------------|
| Dockerfile / image | `build: .`, `build: ../frontend`, `image: mysql:8.4` |
| container | `services:` 아래 4개 |
| volume | `mysql-data`, `uploads` (이름 있는 볼륨), `./nginx.conf` (내 PC 파일) |
| network | 따로 안 적어도 `board_default`가 생기고 서비스 이름이 주소가 된다 |
| compose | `docker compose up -d --build` 한 줄 |

설계에서 배운 점을 정리하면 이렇다.

- **밖으로 여는 포트는 nginx의 80 하나뿐이다.** frontend, backend, mysql에는 `ports:`가 없어서 외부에서 직접 접속할 수 없다. 가장 민감한 DB가 인터넷에 노출되지 않는다.
- **`depends_on` + `healthcheck`**: MySQL은 켜지고 나서도 준비되기까지 시간이 걸린다. 그냥 켜진 것(started)이 아니라 `mysqladmin ping`이 성공한(healthy) 뒤에 백엔드를 켠다.
- **볼륨 = 컨테이너와 격리된 별도의 저장소.** `docker compose down`으로 컨테이너를 지워도 DB 데이터는 `mysql-data`에 남는다. `down -v`를 해야 지워진다.
- **비밀번호는 `.env`에서**: `${DB_PASSWORD:?...}`는 값이 없으면 실행을 멈추고 안내 문구를 보여 준다. `.env`는 `.gitignore`와 `.dockerignore` 양쪽에 들어 있어서 GitHub에도, 이미지에도 들어가지 않는다. `application.yaml`에도 "공개 저장소에 올라가는 파일이므로 비밀번호와 서버 주소를 적지 않는다"고 적혀 있다.
- **`$$`**: Compose는 `$VAR`를 자기가 먼저 바꿔 버린다. `$$MYSQL_PASSWORD`로 써야 컨테이너 안의 셸에 `$MYSQL_PASSWORD`가 그대로 전달된다.

### 8. nginx: 주소를 보고 알맞은 컨테이너로 (리버스 프록시)

```nginx
# backend/nginx.conf (강의 코드, 주석 생략)
server {
    listen 80;
    client_max_body_size 10m;            # 기본 1MB 면 큰 사진 업로드 시 413
    proxy_set_header Host $http_host;

    location /api/ {
        proxy_pass http://backend:8080;  # 서비스 이름이 주소
    }
    location / {
        proxy_pass http://frontend:3000;
    }
}
```

브라우저 입장에서는 `localhost` 하나만 보인다. `/api/posts`는 Spring으로, 나머지는 Next.js로 간다. 프론트와 백엔드가 **같은 출처(origin)**가 되므로 CORS 설정도 필요 없다. 업로드 크기 제한을 nginx(10m), Spring(`max-file-size: 5MB`), 화면 세 곳에서 함께 맞춰야 한다는 점도 실무적인 디테일이었다.

### 9. 실행

```bash
docker compose up -d --build      # 이미지를 만들고 실행
docker compose logs -f backend    # 로그 보기
docker compose down               # 종료 (DB 데이터는 남음)
docker compose down -v            # 종료하고 DB 데이터도 삭제
```

## 결과 (Result)

### 1. 내 PC에 만들어진 이미지 (`docker images`, `docker history`로 확인)

수업 중에 만든 이미지가 내 PC에 남아 있어서 직접 들여다봤다. (2026-12-30 10:41 백엔드, 11:17 프론트엔드 빌드)

| 이미지 | 크기 | 베이스 | 앱이 추가한 레이어 |
|--------|------|--------|-------------------|
| `board-backend:latest` | 591MB | `eclipse-temurin:21-jre` (462MB) | `app.jar` **70.7MB** |
| `board-frontend:latest` | 293MB | `node:24-alpine` (244MB) | `.next/standalone` **36.6MB** + static 639kB |

`docker history board-backend`의 맨 위 레이어들이다.

```text
0B       CMD ["java" "-jar" "app.jar"]
0B       EXPOSE 8080/tcp
0B       USER 1000
12.3kB   RUN mkdir uploads && chown 1000 uploads
70.7MB   COPY /app/build/libs/*.jar app.jar
```

최종 이미지에는 **JDK(729MB)도, 소스 코드도, Gradle 캐시도 없다.** JRE 위에 jar 하나만 얹혀 있다. 멀티 스테이지 빌드가 의도대로 동작한 것을 레이어로 확인했다. jar가 70MB나 되는 건 2일차에 쓸 AWS SDK(S3)가 의존성에 들어 있기 때문으로 보인다.

`docker image inspect`로 실행 사용자도 확인했다. 백엔드는 `User=1000`, 프론트엔드는 `User=node`로, 둘 다 **root가 아닌 일반 사용자**로 실행된다.

### 2. Before / After

| 항목 | Before (오늘 전) | After (Docker 도입) |
|------|-----------------|---------------------|
| 다른 PC에서 실행 | JDK, Node, MySQL… 10단계를 수동으로 | Docker Engine만 설치 → 이미지 pull → `docker run` |
| 여러 프로그램 실행 | 터미널 탭 4개, 순서 기억 | `docker compose up -d --build` 한 줄 |
| DB 준비 | 직접 설치, 스키마 수동 실행 | 처음 실행 시 `schema.sql`, `data.sql` 자동 실행 |
| 비밀번호 | `application.yaml`에 직접 | `.env` → 환경 변수 (Git·이미지 모두 제외) |
| 외부 노출 | 앱마다 포트 열림 | nginx 80 하나만 |

### 3. 아직 남은 한계, 그리고 내일

강사님이 정리한 오늘의 한계는 이렇다. **보는 사람 컴퓨터에 여전히 Docker가 있어야 하고, 이미지를 받아서 실행해야 한다.** 그래서 내일은 AWS로 간다.

> AWS 컴퓨터를 임대하여 Linux 운영체제 설치 후, 해당 컴퓨터에 Docker Engine 설치, 이미지 파일을 임대한 컴퓨터에 push 해서 run

강의 코드 주석에는 오늘 띄운 컨테이너가 AWS에서 무엇이 되는지가 이미 적혀 있었다.

| 오늘 (Compose, 내 PC) | 내일 (AWS) |
|------------------------|-----------|
| nginx (리버스 프록시) | ALB (Application Load Balancer) |
| frontend 컨테이너 | 프론트엔드 EC2 |
| backend 컨테이너 | 백엔드 EC2 |
| mysql 컨테이너 | RDS |
| `uploads` 볼륨 | S3 |
| `.env` | Secrets Manager |

### 배운 점

- Docker의 핵심은 "가볍다"보다 **"어디서나 똑같다"**였다. 실행 환경까지 이미지에 넣으니 "내 컴퓨터에선 되는데"가 사라진다.
- Dockerfile은 명령 나열이 아니라 **설계**다. 멀티 스테이지(크기·보안), 레이어 순서(캐시), `USER`(권한), `.dockerignore`(비밀) 하나하나에 이유가 있다.
- 컨테이너 안의 `localhost`는 자기 자신이다. **컨테이너끼리는 서비스 이름으로** 부른다.
- 오늘 Compose로 짠 구조(프록시 → 앱 → DB, DB는 밖에 안 열기)가 그대로 AWS 아키텍처로 이어진다. 로컬에서 구조를 먼저 잡아 두는 이유를 알 것 같다.

## 더 학습하면 좋은 개념

- **컨테이너 vs 가상 머신(VM)** — 컨테이너는 호스트의 커널을 공유하고 프로세스만 격리한다(namespace, cgroup). VM보다 가볍고 빠른 이유이자, 커널을 공유해서 생기는 보안상 한계의 이유다.
- **이미지 레이어와 BuildKit 캐시 최적화** — `COPY` 순서 외에도 `--mount=type=cache`로 Gradle·npm 캐시를 빌드 사이에 재사용하는 방법이 있다. 빌드 시간을 크게 줄인다.
- **Spring Boot 레이어드 jar / Buildpacks** — jar를 의존성·애플리케이션 레이어로 쪼개 코드만 바뀌었을 때 70MB 전체가 아니라 몇 KB만 다시 올리는 방법. `bootBuildImage`로 Dockerfile 없이 이미지를 만들 수도 있다.
- **컨테이너 레지스트리 (Docker Hub, Amazon ECR)** — 내일 "이미지를 push"할 곳. 이미지 태그 전략(`latest` 대신 버전·커밋 해시)도 함께 보면 좋다.
- **12-Factor App의 Config 원칙** — 설정을 코드가 아니라 환경 변수로 주입하는 이유. 오늘 `.env`와 `SPRING_DATASOURCE_*`로 한 것의 바탕이 되는 원칙이다.

## 참고 자료

- [Docker 공식 문서 - Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker 공식 문서 - Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker 공식 문서 - Build cache (레이어 캐시)](https://docs.docker.com/build/cache/)
- [Docker 공식 문서 - .dockerignore](https://docs.docker.com/build/concepts/context/#dockerignore-files)
- [Docker 공식 문서 - Compose file reference](https://docs.docker.com/reference/compose-file/)
- [Docker 공식 문서 - Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)
- [Docker 공식 문서 - Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Spring Boot 공식 문서 - Efficient Container Images](https://docs.spring.io/spring-boot/reference/packaging/container-images/efficient-images.html)
- [Next.js 공식 문서 - output: standalone](https://nextjs.org/docs/app/api-reference/config/next-config-js/output)
- [nginx 공식 문서 - ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
