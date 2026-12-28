---
title: "bash에서 alias 추가"
date: 2018-06-29
last_modified_at: 2026-12-28
categories: Dev
tags: bash
---

## bash shell에서 alias 추가

1. cd ~ 를 이용해서 홈폴더로 이동한다.
2. vi .bashrc 로 .bashrc 파일을 생성한다.
3. alias [커맨드]=[파일경로] 라인을 생성한다. 등호(=) 앞뒤에는 공백을 넣지 않는다.
4. source ~/.bashrc 를 실행하면 터미널을 다시 열지 않아도 바로 적용된다.

아래는 윈도우의 Git Bash에서 설정한 예시이다.

```
1. alias typ = 'C:\Program Files\Typora\Typora.exe' 를 생성
2. error 발생
3. alias typ="C:/'Program Files'/Typora/Typora.exe" 로 수정
4. error corrected
```

