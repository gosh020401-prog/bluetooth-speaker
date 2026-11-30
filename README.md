# bluetooth-speaker

**Jetson이 방송하는 음악을 ESP32 스피커에서 재생하고, 조이스틱과 버튼으로 제어하는 프로젝트.**

| 개발 시기 | 내 역할 |
| --- | --- |
| 2026.10 (저장소 작업 기록 기준) | MySQL DB 설계 · ESP32 조이스틱 컨트롤러 |

## 1. 개요·목표

한 서버에서 같은 네트워크의 여러 스피커로 현재 재생 중인 곡을 방송하는 것이 목표였다. Jetson이 MP3를 PCM으로 변환해 **Wi-Fi/TCP**로 보내고, ESP32가 오디오를 출력한다. 사용자는 스피커의 볼륨과 재생을 직접 제어하고, 웹에서 자신의 계정에 기기를 연결할 수 있다.

## 2. 팀과 역할

| 담당 | 역할 | 구현 내용 |
| --- | --- | --- |
| **고승환 (본인)** | **MySQL DB** | 회원·기기·요금제·음원 테이블과 키 관계를 설계했다. 기기 등록·조회, 요금제 변경, 음원 메타데이터 관리를 위한 C API를 작성했다. [`DB/`](DB) · [`db_api.h`](header/db_api.h) |
| **고승환 (본인)** | **ESP32 컨트롤러** | 조이스틱 상하 입력을 볼륨 조절로, 버튼 입력을 재생·일시정지로 연결했다. [`컨트롤러 코드`](esp32/music_controller_ino/music_controller_ino.ino) |
| 팀 전체 | 시스템 통합 | Jetson 스트리밍 서버, 웹 회원·기기 관리, ESP32 오디오 출력과 LCD 상태 표시를 연동했다. [`서버`](src) · [`웹`](WEB) · [`펌웨어`](esp32) |

## 3. 시스템 구성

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

### 하드웨어

| 부품 | 역할 |
| --- | --- |
| Jetson | Linux에서 스트리밍 서버와 웹 서버 실행 |
| ESP32 | Wi-Fi 접속, TCP 오디오 수신, 조이스틱·버튼 입력 처리 |
| 조이스틱·버튼 | ADC와 디지털 입력을 이용한 사용자 조작 |
| 16×2 LCD | 재생 상태, 곡 제목, 볼륨 및 기기 ID 표시 |
| MAX98357A·스피커 | I2S로 전달된 PCM 신호 출력 |

### 사용 기술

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

`Device.member_id`는 `Member`와, `Device.plan_name`은 `Plan`과 연결된다. 음원 파일은 서버 파일 시스템에 보관하고, DB에는 경로와 메타데이터를 저장한다. `Plan`의 MP3 비트레이트는 요금제 정보다. 스트리밍 서버는 MP3를 PCM으로 디코딩해 전송한다.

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

### 음원 전송 흐름

1. 서버는 DB의 `Song`에서 MP3 경로를 읽고 FFmpeg로 44.1 kHz·16비트 스테레오 PCM으로 변환한다.
2. ESP32가 접속하면 서버는 `CONNECT_ACK`로 PCM 형식을 알리고 `NOW_PLAYING`으로 현재 곡 정보를 제공한다.
3. 오디오 생산 스레드가 PCM을 20 ms 단위로 준비한다. TCP 제어 스레드는 재생 중인 기기에 `AUDIO_DATA` 프레임을 전송한다.
4. ESP32는 수신한 PCM을 링 버퍼에 쌓고 음량을 적용한 뒤, I2S를 통해 MAX98357A와 스피커로 출력한다.

### 조작 방법

| 입력 | 동작 |
| --- | --- |
| 조이스틱 상하 | ESP32에서 PCM 음량을 높이거나 낮춘다. |
| 재생 버튼 | `PAUSE_REQ` 또는 `RESUME_REQ`를 보낸다. 재개 시 서버의 현재 방송 시점부터 재생한다. |
| 연결 버튼 | 스트리밍 서버에 연결하거나 연결을 해제한다. |
| 기기 ID 버튼 | LCD에서 기기 ID 표시를 켜거나 끈다. |
| 웹에서 로그인 후 기기 ID 입력 | DB에 등록된 스피커를 회원 계정에 연결한다. |

## 5. 실행 방법

### Jetson/Linux 스트리밍 서버

1. `epoll`·`eventfd`를 지원하는 Linux 환경에 C11 컴파일러, GNU Make, `ar`, FFmpeg, MariaDB 및 MariaDB C 개발 라이브러리(`mariadb_config`)를 준비한다.
2. [`speaker_stream.sql`](speaker_stream.sql)의 테이블 정의를 참고해 실습용 DB를 준비한다. `Song`에는 서버에서 접근 가능한 MP3 파일 경로를 등록하고, `Device`에는 스피커 LCD에 표시된 기기 ID를 등록한다.
3. [`src/tcp_server.c`](src/tcp_server.c) 상단의 DB 접속 설정을 실행 환경에 맞춘 뒤 저장소 루트에서 빌드하고 실행한다.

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

