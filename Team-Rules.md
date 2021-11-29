## Team Rule

***

&nbsp;

### 회의 시간

월, 목 16:00 ~ 22:00

* 이후 시간은 Optional
* 저녁식사 : 19:00 ~ 20:00
* 회의는 기본적으로 모든 사람의 의견이 필요할때 요청 가능!

  

&emsp;

### 변수이름

 camelCase 사용

&emsp;
  

### 파일 & 생성자 이름

 PascalCase 사용
  
&emsp;
  

### 프론트
 -  리소스 규칙
    - 모든 파일명 : snake_case 사용

    - CSS 변수 규칙
        - kebab-case 사용 : class, id 이름
            - 처음은 kebab-case 사용하고, 추가속성이 필요할 경우 언더바(_)를 2개 붙여서 사용
            - ex) red-box__head
        - button : btn
        - image : img
  
&emsp;  

### 백

  
&emsp;
  

### 브랜치 

 - main 건드리지 않고 develop을 기준으로 작업하기
 - develop에서 branch 따로 가져가서 작업후 develop에 merge
 - 완성 후 main으로 merge하기

&emsp; 
  
### merge 규칙

 - merge는 다같이 디코에 들어와있거나 만났을때 코드 오류 없는지 확인하고 merge 하기

&emsp;  
  
### commit 규칙

[페이지이름] 구현내용 상태

[메인/책장/테마/공통/회원/관리자] 구현내용 추가/수정/구현

예시)
```
 [공통] 도메인 생성
 [회원] 로그인 구현
 [책장] 제목 출력 에러 수정
 [테마] 평가 추가
```

 - [공통]은 처음 만들었을때 자유롭게 그 후에는 '추가'나 '수정'

 - 공통 : 프로젝트, 도메인, 보안, 컨트롤러 

 - 추가 : 추가했음
 - 수정 : 수정했음
 - 구현 : 만들었음