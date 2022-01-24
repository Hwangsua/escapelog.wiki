# URL List

## [ 회원 ] 

### 1. 로그인/로그아웃

**1) 로그인 페이지**

 **요청**

- **URL** : /login

- **Method** : `GET`

- **Param** 

  ```
  x
  ```

  

 **응답**

- **Type** : text/html
- **Return** : member/login

<br>

**2) 로그인**

 **요청**

- **URL** : /doLogin

- **Method** : `POST`

- **Param**

  ```
  	- email [String] : 이메일
  	- pwd [String] : 비밀번호 
  ```

  

 **응답**

- **Type** : text/html
- **Return** : index



<br>


**3) 로그아웃**

 **요청**

- **URL** : /doLogout

- **Method** : `POST`

- **Param**

  ```
  x
  ```

  

 **응답**

- **Type**  : text/html
- **Return** : member/login



<br>


### 2. 회원가입

**1) 회원가입 페이지**

 **요청**

- **URL** : /signup

- **Method** : `GET`

- **Param**

  ```
  x
  ```

  

 **응답**

- **Type** : text/html
- **Return** : member/signup



<br>


**2) 닉네임 중복 확인**

 **요청**

- **URL**: /check_nickname

- **Method** : `POST`

- **Param**

  ```
  	- nickname [String] : 닉네임
  ```

  

 **응답**

- **Type** : json 

- **Return**

  성공 : 

  ```
  	- duplicateResult [boolean] : 닉네임 중복 결과
  ```



<br>


**4) 회원가입**

 **요청**

- **URL** : /signup

- **Method** : `POST`

- **Param**

  ```
  - email [String] : 이메일
  - nickname [String] : 닉네임
  - password [String] : 비밀번호 
  - rePassword [String] : 비밀번호 확인
  ```

  

 **응답**

- **Type** :  text/html

- **Return** 

  성공 : member/login

  실패 : member/signup

  

<br>


### 3. 정보수정

**1) 정보수정 페이지** 

 **요청**

- **URL** : /user/mypage

- **Method** : `GET`

- **Param**

  ```
  x
  ```



 **응답**

- **Type** :  text/html
- **Return** : member/mypage



<br>


**2) 이메일 인증 토큰 이메일 보내기**

 **요청**

- **URL** : /send_check_token_email

- **Method** : `POST`

- **Param**

  ```
  x
  ```

  

 **응답**

- **Type** : json

- **Return** 

  성공 : 

  ```
  	- result [boolean] : 이메일 전송 결과
  ```

    

<br>


**3) 인증 토큰 확인**

 **요청**

- **URL** : /email_check_token

- **Method** : `GET`

- **Param**

  ```
      - token [String] : 인증 토큰
      - email [String] : 이메일
  ```



 **응답**

- **Type** :  text/html
- **Return** : member/email_result



<br>


**4) 닉네임 변경**

 **요청**

- **URL** : /change_nickname

- **Method** : `POST`

- **Param**

  ```
  	- nickname [String] : 변경할 닉네임
  ```



 **응답**

- **Type** : json

- **Return** 

  성공 : 

  ```
  	- changeResult [boolean] : 닉네임 변경 결과
  ```



<br>


**5) 비밀번호 변경**

 **요청**

- **URL** : /change_pw

- **Method** : `POST`

- **Param**

  ```
      - password [String] : 현재 비밀번호
      - newPassword [String] : 새로운 비밀번호 
      - rePassword [String] : 비밀번호 확인
  ```





 **응답**

- **Type** : json 

- **Return** 

  성공 : 

  ```
  	- changePwResult [boolean] : 비밀번호 변경 결과 
  ```

  

  
<br>



### 4. 비밀번호 찾기

**1) 비밀번호 찾기 페이지**

 **요청**

- **URL** : /find_pw

- **Method** : `GET`

- **Param**

  ```
  x
  ```



 **응답**

- **Type** :  text/html

- **Return** : member/find_pw 

  

<br>


**2) 이메일 확인**

 **요청**

- **URL** : /check_email

- **Method** : `POST`

- **Param**

  ```
  	- email [String] : 이메일
  ```



 **응답**

- **Type** : json

- **Return**

  성공 : 

  ```
  	- verifiedResult [boolean] : 이메일 
  	- existenceResult [boolean] : 이메을 존재 여부
  ```



<br>


**3) 인증 코드 이메일 보내기**

 **요청**

