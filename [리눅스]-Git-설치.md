# **Git 설치법(리눅스)**
***
#### 1.https://mirrors.edge.kernel.org/pub/software/scm/git/ 에서 최신버전 tar파일을 찾아 오른쪽클릭 후 링크복사를 누름
> 글쓴기준 최신버전 : git-2.9.5.tar.gz 
#### 2.명령창에서 wget + 주소로 설치를 진행
>` wget https://mirrors.edge.kernel.org/pub/software/scm/git/git-2.9.5.tar.gz`
#### 3.cd명령어로 원하는 폴더로 이동 후 압축해제
>  `tar -zxvf git-2.9.5.tar.gz `  
z->gz파일 x->압축풀기 v->로그남기기 f->폴더에 해당파일명으로 압축풀기(필수)
#### 4.압축푼 git 폴더로 이동후 아래의 명령어를 입력하여 컴파일(경로는 각자의경로로)
>`  ./configure --prefix=/sorc001/applications/ciserv/git`
#### 5.make 명령어 실행
>`make && make install`

***
## Ec2에 git 설치시 에러부분
* #### make && make install 에러 :zlib.h: No such file or directory
> `해결 : sudo yum install -y zlib-devel , sudo yum install -y zlib`
* #### make[1]: *** [perl.mak] Error 2 에러 
> `해결 : sudo yum install perl-ExtUtils-MakeMaker`
* #### [po/hu.msg] Error 127 에러
> `해결: sudo yum install tcl`
* ####  msgfmt: command not found
make: *** [po/build/locale/pt_PT/LC_MESSAGES/git.mo] Error 127 
> `해결 : sudo yum install gettext`