Welcome to the EnAtlas wiki!

EnAtlas는 Spring framework 기반으로 만들어진 개인 또는 기업의 application 의 소스를 분석하여 효과적으로 내부 구성과 주변의 연결사항을 확인할 수 있는 application 입니다. 

사용하는 방법
### 사용자의 환경
- java version 11 이상
- 1G 이상의 저장 공간
- 사용자의 호감

설치 방법
아래의 링크의 EnAtlas.jar 를 다운받습니다. 
EnAtlas를 저장하고 추가적으로 발생하는 작업파일을 관리할 수 있도록 전용 디렉토리를 생성합니다. 
에) 
mkdir /users/jhondoe/enatlas
cd /users/jhondoe/enatlas
cp /users/jhondoe/downloads/EnAtlas.jar /users/jhondoe/enatlas/EnAtlas.jar

전용 디렉토리에 EnAtlas.jar 를 저장합니다. 
이미지로 보는 설치방법 페이지 이동

실행방법
java -jar ./EnAtlas.jar

Web browser에서 실행한다. 
http://localhost:9001/content/index.html

그러면 초기 Project 목록 화면에 표시된다. 

#사용하는방법 맛보기
전자정부 프레임워크를 사용하여 작성한 sample 프로그램으로 프로젝트 생성과 CRUD 분석페이지를 확인한다.

##프로젝트 생성
프로젝트는 전자정부 framework 로 구현된 application의 소스코드를 사용합니다. 