- **URL** : /send_code_email

- **Method** : `POST`

- **Param**

  ```
  	- email [String] : 이메일
  ```



 **응답**

- **Type** : json

- **Return**

  성공 : 

  ```
  	- result [boolean] : 이메일 전송 결과
  ```

 
<br>

   

**4) 인증 코드 확인**

 **요청**

- **URL** : /check_code

- **Method** : `POST`

- **Param**

  ```
      - email [String] : 이메일
      - code [String] : 인증 코드 
  ```

  

 **응답**

- **Type** : json

- **Return**

  성공 : 

  ```
  	- result [boolean] : 인증 코드 일치 결과
  ```


<br>



**5) 비밀번호 변경**

 **요청**

- **URL** : /find_change_pw

- **Method** : `POST`

- **Param**

  ```
      - email [String] : 이메일
      - newPassword [String] : 변경할 비밀번호 
      - rePassword [String] : 비밀번호 확인
  ```

  

 **응답**

- **Type** : text/html

- **Return** 

  성공 : member/login

  실패 : member/find_pw

  



<br><br>


## [ 관리자 ] 

### 1. 테마 추가 페이지

 **요청**

- **URL** : /admin/theme/add

- **Method** : `GET`

- **Param**

  ```
  x
  ```

  

 **응답**

- **Type** : text/html

- **Return** : admin/theme_add

<br>

### 2. 테마 추가 

 **요청**

- **URL** : /add_theme

- **Method** : `POST`

- **Param**

  ```
      - themeName [String] : 테마 이름 
      - shopName [String] : 지점 이름 
      - areaType [AreaType] : 지역 타입
      - detailArea [String] : 세부 지역
      - openStatus [boolean] : 영업 여부
      - playTime [int] : 제한 시간
      - shopUrl [String] : 지점 홈페이지 링크 
      - story [String] : 스토리 
      - level [int] : 난이도
      - file [MultipartFile] : 테마 이미지 파일 업로드 
  ```

  

 **응답**

- **Type** : text/html

- **Return**

  성공 : theme/theme_list.html

  실패 : admin/theme_add



<br><br>


## [ 책장 ]

### 1. 책장

**1) 책장 목록페이지**

 **요청**

- **URL** : /library

- **Method** : `GET`

- **Param**

  ```
  	- libraryName [String] : 책장 이름
  	- pageable [Pageable] : 책장 페이지
  ```



 **응답**

- **Type** : text/html

- **Return**: 

  책장 이름을 설정했다면 : library/library_list

  책장 이름을 설정하지 않았다면 : library/library_name

<br>
 

**2) 책장 이름 설정 페이지**

 **요청**

- **URL** : /setLibrary

- **Method** : `POST`

- **Param**

  ```
  - libraryName [String] : 책장 이름
  ```



 **응답**

- **Type** : text/html
- **Return**: /library



<br>


**3) 책장 이름 중복 확인**

 **요청**

- **URL**: /check_libraryName

- **Method** : `POST`

- **Param**

  ```
  	- ibraryName [String] : 책장 이름
  ```

  

 **응답**

- **Type** : json 

- **Return**

  성공 : 

  ```
  	- result [String] : 닉네임 중복 결과
  ```

<br>



### 2. 글쓰기

**1) 글쓰기 페이지**

 **요청**

- **URL** : /recode

- **Method** : `GET`

- **Param**

  ```
  	X
  ```

  

 **응답**

- **Type** : text/html

- **Return**  :  library/library_write


<br>



**2) 글쓰기**

- **URL** : /recode

- **Method** : `POST`

- **Param**

  ```
  	- no [Long] 글 번호
  	- title [String] 글 제목
  	- themeNo [Long] 테마 번호
  	- contect [ String ] 글 내용
  	- rating [Integer] 평점
  	- breakTime [BreakTime] 탈출 시간
  	- hint [Integer] 힌트 개수
  	- success [Boolean] 탈출 여부
  	- playerNum [Integer] 함께 플레이한 인원
  	- secret [Boolean] 공개여부
  	- recodeImageUrl [String] 이미지url
  ```



 **응답**

- **Type** : text/html

- **Return** 

  성공 : library/library_list

  실패 : library/library_write


<br>



### 3. 글 상세보기 페이지

 **요청**

- **URL** : /read/{no}

- **Method** : `GET`

- **Param**

  ```
  	- no [Long] : 글 번호 
  ```

  

 **응답**

