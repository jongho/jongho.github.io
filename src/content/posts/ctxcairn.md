---
title: 'CtxCairn: AI와 일하려고 만든 Git GUI'
description: 'AI와 작업할 때 쓰려고 만든 데스크톱 Git GUI, CtxCairn을 소개해요.'
pubDatetime: 2026-12-05T15:00:00+09:00
tags:
  - ctxcairn
  - git
  - tauri
  - rust
ogImage: '../../assets/images/ctxcairn/git-mode.png'
---

오랜만에 블로그에 글을 써요. 사이트를 새로 정리하면서 예전 글은 모두 지웠어요. 첫 글로는 요즘 만들고 있는 [CtxCairn](https://github.com/jongho/ctxcairn)을 적어 보려 해요.

## 만든 이유

원래는 AI와 같이 작업할 때 혼자 쓰려고 만든 도구예요. 처음부터 공개할 생각은 없었는데 쓰다 보니 쓸 만해져서 GitHub에도 올려 두었어요.

AI와 일하다 보면 코드를 직접 작성하는 시간보다 바뀐 내용을 확인하는 시간이 더 길어져요. 브랜치와 워크트리가 여러 개 생기고 Markdown 문서도 계속 쌓이죠. 여러 도구를 오가지 않고 한 화면에서 가볍게 확인하고 바로 고쳐서 커밋까지 하고 싶었어요.

## 어떻게 만들었나

Windows와 macOS, Linux에서 같은 화면으로 동작하는 데스크톱 Git GUI예요. 별도 로그인 없이 바로 쓰고 저장소가 커도 느려지지 않는 점을 가장 신경 썼어요.

앱 셸은 Tauri 2, 코어는 Rust, 화면은 Solid로 짰어요. Git 처리는 읽기와 쓰기를 나눴어요. 커밋 그래프나 diff, 파일 내용처럼 속도가 중요한 읽기 작업은 [gitoxide](https://github.com/GitoxideLabs/gitoxide)로 직접 처리해요. 반대로 커밋, 브랜치, 병합, 푸시 같은 쓰기 작업은 시스템에 설치된 git CLI를 호출해요. 이렇게 나누니 터미널에서 쓰던 훅이나 설정, credential helper가 따로 손보지 않아도 그대로 동작해요.

### Git 모드

![Git 모드: 브랜치 그래프, 커밋 상세, diff](../../assets/images/ctxcairn/git-mode.png)

전체 브랜치와 태그를 한 그래프에 보여 줘요. 기준이 되는 `main` 브랜치는 항상 왼쪽에 고정해 두었어요. 커밋이 아주 많은 저장소를 열 때는 최신 커밋부터 먼저 그리고 오래된 이력은 작업하는 동안 뒤이어 불러와요.

파일, 묶음(hunk), 줄 단위 스테이징과 커밋을 지원하고 병합과 rebase, 충돌 해결, 실행 취소와 다시 실행도 돼요. 자주 쓰는 워크트리 관리도 앱 안에서 바로 처리하도록 넣었어요. 워크트리를 만들고 열거나 지울 수 있고 각 워크트리에 무엇이 체크아웃되어 있는지도 그래프에서 바로 보여요.

### 편집 모드

![편집 모드: 파일 트리, Markdown 보기, 개요](../../assets/images/ctxcairn/edit-mode.png)

작업 폴더에 있는 파일 트리를 보면서 Markdown과 HTML을 미리 보고 JSON이나 XML도 정리해서 확인할 수 있어요. 바로 고칠 일이 있으면 내장된 CodeMirror 6 편집기로 수정하면 돼요. 저장하지 않은 편집 내용은 앱을 닫았다가 다시 열어도 남아 있고 실제 파일은 저장할 때만 바뀌어요.

언어는 한국어와 영어를 지원하고 라이트 테마와 다크 테마를 고를 수 있어요.

## 내려받기

[Releases](https://github.com/jongho/ctxcairn/releases)에서 OS에 맞는 파일을 받으면 돼요.

| OS | 파일 |
|---|---|
| macOS (Apple Silicon, Intel) | `.dmg` |
| Windows | `-setup.exe` 또는 `.msi` |
| Linux | `.AppImage`, `.deb`, `.rpm` |

아직 코드 서명을 하지 않아서 처음 실행할 때 경고가 떠요. macOS에서는 Finder에서 앱을 우클릭해 **열기**를 고르면 되고 그래도 막히면 **시스템 설정 → 개인정보 보호 및 보안**에서 **그래도 열기**를 누르면 돼요. Windows에서는 SmartScreen 창에서 **추가 정보 → 실행**을 누르면 열려요.

AI 덕분에 요즘 개발이 다시 재미있어지고 있어요. 생각만 하고 미뤄 두던 것을 실제로 만들어 볼 수 있게 됐고 CtxCairn도 그렇게 나왔어요. 소스는 [GitHub](https://github.com/jongho/ctxcairn)에 GPL-3.0으로 올려 두었어요.
