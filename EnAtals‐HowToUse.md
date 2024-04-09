# EnAtlas 사용방법
전자정부 프레임워크 기반의 샘플 프로그램을 등록하고 프로젝트의 분석후 결과를 확인하는 기능을 확인하는 내용을 따라가 본다. 
샘플 프로그램은 위치는 https://github.com/eGovFramework/egovframe-template-simple-backend 이다.

## 프로젝트 등록
1. 샘플 프로그램의 페이지로 이동한다. 
2. 샘플 프로그램을 zip 파일로 다운로드한다. 
3. EnAtlas Web page 에서 NEW PROJECT item 을 클릭한다. 
4. NEW PROJECT 다이어로그가 팝업된다.
5. 등록하는 프로그램의 정보(타이틀, 프로그램 설명)와 zip 파일을 입력한다.
6. 하단의 OK 버튼을 클릭하여 프로젝트를 생성한다.

## 프로젝트 내용 확인
프로젝트의 이름부분을 클릭하면 프로젝트 분석 내용 페이지로 이동한다.
프로젝트 화면 설명
상단     : 프로젝트 이름
본문 좌측 : 전체 프로젝트에 존재하는 ENDPOINT 목록
본문 우측 : ENDPOINT에 관여하는 테이블의 목록 테이블 이름 좌측의 circle CRUD 정보를 표시한다. 

### 프로젝트 화면의 EVENT
ENDPOINT 클릭시 해당 ENDPOINT의 상세정보가 표시된다. 
표시사항은 package 정보,class 정보, method 이름, REQUEST METHOD, 파라미터 정보가 표시된다.

테이블 클릭시 ENDPOINT 에서 호출하는 SQLMAP 중 해당 TABLE과 관계된 SQLMAP 을 목록과 SQL을 표시한다.
SQL의 내용은 MYBATIS 파일의 xml 표현을 제외하고 출력한다.
 

## 프로젝트의 수정
1. EnAtlas 메인 페이지에서 프로젝트 목록에서 프로젝트 아이템의 상단 우측 more 아이콘을 클릭한다.
2. 팝업메뉴에서 Edit Project 를 선택한다.
3. Edit Project 팝업에서 프로젝트이름과 프로젝트 설명을 수정한다. 