- **Type** : text/html

- **Return**  :  library/library_deatil


<br>



### 4. 글수정

**1) 글수정 페이지**

 **요청**

- **URL** : /edit/{no}

- **Method** : `GET`

- **Param**

  ```
  	- no [Long] : 글 번호 
  ```

  

 **응답**

- **Type** : text/html

- **Return**  :  library/library_edit

  
<br>



**2) 글수정**

- **URL** : /modify/{no}

- **Method** : `POST`

- **Param**

  ```
  	- no [Long] 글 번호
  	- title [String] 글 제목
  	- themeNo [Long] 테마 번호
  	- contect [ String ] 글 내용
  	- rating [Integer] 평점
  	- breakTime [BreakTime] 탈출 시간
  	- hint [Integer] 힌트 개수
  	- success [Boolean] 탈출 여부
  	- playerNum [Integer] 함께 플레이한 인원
  	- secret [Boolean] 공개여부
  	- recodeImageUrl [String] 이미지url
  ```



 **응답**

- **Type** : text/html

- **Return** 

  성공 : library/library_detail

  실패 : library/library_edit



<br>


### 5. 글삭제

 **요청**

- **URL** : /delete/{no}

- **Method** : `POST`

- **Param**

  ```
  - no [Long] : 글 번호 
  ```



 **응답**

- **Type** : text/html
- **Return**: /library



<br>


### 6. 검색

 **요청**

- **URL** : /library

- **Method** : `GET`

- **Param**

  ```
  	- libraryName [String] : 책장 이름
  	- pageable [Pageable] : 책장 페이지
  	- keyword [String] : 검색 키워드
  ```



 **응답**

- **Type** : text/html
- **Return**: library/library_list


<br><br>

 

## [ 테마 ]

### 1. 테마 목록 페이지

 **요청**

- **URL** : /themes

- **Method** : `GET`

- **Param**

  ```
  x
  ```



 **응답**

- **Type** : text/html

- **Return**: theme/theme_list

<br>


 

### 2. 테마 상세보기 페이지

 **요청**

- **URL** : /themes/{no}

- **Method** : `GET`

- **Param**

  ```
  	- no [Long] : 테마 번호 
  ```

  

 **응답**

- **Type** : text/html

- **Return**  

  성공 : theme/theme_detail

  실패 : theme/theme_list

  
<br>



### 3. 테마 검색

 **요청**

- **URL** : /theme_search

- **Method** : `GET`

- **Param**

  ```
      - keyword [String] : 검색어
      - area [String] : 지역이름
      - successExclude [String] : 방문한 지점 제외
      - closeExclude [String] : 폐업한 지점 
  ```

  

 **응답**

- **Type** 

- **Return** 

  성공 : 

  ```
  	data : 필터된 테마 리스트
  ```


<br>



### 4. 리뷰 필터

 **요청**

- **URL** : /review_filter

- **Method** : `GET`

- **Param**

  ```
  	- themeNo [Long] : 테마 번호
  	- rating [Integer] : 평점
  ```



 **응답**

- **Type** 

- **Return** :

  ```
  	fragment : 필터된 후기 리스트
  ```

 
<br>

 

### 5. 문의

**1) 새로운 테마 추가 문의**

 **요청**

- **URL** : /feedback/add

- **Method** : `POST`

- **Param**

  ```
  	- userNo [long] : 작성자 정보
      - feedbackType [FeedbackType] : 문의 타입
      - contents [String] : 문의 내용
      - areaType [AreaType] : 지역 타입
      - newThemeName [String] : 테마 이름
  ```



 **응답**

- **Type** 

- **Return** 

<br>


  
**2) 잘못된 테마 정보 문의**

 **요청**

- **URL** : /feedback/info

- **Method** : `POST`

- **Param**

  ```
      - userNo [long] : 작성자 정보
      - feedbackType [FeedbackType] : 문의 타입
      - contents [String] : 문의 내용
      - themeNo [long] : 테마 정보 
  ```



 **응답**

- **Type** : json

- **Return** 

  성공 : 

  ```
  	- result [boolean] : 문의 전송 결과 	
  ```

<br><br>


  

## [ 지도 ]

### 1. 지도 페이지 

 **요청**

- **URL** : /map

- **Method** : `GET`

- **Param**

  ```
  x
  ```

  

 **응답**

- **Type** : text/html
- **Return** : map/escape_map