빌드는 모듈별 오브젝트를 `ar rcs`로 정적 라이브러리에 묶고 서버 실행 파일에 링크한다. `-MMD -MP`로 기록한 헤더 의존성은 Makefile에서 다시 읽어 후속 빌드에 사용한다.

</details>

### ESP32 스피커

1. Arduino IDE에서 [`esp32/music_controller_ino/`](esp32/music_controller_ino)의 `music_controller_ino.ino`를 열고 ESP32 보드를 선택한다.
2. `network_connection.ino`의 네트워크 설정과 서버 주소·포트를 맞춘다.
3. 스케치를 업로드한 뒤 LCD와 시리얼 모니터에서 서버 연결 상태를 확인한다. 스피커 출력과 볼륨·재생 버튼의 동작을 확인한다.

### 웹 회원·기기 관리

MariaDB C 개발 라이브러리와 `libcrypt`가 설치된 Linux에서 실행한다. `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` 환경 변수를 실행 환경에 맞춘 뒤, 저장소 루트에서 다음 명령을 실행한다.

```sh
cd WEB
make
./web_server 8080
```

같은 네트워크의 브라우저에서 `http://<Jetson-IP>:8080`에 접속한다. 로그인 후 스피커 LCD의 기기 ID를 입력한다.

## 6. 시행착오와 해결

| 문제 | 원인 | 해결 |
| --- | --- | --- |
| 서버가 보낸 기기 ID와 DB의 등록 키 형식이 달랐다. | DB는 36자 UUID를 기준으로 설계했고, ESP32와 TCP 서버는 8바이트 정수 ID를 사용했다. | `Device.device_uuid`를 `VARCHAR(36)`로 바꾸고, 서버와 웹에서 정수 ID를 십진 문자열로 변환해 조회 기준을 맞췄다. 일부 DB 관리 API의 길이 검증을 통일하는 작업은 남아 있다. |
| 조이스틱 중립 위치의 미세한 편차가 음량 변화로 이어질 수 있었다. | 조이스틱을 놓아도 ADC 값이 일정하지 않다. | 시작 시 ADC 샘플로 중립값을 구하고 입력값을 평활화했다. 중립값 주변에 데드존을 두어 그 범위 안에서는 음량을 유지한다. |
| TCP 응답이 나뉘거나 붙어서 도착해도 개별 프레임을 복원해야 했다. | TCP에서는 한 번의 송신과 한 번의 수신에 담기는 바이트 범위가 달라질 수 있다. | ESP32 수신부에서 16바이트 헤더와 페이로드 길이를 기준으로 프레임을 조립한다. [`파서 코드`](esp32/music_controller_ino/speaker_protocol.cpp) · [`검증 코드`](tests/test_speaker_protocol.cpp) |

## 7. 결과·배운 점

### 결과 및 검증

스피커의 **음원 재생, 볼륨 조절, 일시정지·재개**와 웹의 **회원·기기 연결**을 구현했다. 저장소의 단위 테스트 세 개를 macOS에서 빌드해 통과를 확인했다.

| 테스트 | 확인 범위 |
| --- | --- |
| [`test_pcm_ring.cpp`](tests/test_pcm_ring.cpp) | PCM 버퍼 쓰기·읽기와 경계 동작 |
| [`test_pcm_volume.cpp`](tests/test_pcm_volume.cpp) | PCM 음량 조절 연산 |
| [`test_speaker_protocol.cpp`](tests/test_speaker_protocol.cpp) | TCP 응답 프레임의 분할·연속 수신 시 파싱 |

### 동작 설정과 성능 측정

| 항목 | 코드 설정값 |
| --- | --- |
| PCM 형식 | 44.1 kHz · 16비트 · 스테레오 |
| 서버 오디오 프레임 간격 | 20 ms |
| ESP32 PCM 링 버퍼 | 32 KiB |
| ESP32 재생 전 초기 버퍼 | 8 KiB |

저장소에서 확인할 수 있는 실보드 재생 지연과 끊김 횟수의 측정 기록은 없다.

### 배운 점

- DB의 기본키와 외래키를 설계할 때 펌웨어와 서버가 사용하는 기기 ID 형식까지 확인해야 한다는 점을 배웠다.
- 조이스틱 ADC 입력에서 중립값을 보정하고 데드존을 적용하는 방법을 익혔다.
- 기기 입력, TCP 제어 메시지, I2S 오디오 출력이 하나의 재생 흐름으로 연결되는 과정을 경험했다.
