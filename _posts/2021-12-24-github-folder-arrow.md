---
title: "깃허브 폴더에 화살표가 뜨는 경우 해결방법"
date: 2021-12-24
categories: Dev
tags: github
---

깃허브 폴더에 하얀 화살표와 함께 클릭이 안 되는 경우가 있습니다.

상위 폴더에 이미 .git 파일이 있는 상태에서 해당 폴더에 또 하나의 .git 파일이 있는 경우 이러한 현상이 발생합니다.



## 해결방법

해당 폴더의 .git을 삭제해 주면 됩니다.



1. 문제가 발생하는 해당 폴더에서 .git 삭제

   **명령어**: rm -rf .git

2. 스테이지에서 파일 삭제

   **명령어**: git rm. -cached . -rf

3. 변경 내용 추가, 커밋 및 푸시

   **명령어**: git add . 또는 git add *, git commit -m "커밋 메시지", git push origin master