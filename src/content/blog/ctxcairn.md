---
title: 'CtxCairn: AI와 일하려고 만든 Git GUI'
description: '개인적으로 쓰려고 만든 데스크톱 Git GUI, CtxCairn을 소개합니다.'
pubDate: '2026-12-05'
---

오랜만에 글을 씁니다. 블로그를 새로 만들면서 예전 글은 모두 정리했고, 첫 글로 요즘 만들고 있는 [CtxCairn](https://github.com/jongho/ctxcairn)을 소개합니다.

## 왜 만들었나

AI와 함께 작업하면서 쓰려고 만든 개인용 도구입니다. 처음부터 공개할 생각은 없었는데, 만든 김에 공개했습니다.

AI와 일하면 코드를 직접 치는 시간보다 바뀐 내용을 들여다보는 시간이 늘어납니다. 브랜치와 워크트리가 여러 개 생기고, Markdown 문서도 많이 쌓입니다. 이걸 한 화면에서 가볍게 보고, 바로 고치고, 커밋까지 하고 싶었습니다.

## 어떤 프로그램인가

Windows, macOS, Linux에서 같은 모습으로 도는 가벼운 데스크톱 Git GUI입니다. 로그인 없이 쓰고, 아주 큰 저장소도 빠르게 엽니다.

- **구조**: Tauri 2 앱 셸, Rust 코어, Solid UI
- **읽기는 빠르게**: 커밋 그래프, 커밋 상세, diff, 파일 내용은 [gitoxide](https://github.com/GitoxideLabs/gitoxide)로 직접 읽습니다.
- **쓰기는 git 그대로**: 커밋, 브랜치, 병합, 푸시 같은 쓰기 작업은 git CLI로 합니다. 그래서 훅, 설정, credential helper가 터미널에서 쓰던 그대로 동작합니다.

### Git 모드

![Git 모드: 브랜치 그래프, 커밋 상세, diff](../../assets/ctxcairn/git-mode.png)

- 전체 브랜치와 태그를 한 그래프로 봅니다. main은 왼쪽에 고정됩니다.
- 큰 저장소는 최신 커밋부터 그리고, 오래된 커밋은 작업하는 동안 뒤에 붙입니다.
- 파일, 묶음(hunk), 줄 단위로 스테이징하고 커밋합니다.
- 워크트리를 만들고 열고 지울 수 있고, 워크트리마다 무엇을 체크아웃했는지 그래프에서 보입니다.
- 병합, rebase, 충돌 해결, 실행 취소와 다시 실행을 지원합니다.

### 편집 모드

![편집 모드: 파일 트리, Markdown 보기, 개요](../../assets/ctxcairn/edit-mode.png)

- 작업 폴더의 파일 트리와 Markdown, HTML 미리보기
- CodeMirror 6 편집기로 바로 고치기
- 저장하지 않은 편집은 앱을 껐다 켜도 남고, 파일은 저장할 때만 바뀝니다.

한국어와 영어, 라이트와 다크 테마를 지원합니다.

## 설치

[Releases](https://github.com/jongho/ctxcairn/releases)에서 OS에 맞는 파일을 받으면 됩니다.

| OS | 파일 |
|---|---|
| macOS (Apple Silicon, Intel) | `.dmg` |
| Windows | `-setup.exe` 또는 `.msi` |
| Linux | `.AppImage`, `.deb`, `.rpm` |

아직 코드 서명을 하지 않아서 처음 실행할 때 경고가 뜹니다. macOS에서는 앱을 우클릭해 **열기**를 고르고, Windows에서는 SmartScreen 창에서 **추가 정보 → 실행**을 누르면 됩니다.

## 마치며

AI 덕분에 개발이 다시 재미있어지고 있습니다. 생각만 하고 미뤄 두던 것을 실제로 만들어 볼 수 있게 됐고, CtxCairn도 그렇게 나왔습니다. 소스는 [GitHub](https://github.com/jongho/ctxcairn)에 GPL-3.0으로 공개되어 있습니다.
