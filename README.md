# High Traffic Board

Spring Boot 기반의 게시판 서비스로, 게시글/댓글 CRUD 외에도 Redis 캐시, RabbitMQ 비동기 처리, MongoDB·Elasticsearch 검색 파이프라인 등 고트래픽 환경에서의 확장성을 실험하기 위한 프로젝트입니다. 개발 및 테스트에 필요한 데이터 스토어와 로그 수집 스택은 `docker-compose.yml` 하나로 올릴 수 있도록 구성되어 있습니다.

## 주요 기능
- **게시판/게시글 API**: 게시판별 게시글 작성, 조회(무한 스크롤), 수정, 삭제 및 키워드 검색 기능 제공. 댓글까지 합쳐 단건 조회 시 `CompletableFuture`로 비동기 처리.
- **광고/공지/디바이스 관리**: 광고 등록 및 조회, 공지 작성, 사용자 디바이스 등록 등 운영 도메인 API 제공.
- **캐싱과 메시징**: `ConcurrentLruCache`와 Redis로 게시글 캐싱을 하고, RabbitMQ를 통해 비동기 메시지를 보낼 수 있도록 준비.
- **다중 스토어**: 관계형 데이터는 MySQL, 추가 분석 데이터는 MongoDB와 Elasticsearch에 적재. Logstash 파이프라인으로 MySQL 광고 조회 통계를 주기적으로 Elasticsearch에 동기화.
- **보안 및 문서화**: JWT 기반 인증 키가 기본 설정되어 있으며, SpringDoc(OpenAPI)으로 API 스키마/Swagger UI를 제공합니다.

## 기술 스택
- Java 17, Spring Boot 3.5
- 데이터: MySQL, Redis, MongoDB
- 메시징/배치: RabbitMQ, Spring Batch
- 검색/관측: Elasticsearch, Kibana, Logstash
- 빌드/도구: Gradle, Docker Compose, SpringDoc OpenAPI

## 빠른 시작
1. **필수 도구 설치**: JDK 17, Docker(Compose 포함).
2. **인프라 기동**
   ```bash
   docker-compose up -d mysql redis mongodb rabbitmq elasticsearch kibana logstash
   ```
   - 기본 계정 및 포트는 `application.yaml`과 `docker-compose.yml`에 정의되어 있습니다 (예: MySQL `board-user/user1234!`, Redis `6379`, RabbitMQ 관리 콘솔 `15672`).
   - Logstash는 `docker/logstash/pipeline/logstash.conf`에 따라 1분마다 MySQL `ad_view_stat` 테이블을 읽어 Elasticsearch `ad_view_stat` 인덱스로 전송합니다.
3. **애플리케이션 실행**
   ```bash
   ./gradlew bootRun
   ```
   - 최초 실행 시 Gradle이 다운로드되지 않는 환경이라면 사전 설치된 Gradle(8.14.x 호환)을 사용하거나, 내부 네트워크에서 wrapper가 접속 가능하도록 설정하세요.
4. **API 문서 확인**: 애플리케이션 기동 후 `http://localhost:8080/swagger-ui.html`에서 Swagger UI 확인. OpenAPI 스펙은 `/v3/api-docs`에서 확인 가능합니다.

## 설정
기본 애플리케이션 설정은 `src/main/resources/application.yaml`에 정의되어 있습니다. 주요 항목은 다음과 같습니다.
- 데이터베이스: `jdbc:mysql://localhost:3306/board` (유저 `board-user` / 패스워드 `user1234!`)
- Redis: `localhost:6379`
- MongoDB: `mongodb://localhost:27017/high-traffic-board`
- RabbitMQ: `board-user/user1234!` @ `localhost:5672`
- Elasticsearch: `http://localhost:9200` (user `elastic` / `test1234`)
- JWT: 예제용 RSA 키 쌍과 액세스/리프레시 만료 시간(`24h`)

환경에 맞게 위 값을 수정하거나, JVM 실행 시 `--spring.config.additional-location` 플래그를 사용해 별도 설정 파일을 참조하도록 구성할 수 있습니다.

## 테스트
`./gradlew test`로 단위 테스트를 실행할 수 있습니다. Gradle wrapper가 인터넷에 접근하지 못하는 환경에서는 사전에 Gradle을 설치하거나 사내 미러를 사용해 주세요.

## Elasticsearch/Kibana 인증서 작업(선택)
보안 연결이 필요한 환경이라면 기존 OpenSSL 스크립트를 참고해 자체 서명 CA와 Elasticsearch/Kibana용 인증서를 생성할 수 있습니다. 단계별 명령은 아래를 따라 `certs/` 디렉터리에 키/CSR/CRT를 생성한 뒤, Compose 서비스의 SSL 설정 주석을 해제해 사용하세요.
1. CA 생성
2. `elasticsearch`와 `kibana` 도메인을 포함하는 인증서 생성
3. Kibana 시스템 유저 비밀번호 재설정 (`bin/elasticsearch-reset-password ...`)

자세한 명령 예시는 기존 README의 절차를 유지해 파일 하단에 남겨두었습니다.

---

### OpenSSL 예제 명령
(필요 시 인증서를 직접 생성할 때 사용)

#### 0) 작업 디렉토리
```bash
mkdir -p certs
cd certs
```

#### 1) CA 생성
```bash
openssl req -x509 -new -nodes -sha256 -days 3650 \
  -keyout ca.key \
  -out ca.crt \
  -subj "/CN=MyCA"
```

#### 2) Elasticsearch 인증서 (SAN=localhost, elasticsearch)
OpenSSL 설정 파일
```bash
cat > openssl-es.cnf <<'EOS'
[ req ]
default_bits       = 4096
distinguished_name = dn
req_extensions     = v3_req
prompt             = no

[ dn ]
CN = elasticsearch

[ v3_req ]
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = elasticsearch
DNS.2 = localhost
EOS
```

키/CSR/CRT 생성
```bash
openssl req -new -newkey rsa:4096 -nodes \
  -keyout es.key \
  -out es.csr \
  -config openssl-es.cnf

openssl x509 -req -in es.csr \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out es.crt -days 365 -sha256 \
  -extfile openssl-es.cnf -extensions v3_req
```

#### 3) Kibana 인증서 (SAN=localhost, elasticsearch)
OpenSSL 설정 파일
```bash
cat > openssl-kibana.cnf <<'EOS'
[ req ]
default_bits       = 4096
distinguished_name = dn
req_extensions     = v3_req
prompt             = no

[ dn ]
CN = kibana

[ v3_req ]
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = kibana
DNS.2 = localhost
DNS.3 = elasticsearch
EOS
```

키/CSR/CRT 생성
```bash
openssl req -new -newkey rsa:4096 -nodes \
  -keyout kibana.key \
  -out kibana.csr \
  -config openssl-kibana.cnf

openssl x509 -req -in kibana.csr \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out kibana.crt -days 365 -sha256 \
  -extfile openssl-kibana.cnf -extensions v3_req
```

#### 4) kibana_system 유저 패스워드 재설정 - URL을 SAN에 맞게 강제
```bash
# ES 컨테이너 안에서 실행
bin/elasticsearch-reset-password -u kibana_system --url https://localhost:9200 -i
bin/elasticsearch-reset-password -u kibana_system --url http://localhost:9200 -i
# 또는
bin/elasticsearch-reset-password -u kibana_system --url https://elasticsearch:9200 -i
```
