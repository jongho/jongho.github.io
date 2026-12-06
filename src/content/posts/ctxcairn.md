---
title: 'CtxCairn: AI와 일하려고 만든 Git GUI'
description: 'AI 작업용으로 만든 데스크톱 Git GUI, CtxCairn을 소개한다.'
pubDatetime: 2026-12-05T15:00:00+09:00
tags:
  - ctxcairn
  - git
  - tauri
  - rust
ogImage: '../../assets/images/ctxcairn/git-mode.png'
---

## 시작

블로그를 새로 정리하면서 예전 글은 모두 지웠다. 첫 글로 요즘 만들고 있는 [CtxCairn](https://github.com/jongho/ctxcairn)을 남긴다.

AI와 함께 작업할 때 혼자 쓰려고 만든 데스크톱 Git GUI다. 처음부터 공개할 생각은 없었는데 만든 김에 GitHub에도 올려 두었다.

AI와 일하다 보면 코드를 직접 작성하는 시간보다 바뀐 내용을 확인하는 시간이 늘어난다. 브랜치와 워크트리가 여러 개 생기고 Markdown 문서도 자주 보게 된다. 이런 작업을 한 화면에서 가볍게 보고 바로 고쳐서 커밋까지 하고 싶었다.

## 구조

Windows와 macOS, Linux에서 같은 화면으로 동작한다. 로그인 없이 바로 쓰고 저장소가 커도 느려지지 않도록 만들었다.

앱 셸은 Tauri 2, 코어는 Rust, UI는 Solid로 구성했다. Git 처리는 읽기와 쓰기를 나눴다. 커밋 그래프나 diff, 파일 내용처럼 속도가 중요한 읽기 작업은 [gitoxide](https://github.com/GitoxideLabs/gitoxide)로 직접 읽는다. 커밋, 브랜치, 병합, 푸시 같은 쓰기 작업은 시스템에 설치된 git CLI를 호출한다. 이렇게 해 두면 터미널에서 쓰던 훅이나 설정, credential helper가 그대로 동작한다.

### Git 모드

![Git 모드: 브랜치 그래프, 커밋 상세, diff](../../assets/images/ctxcairn/git-mode.png)

전체 브랜치와 태그를 한 그래프로 본다. `main` 브랜치는 왼쪽에 고정된다. 커밋이 많은 저장소를 열 때는 최신 커밋부터 먼저 그리고 오래된 이력은 작업하는 동안 뒤이어 불러온다.

파일과 묶음(hunk), 줄 단위 스테이징과 커밋을 지원한다. 병합, rebase, 충돌 해결, 실행 취소와 다시 실행도 들어 있다. 워크트리도 앱 안에서 만들고 열거나 지울 수 있고 각 워크트리에 무엇이 체크아웃되어 있는지 그래프에서 바로 보인다.

### 편집 모드

![편집 모드: 파일 트리, Markdown 보기, 개요](../../assets/images/ctxcairn/edit-mode.png)

작업 폴더에 있는 파일 트리를 보면서 Markdown과 HTML을 미리 본다. JSON이나 XML도 정리해서 확인할 수 있다. 수정이 필요하면 내장된 CodeMirror 6 편집기로 바로 고친다. 저장하지 않은 편집 내용은 앱을 닫았다가 다시 열어도 남고 실제 파일은 저장할 때만 바뀐다.

언어는 한국어와 영어를 지원하고 라이트 테마와 다크 테마를 고를 수 있다.

## 설치

[Releases](https://github.com/jongho/ctxcairn/releases)에서 OS에 맞는 파일을 받으면 된다.

| OS | 파일 |
|---|---|
| macOS (Apple Silicon, Intel) | `.dmg` |
| Windows | `-setup.exe` 또는 `.msi` |
| Linux | `.AppImage`, `.deb`, `.rpm` |

아직 코드 서명을 하지 않아서 처음 실행할 때 경고가 뜬다. macOS에서는 Finder에서 앱을 우클릭해 **열기**를 고르고 그래도 막히면 **시스템 설정 → 개인정보 보호 및 보안**에서 **그래도 열기**를 누르면 된다. Windows에서는 SmartScreen 창에서 **추가 정보 → 실행**을 누른다.

## 참고

AI 덕분에 개발이 다시 재미있어지고 있다. 생각만 하고 미뤄 두던 것을 실제로 만들어 볼 수 있게 됐고 CtxCairn도 그렇게 나왔다.

- 소스 코드 (GPL-3.0): https://github.com/jongho/ctxcairn
- 다운로드: https://github.com/jongho/ctxcairn/releases
