### WEB
***
* env.sh 확인 xxxx-> 코드명으로변경


* uriworkermap.properties 확인 xxxx- > lb_코드명으로 변경


* workers.properties 확인 ip확인,workername을 xxxx에서 lb_코드명으로 변경,포트확인(:%s/xxxx/lb_코드명/g)
### WAS
***
* env.sh 확인 xxxx -> 코드명으로 변경,was버전 최신화(폴더명변경)


* conf/context.xml 확인


* conf/server.xml 에서 db설정

***
### 설치
KIN/bin 에서 WEB_WAS_INSTALL.sh 실행(실행전 vi를통해 tomcat버전,경로 확인)
명령어: `./WEB_WAS_INSTALL.sh 시스템명 ip1 ip2`
> ip같을경우 ip1 = ip2 입력
