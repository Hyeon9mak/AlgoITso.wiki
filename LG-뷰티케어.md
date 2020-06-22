## 프로젝트 기본 스펙
- 프로젝트 성격 : 광운대학교 SW중심대학사업단 주관 제4회 산학연계 SW프로젝트
- 프로젝트 주제 : Cloud Service 기반 모바일 어플리케이션 개발
- 프로젝트 기간 : 2019-09-01 ~ 2020-05-27
- 지도교수 : 박철수 교수님 (광운대학교 컴퓨터정보공학부)
- 참여업체 : LG전자

## 출발 아이디어

![concept_img](https://user-images.githubusercontent.com/37354145/82866861-b0348780-9f64-11ea-9f8d-cb6624c8e5fe.png)
### AS-IS
- 객관적 피부 모공 주름 및 상태 판단의 어려움
    - 객관적 자료를 통한 비교 불가능
    - 본인의 모공 및 주름 상태에 대한 자체진단 어려움
- LG 프라엘 제품 사용 전/후 비교 어려움
    - 객관적인 피부 상태 체크 어려움
    - 눈에 띄지 않는 주름, 모공 대한 개선 확인 어려움
- 어플리케이션 클라우드화 필요성 증가
    - 스마트기기 환경에서 이미지처리 어려움
    - 기기변경시 데이터 보존 어려움

### TO-BE
- 객관적 피부 상태 판단 가능
    - 사용자 피부 데이터를 이용한 객관적 비교 자료 형성
    - 사용자 본인의 피부 상태에 대한 자체진단 도움
- LG 프라엘 제품 사용 전/후 비교
    - 눈에 띄지 않는 잔주름에 관한 개선 확인 가능
    - 눈에 띄지 않는 모공에 대한 개선 확인 가능
- AWS를 활용한 어플리케이션 클라우드화
    - 스마트기기에 구애 받지 않는 빠른 이미지처리 환경
    - 기기 변경시에도 데이터 보존 가능


## 사용된 기술
![concept_img2](https://user-images.githubusercontent.com/37354145/82867177-5a141400-9f65-11ea-8069-903fcec450cf.png)
- AWS
    - EC2
    - RDS
- Node.js
    - multer module
    - express module
    - fs module
- Python
    - opencv-python module
    - numpy module
    - pillow module
- MySQL
- Android Studio
    - Retrofit2 module
- SSH (STFP)
- FTP

## 사용된 언어
- Python : 피부/주름 검출 알고리즘 작성
- SQL query : 데이터베이스 컨트롤
- javascript : Node.js 작성
- Java : Android Application 작성
- xml : Android Application 작성

## 결과
### LG beautycare by algoITso youtube link  
https://youtu.be/TZKQ7MJnQmQ

## 참고자료 (URL)
- [RISS 피부 유/수분 검색](http://www.riss.kr/search/Search.do?isDetailSearch=N&searchGubun=true&viewYn=OP&queryText=&strQuery=%EC%84%9C%EA%B2%BD%EB%8C%80%ED%95%99%EA%B5%90+%EC%9C%A0%EB%B6%84&exQuery=&exQueryText=&order=&onHanja=&strSort=&p_year1=&p_year2=&iStartCount=0&orderBy=&fsearchMethod=search&sflag=1&isFDetailSearch=N&pageNumber=1&resultKeyword=&fsearchSort=&fsearchOrder=&limiterList=&limiterListText=&facetList=&facetListText=&fsearchDB=&icate=bib_t&colName=bib_t&pageScale=10&query=%ED%94%BC%EB%B6%80+%EC%9C%A0%E2%80%A4%EC%88%98%EB%B6%84)

    - [성인 여성의 여드름 등급에 따른 피부 유ㆍ수분도와 남성 호르몬 조사](http://www.riss.kr/search/detail/DetailView.do?p_mat_type=be54d9b8bc7cdb09&control_no=4dd64db6c396615affe0bdc3ef48d419)

    - [클렌징 방법이 피부의 유·수분 상태에 미치는 영향](http://www.riss.kr/search/detail/DetailView.do?p_mat_type=be54d9b8bc7cdb09&control_no=63543a86a5d2db79ffe0bdc3ef48d419)

- Github
    - [피부 상태 체크 안드로이드 어플리케이션](https://github.com/Jiinwoo/SkinCareApp)

- Naver blog
    - [AWS를 활용한 안드로이드 앱](https://blog.naver.com/zion830/221353335126)


## 참고자료 (PDF)
- [자외선 형광 유도 안면 영상 장치와 형광 영상 분석 방법](https://ir.ymlib.yonsei.ac.kr/bitstream/22282913/136092/1/TA01057.pdf)