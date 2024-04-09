# EnAtlas 설치

## 사용자의 환경
- java version 11 이상
- 1G 이상의 저장 공간
- 사용자의 호감

## 설치 방법
1. github 에서 EnAtlas community 버전의 jar 파일이 있는 페이지로 이동합니다. 
[EnAtlas JAR download](https://github.com/Wiseple/EnAtlas_community/blob/main/bin/EnAtlas.jar)
2. 이미지참고 하시고 우측의 download 버튼을 클릭합니다. 
![enatlas_img_00](https://github.com/Wiseple/EnAtlas_community/assets/4299523/346fbd0d-ce18-421b-9da9-1eb2d119a67b)
3. 다운로드 폴더에서 EnAtlas.jar 파일을 찾습니다. 
4. EnAtlas 의 작업 디렉토리를 생성합니다. 
5. 작업 디렉토리에 다운로더 폴더의 EnAtlas.jar 를 복사합니다. 


```
mkdir /users/johndoe/enatlas
cd /users/johndoe/enatlas
copy /users/johndoe/download/EnAtlas.jar /users/johndoe/downloads/EnAtlas.jar
```

전용 디렉토리에 EnAtlas.jar 를 저장합니다. 
이미지로 보는 설치방법 페이지 이동

## 실행방법
EnAtlas 작업디렉토리로 이동하여 실행합니다.
```
cd \users\johndoe\enatlas
java -jar EnAtlas.jar
```


Web browser에서 실행한다. 
```
http://localhost:9001/
```

그러면 초기 Project 목록 화면에 표시된다. 