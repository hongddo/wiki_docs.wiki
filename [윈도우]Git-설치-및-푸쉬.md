# Git 설치 및 푸쉬

***
#### 1.[https://git-scm.com/download/win](https://git-scm.com/download/win) 에서 최신버전 설치파일 다운로드
#### 2.기본 세팅으로 설치후 윈도우 검색창에 git-bash 검색하여 실행
#### 3.git-bash에서 cd 명령어로 공유할 프로젝트 폴더로 간다.(해당위치에 git 설치)
#### 4.git폴더 초기화: `$ git init`
#### 5.폴더,파일 현황 출력: `$ git status`
#### 6.Git허브 웹페이지에서 레파지토리 생성후
####  `$ git remote add origin https://github.com/sftth/test.git`
> ####  origin이란 별칭으로 https://github.com/레파지토리주소 의 레파지토리 등록 *웹페이지에서 먼저생성되어있어야함
#### 7.현재 폴더의 파일을 Git레파지토리에 등록 `$ git add .`
#### 8.커밋 후 푸쉬 진행` $ git commit –m “initial commit”` ` $ git push –u origin master`
> origin이랑 별칭을 통해 아까 등록한 레파지토리 주소가 적용됨

## 끝

        
