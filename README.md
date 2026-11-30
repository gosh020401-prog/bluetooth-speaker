# bluetooth-speaker

Jetson에서 방송하는 음악을 ESP32 스피커로 재생하고, 조이스틱과 버튼으로 제어하는 프로젝트입니다.

| 개발 시기 | 내 역할 |
| --- | --- |
| 2026.10 (저장소 작업 기록 기준) | MySQL DB 설계 · ESP32 조이스틱 컨트롤러 |

## 1. 개요·목표

### 프로젝트 목표

* Jetson 서버의 음원을 같은 네트워크에 연결된 ESP32 스피커로 전송
* 조이스틱과 버튼을 이용한 음량 조절, 재생 및 일시정지 기능 구현
* 웹 회원 계정과 스피커 연결 기능 구현

### 주제 선정 이유

* 서버에 저장된 음악을 스피커에서 바로 듣고, 기기에서 음량과 재생을 조절하기 위해 선정했습니다.
* 여러 스피커에서 각각의 기기 ID를 확인하고 웹 계정에 연결하는 기능이 필요했습니다.

## 2. 팀과 역할

| Name | ROLE |
| --- | --- |
| **고승환 (본인)** | MySQL 기반 회원·기기·요금제·음원 테이블 및 키 관계 설계<br>기기 등록·조회, 요금제 변경, 음원 메타데이터 관리를 위한 C API 작성<br>ESP32 조이스틱 음량 조절 및 버튼 재생·일시정지 컨트롤러 구현 |
| 팀 전체 | Jetson 스트리밍 서버, 웹 회원·기기 관리, ESP32 오디오 출력 및 LCD 상태 표시 연동 |

## 3. 시스템 구성

### 주요 파일 및 기능

* **[`server.c`](server.c)** — 스트리밍 서버 실행 및 초기화
* **[`tcp_server.c`](src/tcp_server.c)** — 음원 디코딩, TCP 접속 제어 및 오디오 전송
* **[`DB/`](DB)** · **[`db_api.h`](header/db_api.h)** — 기기·요금제·음원 데이터 관리
* **[`music_controller_ino.ino`](esp32/music_controller_ino/music_controller_ino.ino)** — 조이스틱·버튼 입력 처리 및 LCD 갱신
* **[`WEB/`](WEB)** — 웹 회원가입, 로그인 및 기기 연결

### 시스템 구성도

```mermaid
flowchart LR
    WEB[웹 브라우저] -->|회원가입, 로그인, 기기 ID 입력| WEBAPP[Jetson 웹 서버]
    WEBAPP <--> DB[(회원, 기기, 요금제, 음원 DB)]
    DB -->|음원 목록과 파일 경로| STREAM[Jetson 스트리밍 서버]
    MP3[MP3 파일] -->|FFmpeg PCM 변환| STREAM
    STREAM -->|Wi-Fi / TCP 오디오| ESP[ESP32]
    ESP -->|TCP 재생 제어 요청| STREAM
    INPUT[조이스틱과 버튼] --> ESP
    ESP -->|I2S| AMP[MAX98357A와 스피커]
    ESP -->|I2C| LCD[16x2 LCD]
```

### 개발환경 - 하드웨어

| 부품 | 역할 |
| --- | --- |
| Jetson | Linux에서 스트리밍 서버와 웹 서버 실행 |
| ESP32 | Wi-Fi 접속, TCP 오디오 수신, 조이스틱·버튼 입력 처리 |
| 조이스틱·버튼 | ADC와 디지털 입력을 이용한 사용자 조작 |
| 16×2 LCD | 재생 상태, 곡 제목, 볼륨 및 기기 ID 표시 |
| MAX98357A·스피커 | I2S로 전달된 PCM 신호 출력 |

### 개발환경 - 소프트웨어

| 구분 | 기술 |
| --- | --- |
| 서버 | C, Linux, POSIX 스레드, TCP 소켓, `epoll`, FFmpeg |
| 펌웨어 | C++, Arduino ESP32, FreeRTOS, ADC, I2S, I2C |
| 데이터베이스 | MySQL 계열 SQL, MariaDB C Connector, 기본키·외래키 |
| 웹 | C HTTP 서버, HTML, JavaScript |

<details>
<summary><strong>데이터베이스와 스트리밍 서버 모듈</strong></summary>

### 데이터베이스 구성

| 테이블 | 저장 데이터 | 사용처 |
| --- | --- | --- |
| `Member` | 회원 ID와 로그인 정보 | 회원 식별 및 기기 소유자 연결 |
| `Device` | 기기 ID, 소유 회원, 요금제, 사용 상태 | 기기 조회 및 회원 계정 연결 |
| `Plan` | 요금제 이름, 코덱 및 설정 비트레이트 | `BASE`와 `PREMIUM` 관리 |
| `Song` | 제목, 파일 경로, 코덱, 재생 시간, 크기, 체크섬 | 스트리밍 서버가 재생할 파일 조회 |

