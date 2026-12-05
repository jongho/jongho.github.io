---
title: 'gonc: OpenBSD nc 호환 Go netcat으로 다시 쓰기'
description: '3년 넘게 묵혀 둔 go-nc 저장소를 OpenBSD nc와 호환되는 Go netcat 도구 gonc로 다시 짰어요.'
pubDatetime: 2026-12-06T02:40:00+09:00
tags:
  - gonc
  - go
  - netcat
  - cli
---

3년 전쯤 [opencoff/go-nc](https://github.com/opencoff/go-nc)를 가져와 잠깐 고쳐 둔 저장소가 있었어요. 300줄짜리 단일 파일에 TCP 연결과 대기 기능만 겨우 들어 있던 상태였고 그 뒤로 오래 방치해 두었죠. 이번에 이름을 [gonc](https://github.com/jongho/gonc)으로 바꾸고 OpenBSD `nc`와 호환되게 처음부터 다시 정리해 `v1.0.1`까지 올렸어요.

## 예전 코드에서 걸렸던 부분

오래된 코드를 꺼내 테스트해 보니 실제로 쓰기에는 불편한 점이 많았어요.

- 주소를 `host:port` 형식 하나만 받아서 평소 쓰던 `nc host port`나 `nc -l -p 9090`이 동작하지 않았어요.
- 체크섬(`-c`), 통계(`-s`), hexdump(`-x`) 같은 짧은 옵션이 OpenBSD `nc`의 출발지 주소(`-s`)나 프록시(`-x`) 옵션과 겹쳤어요.
- `stdin`이 끝나도 소켓 쓰기 쪽을 닫지 않아서 파이프로 데이터를 보내면 양쪽이 서로 기다리며 멈췄어요.
- 통계와 체크섬을 `stdout`에 출력하는 바람에 리디렉션으로 파일을 받으면 파일 끝이 깨졌어요.

방향은 단순하게 잡았어요. 짧은 옵션과 종료 규칙, 종료 코드는 OpenBSD `nc`를 따르기로 했어요. `gonc`에만 있는 기능은 충돌하지 않게 `--checksum`, `--stats`, `--hexdump` 같은 긴 옵션으로 빼고 모든 부가 출력은 `stderr`로만 보내서 `stdout`으로 나가는 원본 스트림을 건드리지 않게 바꿨어요.

## 바뀐 구조와 주요 기능

Go 1.24 표준 라이브러리를 중심으로 작성했고 외부 의존성은 옵션 파싱용 `spf13/pflag` 하나만 남겨 두었어요. `CGO_ENABLED=0`으로 빌드한 단일 바이너리라서 도구가 부족한 컨테이너나 최소 리눅스 환경에도 파일 하나만 복사해 바로 실행할 수 있어요.

TCP와 UDP(`-u`), 유닉스 도메인 소켓(`-U`)을 지원하고 연속 대기(`-lk`), 포트 범위 검사(`-z`), 유휴 시간 제한(`-w`), `stdin` EOF 시 half-close(`-N`), CRLF 변환(`-C`) 같은 익숙한 옵션도 넣었어요. SOCKS4·4A·5와 HTTP CONNECT 프록시(`-x`, `-X`, `-P`), 소켓 버퍼(`-I`, `-O`), IP TOS·TTL(`-T`, `-M`) 설정도 돼요. 프록시 비밀번호는 명령줄에 남지 않도록 `GONC_PROXY_PASSWORD` 환경 변수로 받아요.

종료 코드도 스크립트에서 쓰기 좋게 맞췄어요. 정상 종료는 `0`, 실패는 `1`을 반환하고 `SIGINT`나 `SIGTERM`으로 중단하면 통계와 체크섬을 출력한 뒤 각각 `130`과 `143`으로 끝나요.

## 자주 쓰게 되는 패턴

`stdout`에 순수 데이터만 나가고 부가 정보는 `stderr`로 분리되니까 파이프라인에 함께 쓰기 편해요.

디렉터리를 임시 파일 없이 `tar`로 넘기면서 양쪽 SHA-256 체크섬과 전송 속도를 바로 대조할 수 있어요.

```bash
# 수신 측 (받자마자 압축 해제)
gonc -l -p 9090 --checksum --stats | tar xzf - -C /dst/dir

# 송신 측
tar czf - -C /src/dir . | gonc -N --checksum --stats 192.0.2.10 9090
```

`iperf`가 없는 서버에서는 `/dev/zero`와 `/dev/null`로 대략적인 TCP 처리량을 재 보기도 해요. `-O`로 송신 버퍼 크기를 바꿔 가며 비교하면 꽤 쓸 만해요.

```bash
# 수신 측
gonc -l -p 9000 --stats > /dev/null

# 송신 측 (100 MiB 전송 후 종료)
dd if=/dev/zero bs=1M count=100 2>/dev/null | gonc -N --stats 192.0.2.10 9000
```

`--hexdump`를 붙이면 송신(`>`)과 수신(`<`) 방향 표시가 같이 나와서 Redis나 HTTP 같은 프로토콜이 오가는 원문을 바로 확인할 수 있어요.

```bash
printf "PING\nINFO server\nQUIT\n" | gonc -C -N --hexdump 127.0.0.1 6379
```

프록시 안쪽 서버에 접속할 때는 SSH `ProxyCommand`에 넣어 두면 별도 도구 없이 SOCKS5나 HTTP CONNECT 프록시를 통과해요.

```bash
ssh -o ProxyCommand="gonc -x 127.0.0.1:1080 -X 5 %h %p" user@target.example.com
```

## 설치

[GitHub Releases](https://github.com/jongho/gonc/releases)에서 OS와 아키텍처에 맞는 파일을 내려받아 실행 권한을 주면 돼요. Linux(`amd64`, `arm64`, `armv7`)와 FreeBSD(`amd64`)는 완전 정적 바이너리이고 macOS와 Windows 빌드도 함께 올라가 있어요.

```bash
curl -fsSL https://github.com/jongho/gonc/releases/latest/download/gonc-linux-amd64 -o gonc
chmod +x gonc
./gonc -h
```

Go 1.24 이상이 있으면 `go install`로 바로 받을 수도 있어요.

```bash
go install github.com/jongho/gonc@latest
```

원본인 [opencoff/go-nc](https://github.com/opencoff/go-nc)에서 출발했기 때문에 라이선스는 GPL-2.0을 유지하고 있어요. 전체 코드와 옵션 목록은 [GitHub](https://github.com/jongho/gonc)에 있어요.
