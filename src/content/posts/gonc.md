---
title: 'gonc: OpenBSD nc 호환 Go netcat 개편기'
description: '3년 넘게 묵혀 둔 go-nc 저장소를 OpenBSD nc 호환 Go netcat 도구 gonc로 개편한 기록입니다.'
pubDatetime: 2026-12-06T02:40:00+09:00
tags:
  - gonc
  - go
  - netcat
  - cli
---

3년 전쯤 [opencoff/go-nc](https://github.com/opencoff/go-nc)에서 출발해 잠깐 손대 두었던 저장소가 하나 있었습니다. 당시에는 300줄짜리 단일 파일에 TCP 연결과 대기 정도만 겨우 들어 있는 상태였고 그 뒤로 오랫동안 그대로 묵혀 두었어요. 이번에 저장소 이름을 [gonc](https://github.com/jongho/gonc)으로 바꾸고 바닥부터 다시 정리해 `v1.0.1`까지 릴리스했습니다.

## 왜 다시 손봤나

예전 코드를 다시 꺼내 돌려 보니 실사용하기에는 어긋나는 부분이 꽤 많았습니다. 주소 인자를 `host:port` 형식 하나만 받아서 평소 손에 익은 `nc host port`나 `nc -l -p 9090` 같은 명령이 아예 동작하지 않았어요. 거기다 체크섬(`-c`), 통계(`-s`), hexdump(`-x`) 같은 짧은 옵션들이 OpenBSD `nc`의 출발지 주소(`-s`)나 프록시(`-x`) 옵션과 겹쳤습니다.

동작 자체에도 치명적인 버그가 섞여 있었습니다. `stdin`이 끝나도 소켓 쓰기 쪽을 닫지 않아서 파이프로 데이터를 보내면 양쪽이 서로 기다리며 끝나지 않았고 통계와 체크섬 문자열을 `stdout`에 그대로 출력해 버려 리디렉션으로 받은 파일 끝이 깨지곤 했습니다.

그래서 개편 방향을 단순하게 잡았습니다. 짧은 옵션과 종료 규칙, 종료 코드는 가급적 OpenBSD `nc`를 그대로 따르기로 했어요. 대신 `gonc`만의 기능인 체크섬과 통계, hexdump는 충돌하지 않게 `--checksum`, `--stats`, `--hexdump` 같은 긴 옵션으로 빼고 모든 부가 출력은 `stderr`로만 보내 `stdout`으로 나가는 원본 스트림을 절대 건드리지 않도록 정리했습니다.

## 지금 할 수 있는 것

Go 1.24 표준 라이브러리를 중심으로 작성했고 외부 의존성은 옵션 파싱에 쓰는 `spf13/pflag` 하나뿐입니다. `CGO_ENABLED=0`으로 빌드해 단일 바이너리로 배포하므로 패키지 관리자가 없거나 도구가 부족한 최소 컨테이너 환경에서도 파일 하나만 복사해서 바로 실행할 수 있습니다.

기본적인 TCP와 UDP(`-u`), 유닉스 도메인 소켓(`-U`)은 물론이고 연속 대기(`-lk`), 포트 범위 검사(`-z`), 유휴 시간 제한(`-w`), `stdin` EOF 시 half-close(`-N`), CRLF 변환(`-C`) 같은 OpenBSD `nc` 주요 옵션을 대부분 지원합니다. SOCKS4·4A·5와 HTTP CONNECT 프록시(`-x`, `-X`, `-P`)도 들어 있고 소켓 버퍼 크기(`-I`, `-O`)나 IP TOS·TTL(`-T`, `-M`) 조정도 가능합니다. 프록시 비밀번호는 명령줄에 남기지 않도록 환경 변수 `GONC_PROXY_PASSWORD`로 받게 해 두었어요.

종료 코드도 스크립트에서 쓰기 편하게 맞췄습니다. 정상 종료는 `0`, 연결 실패나 오류는 `1`을 돌려주고 `SIGINT`나 `SIGTERM`으로 중단하면 통계와 체크섬을 출력한 뒤 각각 `130`과 `143`으로 끝납니다.

## 실무에서 편하게 쓰는 예제

`stdout`에는 순수 데이터만 나가고 부가 정보는 전부 `stderr`로 분리되어 있어서 파이프라인에 끼워 넣기 좋습니다.

### 1. 임시 파일 없이 디렉터리 전송과 무결성 확인

`tar` 스트림을 그대로 넘기면서 양쪽에서 SHA-256 체크섬과 전송 속도를 바로 비교할 수 있습니다.

```bash
# 수신 측 (받자마자 압축 해제)
gonc -l -p 9090 --checksum --stats | tar xzf - -C /dst/dir

# 송신 측
tar czf - -C /src/dir . | gonc -N --checksum --stats 192.0.2.10 9090
```

### 2. `iperf`가 없을 때 간이 속도 측정

별도 벤치마크 도구가 없는 서버나 컨테이너에서 `/dev/zero`와 `/dev/null`만으로 대략적인 TCP 처리량을 재 볼 수 있습니다. `-O`로 송신 버퍼 크기를 바꿔 가며 비교하기도 편하더라고요.

```bash
# 수신 측
gonc -l -p 9000 --stats > /dev/null

# 송신 측 (100 MiB 전송 후 종료)
dd if=/dev/zero bs=1M count=100 2>/dev/null | gonc -N --stats 192.0.2.10 9000
```

### 3. 프로토콜 원문 확인과 프록시 경유 SSH

`--hexdump`를 붙이면 송신(`>`)과 수신(`<`) 방향이 표시되어 Redis나 HTTP처럼 텍스트·바이너리 프로토콜이 오가는 모습을 그대로 확인할 수 있습니다.

```bash
# Redis 서버에 명령을 보내고 왕복 패킷을 hex로 확인
printf "PING\nINFO server\nQUIT\n" | gonc -C -N --hexdump 127.0.0.1 6379
```

프록시 안쪽 서버에 붙을 때는 SSH `ProxyCommand`에 넣어 두면 별도 도구 없이 SOCKS5나 HTTP CONNECT 프록시를 바로 통과합니다.

```bash
ssh -o ProxyCommand="gonc -x 127.0.0.1:1080 -X 5 %h %p" user@target.example.com
```

## 설치 방법

[GitHub Releases](https://github.com/jongho/gonc/releases)에서 OS와 아키텍처에 맞는 바이너리를 받아 실행 권한만 주면 바로 쓸 수 있습니다. Linux(`amd64`, `arm64`, `armv7`)와 FreeBSD(`amd64`)는 완전 정적 바이너리이고 macOS(`amd64`, `arm64`)와 Windows(`amd64`, `arm64`) 빌드도 함께 올라가 있습니다.

```bash
# Linux (amd64)
curl -fsSL https://github.com/jongho/gonc/releases/latest/download/gonc-linux-amd64 -o gonc
chmod +x gonc
./gonc -h
```

Go 1.24 이상이 설치되어 있다면 아래 명령으로 바로 설치해도 됩니다.

```bash
go install github.com/jongho/gonc@latest
```

## 마치며

옛날에 대충 고쳐 두고 잊고 있던 작은 도구를 이번에 제대로 정리하고 나니 후련하네요. 원본 프로젝트인 [opencoff/go-nc](https://github.com/opencoff/go-nc)에서 출발한 만큼 라이선스는 GPL-2.0을 그대로 유지하고 있습니다. 전체 코드와 옵션 목록은 [GitHub 저장소](https://github.com/jongho/gonc)에서 확인하실 수 있습니다.
