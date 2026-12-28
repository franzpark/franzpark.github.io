---
title: "터미널에서 git 사용시 자동 로그인"
date: 2018-07-17
last_modified_at: 2026-12-28
categories: Dev
tags: git
---

GitHub 저장소를 clone 해서 작업하다 보면 push나 pull을 할 때 로그인 정보를 요구받는 경우가 있습니다. 한 번만 로그인해 두고 계속 쓰는 방법을 정리했습니다.

## 비밀번호를 입력해도 안 되는 이유

GitHub은 2021년 8월 13일부터 터미널의 git 작업에 계정 비밀번호를 받지 않습니다. 비밀번호가 맞아도 로그인이 되지 않으므로 아래 두 방법 중 하나를 사용하세요.

## 방법 1. GitHub CLI로 로그인하기

[GitHub CLI](https://github.com/cli/cli#installation)를 설치한 뒤 터미널에서 아래 명령어를 실행합니다.

```shell
gh auth login
```

질문이 나오면 다음과 같이 선택합니다.

1. 로그인할 곳: GitHub.com
2. git 프로토콜: HTTPS
3. GitHub 계정으로 git을 인증할지 묻는 질문: Yes
4. 로그인 방법: 웹 브라우저

브라우저에서 로그인을 마치면 그다음부터는 push나 pull을 할 때 다시 묻지 않습니다.

## 방법 2. Git Credential Manager 사용하기

Git Credential Manager는 윈도우용 Git에 이미 들어 있고, 맥과 리눅스에서는 따로 설치합니다. 준비되면 HTTPS 주소로 처음 clone할 때 브라우저 로그인 창이 뜹니다. 한 번 로그인하면 정보가 저장되고, 2단계 인증도 알아서 처리됩니다.

## 예전에 store 방식을 썼다면

`credential.helper store`는 로그인 정보를 암호화하지 않고 `~/.git-credentials` 파일에 그대로 저장합니다. 예전에 이 방식을 썼다면 설정과 저장된 정보를 모두 지우는 것이 좋습니다.

먼저 어디에 설정되어 있는지 확인합니다.

```shell
git config --show-origin --get-all credential.helper
```

결과에 `store`가 보이면 설정을 지웁니다. 저장소 안에서 설정했다면 첫 번째, 전체 설정이라면 두 번째 명령어를 사용합니다.

```shell
git config --unset credential.helper
git config --global --unset credential.helper
```

마지막으로 `~/.git-credentials` 파일을 열어 github.com이 들어 있는 줄을 삭제합니다. 설정만 지우면 파일은 그대로 남아 있습니다.

참고: [GitHub 문서](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git), [git 문서](https://git-scm.com/docs/git-credential-store)