`Device.member_id`는 `Member`와, `Device.plan_name`은 `Plan`과 연결합니다. 음원 파일은 서버에 보관하고, DB에는 파일 경로와 메타데이터를 저장합니다. `Plan`의 MP3 비트레이트는 요금제 정보이며, 스트리밍 서버는 MP3를 PCM으로 변환해 전송합니다.

### 스트리밍 서버 모듈

| 소스·헤더 | 역할 | 빌드 산출물 |
| --- | --- | --- |
| [`src/signal_util.c`](src/signal_util.c), [`header/signal_util.h`](header/signal_util.h) | `SIGINT` 처리와 종료 요청 플래그 관리 | `build/libsignal_util.a` |
| [`src/file_util.c`](src/file_util.c), [`header/file_util.h`](header/file_util.h) | 디렉터리 조회 및 파일 목록 가공 | `build/libfile_util.a` |
| [`src/tcp_server.c`](src/tcp_server.c), [`header/tcp_server.h`](header/tcp_server.h) | TCP 접속·제어, 음원 디코딩 및 오디오 프레임 송신 | `build/libtcp_server.a` |
| [`src/tcp_interface.c`](src/tcp_interface.c), [`header/tcp_interface.h`](header/tcp_interface.h) | 16바이트 공통 헤더와 메시지별 페이로드 직렬화·파싱 | `build/libtcp_interface.a` |
| [`DB/`](DB), [`header/db_api.h`](header/db_api.h) | DB 연결·조회, 기기·요금제·음원 데이터 관리 | `build/libdb_admin.a` |
| [`server.c`](server.c) | 포트 인자 처리, 서버 초기화 및 종료 | `build/server` |

</details>

## 4. 동작 방식

본 시스템은 **DB 음원 조회 → FFmpeg PCM 변환 → Wi-Fi/TCP 전송 → ESP32 오디오 출력** 순서로 동작합니다.

### 1. 음원 조회 및 PCM 변환

* DB의 `Song` 테이블에서 MP3 파일 경로를 조회합니다.
* FFmpeg로 MP3를 44.1 kHz·16비트 스테레오 PCM으로 변환합니다.

### 2. TCP 음원 전송

* ESP32가 서버에 연결되면 `CONNECT_ACK`로 PCM 형식을, `NOW_PLAYING`으로 현재 곡 정보를 받습니다.
* 오디오 생산 스레드가 20 ms 단위로 PCM을 준비하면, TCP 제어 스레드가 재생 중인 기기에 `AUDIO_DATA`를 전송합니다.

### 3. ESP32 오디오 출력

* 수신한 PCM을 링 버퍼에 저장하고 조이스틱으로 설정한 음량을 적용합니다.
* I2S를 통해 MAX98357A와 스피커로 오디오를 출력합니다.

### 조작 방법

| 입력 | 동작 |
| --- | --- |
| 조이스틱 상하 | ESP32에서 PCM 음량을 높이거나 낮춥니다. |
| 재생 버튼 | `PAUSE_REQ` 또는 `RESUME_REQ`를 보냅니다. 재개 시 서버의 현재 방송 시점부터 재생합니다. |
| 연결 버튼 | 스트리밍 서버에 연결하거나 연결을 해제합니다. |
| 기기 ID 버튼 | LCD에 기기 ID를 표시하거나 표시를 닫습니다. |
| 웹에서 로그인 후 기기 ID 입력 | DB에 등록된 스피커를 회원 계정에 연결합니다. |

## 5. 실행 방법

### Jetson/Linux 스트리밍 서버

1. `epoll`·`eventfd`를 지원하는 Linux 환경에 C11 컴파일러, GNU Make, `ar`, FFmpeg, MariaDB 및 MariaDB C 개발 라이브러리(`mariadb_config`)를 준비합니다.
2. [`speaker_stream.sql`](speaker_stream.sql)의 테이블 정의를 참고해 실습용 DB를 구성합니다. `Song`에는 서버에서 열 수 있는 MP3 경로를, `Device`에는 스피커 LCD에 표시된 기기 ID를 등록합니다.
3. [`src/tcp_server.c`](src/tcp_server.c)의 DB 접속 설정을 맞추고, 저장소 루트에서 빌드 및 실행합니다.

```sh
make
./build/server 9000
```

<details>
<summary><strong>Makefile 옵션 및 빌드 산출물</strong></summary>

