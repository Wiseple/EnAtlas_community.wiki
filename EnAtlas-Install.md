# EnAtlas 설치

## 사용자의 환경
- java version 11 이상
- 1G 이상의 저장 공간
- 사용자의 호감

## 설치 방법
1. github 에서 EnAtlas community 버전의 jar 파일이 있는 페이지로 이동합니다. 
[EnAtlas JAR download 페이지 이동](https://github.com/Wiseple/EnAtlas_community/blob/main/bin/EnAtlas.jar)
2. 아래 이미지에서 빨간 원 안의 download 버튼을 클릭합니다. 
![enatlas_img_00](https://github.com/Wiseple/EnAtlas_community/assets/4299523/346fbd0d-ce18-421b-9da9-1eb2d119a67b)
3. 다운로드 폴더에서 EnAtlas.jar 파일을 찾습니다. 
4. EnAtlas 의 작업 디렉토리를 생성합니다. 
5. 작업 디렉토리에 다운로더 폴더의 EnAtlas.jar 를 복사합니다. 


아래는  사용자ID를 johndoe하여 command line 에서의 명령의 예시입니다.   
현재 사용자ID를 본인을 것으로 변경하여 활용합니다. 

### UNIX, MAC 운영환경
```
mkdir /users/johndoe/enatlas
cd /users/johndoe/enatlas
cp /users/johndoe/download/EnAtlas.jar /users/johndoe/downloads/EnAtlas.jar
```

### PC 운영환경
```
mkdir \users\johndoe\enatlas
cd \users\johndoe\enatlas
copy \users\johndoe\download\EnAtlas.jar \users\johndoe\downloads\EnAtlas.jar
```

## 실행방법
1. EnAtlas 작업디렉토리로 이동하여 실행합니다.

### UNIX, MAC 운영환경
```
cd /users/johndoe/enatlas
java -jar EnAtlas.jar
```

### PC 운영환경
```
cd \users\johndoe\enatlas
java -jar EnAtlas.jar
```


2. Web browser에서 실행한다.  
[EnAtlas 메인페이지](http://localhost:9001/)


아래는 최초 웹에서 실행시 이미지이다. 메인 페이지에 등록한 프로젝트가 없으므로 NEW PROJECT 등록 버튼만 표시된다.
![enatlas-first-look](https://github.com/Wiseple/EnAtlas_community/assets/4299523/8f6c4da2-8778-42c3-b2ca-1d3858e81fa6)
