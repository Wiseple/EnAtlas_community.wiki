# EnAtlas 사용방법
전자정부 프레임워크 기반의 샘플 프로그램을 등록하고 프로젝트의 분석후 결과를 확인하는 순서로 진행한다.   
샘플 프로그램은 위치는 https://github.com/eGovFramework/egovframe-template-simple-backend 이다.  
예제를 확인하고 사용자가 보유한 전자정부프레임기반(MyBatis 사용) 프로그램으로 프로젝트 등록 한다. 

## 프로젝트 등록
1. 샘플 프로그램의 페이지로 이동한다. 
2. 샘플 프로그램을 zip 파일로 다운로드한다. 
![enatlas-egov-download3](https://github.com/Wiseple/EnAtlas_community/assets/4299523/5e43b23e-ef03-4c97-8400-16575537a4ef)
3. EnAtlas Web page 에서 NEW PROJECT item 을 클릭한다. 
4. NEW PROJECT 다이어로그가 팝업된다.
![enatlas-new-project](https://github.com/Wiseple/EnAtlas_community/assets/4299523/0b36940b-b118-4760-80aa-dc6bd4859613)
5. 등록하는 프로그램의 정보(타이틀, 프로그램 설명)와 zip 파일을 입력한다.
6. 하단의 OK 버튼을 클릭하여 프로젝트를 생성한다.  
_현재기준 프로젝트 커버 이미지는 랜덤으로 표시된다._

## 프로젝트 페이지 이동
메인 페이지에서 프로젝트 이름 부분을 클릭하면 프로젝트 분석 모델이 표시되는 프로젝트 페이지로 이동한다.

### 프로젝트 화면 설명
상단     : 프로젝트 이름   
본문 좌측 : 전체 프로젝트에 존재하는 ENDPOINT 목록   
본문 우측 : ENDPOINT에 관여하는 테이블의 목록 테이블 이름 좌측의 circle CRUD 정보를 표시한다.   
![enatlas-project-page](https://github.com/Wiseple/EnAtlas_community/assets/4299523/342d2380-7d85-4d2d-add3-4871cd46c174)


### 프로젝트 화면의 EVENT
- **ENDPOINT 클릭시**   
해당 ENDPOINT의 상세정보가 표시된다. 
표시사항은 package 정보,class 정보, method 이름, REQUEST METHOD, 파라미터 정보가 표시된다.
![enatlas-endpoint-detail](https://github.com/Wiseple/EnAtlas_community/assets/4299523/38d34878-7a44-458d-b22d-07913f707bd8)

- **테이블 클릭시**  
ENDPOINT 에서 호출하는 SQLMAP 중 해당 TABLE과 관계된 SQLMAP 을 목록과 SQL을 표시한다.  
_SQL의 내용은 MYBATIS 파일의 xml 표현을 제외하고 출력한다._
 
![enatlas-project-sql](https://github.com/Wiseple/EnAtlas_community/assets/4299523/45190e7f-d8e1-49e2-8fc2-205faab565ee)


## 프로젝트의 수정
1. EnAtlas 메인 페이지에서 프로젝트 목록에서 프로젝트 아이템의 상단 우측 more 아이콘을 클릭한다.
![enatlas-more](https://github.com/Wiseple/EnAtlas_community/assets/4299523/8e14f4db-2fcd-450e-be28-254ff0e33c12)
2. 팝업메뉴에서 Edit Project 를 선택한다.
3. Edit Project 팝업에서 프로젝트이름과 프로젝트 설명을 수정한다. 

## 프로젝트의 삭제
1. EnAtlas 메인 페이지에서 프로젝트 목록에서 프로젝트 아이템의 상단 우측 more 아이콘을 클릭한다.
2. 팝업메뉴에서 Delete Project 를 선택한다.

## 프로젝트 분석 모델 재생성
분석모델의 실행중 오류등으로 분석모델이 표시되지 않을 경우 또는 분석기 버전업으로 이전 분삭모델을 신규로 생성할 필요가 있는 경우에 실행한다.
1. EnAtlas 메인 페이지에서 프로젝트 목록에서 프로젝트 아이템의 상단 우측 more 아이콘을 클릭한다.
2. 팝업메뉴에서 Rebuild Model 를 선택한다.