| 명령 | 동작 |
| --- | --- |
| `make` / `make all` / `make server` | 필요한 정적 라이브러리와 `build/server` 빌드 |
| `make libs` | 정적 라이브러리만 빌드 |
| `make -j4` | 빌드 작업을 최대 4개까지 병렬 실행 |
| `make CC=gcc` | C 컴파일러를 GCC로 지정 |
| `make clean` | Makefile에 지정된 빌드 산출물 정리 |

모듈별 오브젝트를 `ar rcs`로 정적 라이브러리에 묶고 서버 실행 파일에 링크합니다. `-MMD -MP`로 기록한 헤더 의존성은 후속 빌드에서 사용합니다.

</details>

### ESP32 스피커

1. Arduino IDE에서 [`esp32/music_controller_ino/`](esp32/music_controller_ino)의 `music_controller_ino.ino`를 열고 ESP32 보드를 선택합니다.
2. `network_connection.ino`의 네트워크 설정과 서버 주소·포트를 맞춥니다.
3. 스케치를 업로드한 뒤 LCD와 시리얼 모니터에서 연결 상태를 확인합니다. 스피커 출력과 볼륨·재생 버튼을 확인합니다.

### 웹 회원·기기 관리

MariaDB C 개발 라이브러리와 `libcrypt`가 설치된 Linux에서 실행합니다. `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` 환경 변수를 설정합니다. 웹 서버는 `WEB` 디렉터리를 기준으로 화면 파일을 읽습니다.

```sh
cd WEB
make
./web_server 8080
```

같은 네트워크의 브라우저에서 `http://<Jetson-IP>:8080`에 접속합니다. 로그인 후 스피커 LCD의 기기 ID를 입력합니다.

## 6. 시행착오와 해결

| 시행착오 | 원인 | 해결방안 |
| --- | --- | --- |
| **DB와 펌웨어의 기기 ID 형식 불일치** | DB는 36자 UUID, ESP32와 TCP 서버는 8바이트 정수 ID 사용 | `Device.device_uuid`를 `VARCHAR(36)`로 변경하고, 서버와 웹의 조회 단계에서 ID를 십진 문자열로 변환합니다. 일부 DB 관리 API의 길이 검증 통일은 후속 작업으로 남았습니다. |
| **조이스틱 중립 위치에서 음량이 바뀔 수 있는 문제** | 조이스틱을 놓았을 때도 ADC 입력값에 편차가 발생 | 시작 시 ADC 샘플로 중립값을 구하고 입력값을 평활화합니다. 중립값 주변에 데드존을 적용해 음량을 유지합니다. |
| **분할 수신 또는 연속 수신된 TCP 응답의 프레임 구분** | 한 번에 수신한 바이트 범위와 메시지 경계가 다를 수 있음 | 16바이트 헤더와 페이로드 길이를 기준으로 프레임을 조립합니다. [`파서 코드`](esp32/music_controller_ino/speaker_protocol.cpp) · [`검증 코드`](tests/test_speaker_protocol.cpp) |

## 7. 결과·배운 점

### 프로젝트 결과

* Jetson 서버와 ESP32 간 음원 전송 및 스피커 재생 구현
* 조이스틱 음량 조절, 재생·일시정지 및 LCD 상태 표시 구현
* 웹에서 회원 계정과 스피커 연결 구현

### 검증

저장소의 단위 테스트 세 개를 macOS에서 빌드해 통과를 확인했습니다.

| 테스트 | 확인 범위 |
| --- | --- |
| [`test_pcm_ring.cpp`](tests/test_pcm_ring.cpp) | PCM 버퍼의 쓰기·읽기 및 경계 동작 |
| [`test_pcm_volume.cpp`](tests/test_pcm_volume.cpp) | PCM 음량 조절 연산 |
| [`test_speaker_protocol.cpp`](tests/test_speaker_protocol.cpp) | TCP 응답 프레임의 분할·연속 수신 시 파싱 |

### 동작 설정과 성능 측정

| 항목 | 코드 설정값 |
| --- | --- |
| PCM 형식 | 44.1 kHz · 16비트 · 스테레오 |
| 서버 오디오 프레임 간격 | 20 ms |
| ESP32 PCM 링 버퍼 | 32 KiB |
| ESP32 재생 전 초기 버퍼 | 8 KiB |

실보드 재생 지연 및 끊김 횟수는 저장소에 측정 기록이 없습니다.

### 개발 후기

DB를 설계하면서 테이블 관계와 함께 펌웨어와 서버가 사용할 기기 ID 형식도 맞춰야 한다는 점을 배웠습니다. 조이스틱 컨트롤러를 작성하면서 ADC 중립값 보정과 데드존을 적용하는 방법을 익혔습니다. 이 과정에서 스피커의 버튼 입력이 TCP 제어 메시지를 거쳐 재생 상태에 반영되는 흐름을 경험했습니다.
