### API server URL : http://localhost:3000 (임시)
### FILE server URL : http://localhost/files (임시)

## Summary
메소드 | 경로 | 기능|  
---- | ---- | ----
. | . | [인증 관련 오류 코드](#인증-관련-오류-코드)| 
POST | /login | [아이디 생성 및 접속](#아이디-생성-및-접속) |
POST | /login/refresh | [access token 갱신](#access-token-갱신) |
GET | /room | [방 리스트 조회](#방-리스트-조회) |
POST | /room | [방 생성](#방-생성) |
POST | /room/{type} | [방 접속](#방-접속)
GET | /room/info/{roomIdx} | [대기실 정보 조회](#대기실-정보-조회)|
PUT | /room/info | [대기실 정보 수정](#대기실-정보-수정)|
DELETE | /room/{roomIdx} | [방 삭제](#방-삭제)|
PATCH | /waiting-room/user-color | [색 변경](#색-변경)|
PATCH | /waiting-room/user-ready | [준비 상태 변경](#준비-상태-변경)|
DELETE | /waiting-room/exit/{waitingRoomIdx} | [대기실 나가기](#대기실-나가기)|
POST | /game/start | [게임 시작](#게임-시작)|
GET | /game/member/{gameIdx} | [게임 멤버 정보 조회](#게임-시작)|
POST | /game/set | [세트 시작](#세트-시작)|
POST | /game/vote | [투표](#투표)|
POST | /game/human-keyword | [마피아 제시어 입력](#마피아-제시어-입력)|
PATCH | /game/vote-result/{gameSetIdx}/{gameSetNo} | [투표 결과](#투표-결과)|
GET | /game/interim-result/{gameIdx} | [중간 결과](#중간-결과)|
GET | /game/final-result/{gameIdx} | [최종 결과](#최종-결과)|
DELETE | /game/finish/{gameIdx} | [게임 종료](#게임-종료)|
DELETE | /game/exit | [비정상 종료](#비정상-종료)|

<br>

## 인증 관련 오류 코드
### 1. detail
각 리퀘스트가 처리될 때 거치는 인증에는 총 2가지가 존재한다.<br>
1. 로그인한 사용자인지 검증<br>
   /login을 제외한 모든 api가 로직이 처리되기 전 해당 인증을 거친다.
2. 특정 대기실의 인원(방장, 방원)인지 검증<br>
   [Summary](#Summary)의 /waiting-room/user-color~/game/exit/{user-idx}가 로직이 처리되기 전 해당 인증을 거친다. <br>

1번 인증 실패 시 status code가 401인 response가, <br>
2번 인증 실패 시 status code가 403인 response가 전송되며 <br>
request에 대한 로직은 실행되지 않는다.

### 2. response 및 예제

Name | Type | Description
---- | ---- | ----
message | string | 예외에 대한 메시지
<br>

``` ❌ status code : 401 ```
```javascript
{
    "message": "로그인 후 이용해주세요."
}
```
<br>

``` ❌ status code : 403 ```
```javascript
{
    "message": "대기실/게임의 참여자가 아닙니다."
}
```


<br>

## 아이디 생성 및 접속
Method | Path| Description
---- | ---- | ----
POST | /login | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환
<br>

### 1.  request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name| Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름
<br>

### 3. response

``` ✔️ status code : 201 ```

Name | Type | Description
---- | ---- | ----
access_token | string | jwt 토큰(암호화된 user_idx와 user_name)
refresh_token | string | jwt 토큰
<br>

### 4. request 예제
```javascript
{
    "name": "test"
}
```
<br>

### 5. response 예제
```javascript
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6MzB9.Dm35XWRFwMbPr21HtUKg0Wc5Z07TMrW3nuyL5G7ckxE",
    "refresh_token": "eyJ1c2VyX2lkeCI6MzB9sInR5cCI6IkpXVCJ9.eyJhbGciOiJIUzI1NiI.Dm35XWRFwMbPr21HtUKg0Wc5Z07TMrW3nuyL5G7ckxE"
}
```

<br>

## access token 갱신
Method | Path| Description
---- | ---- | ----
POST | /login/refresh | 반환
<br>

### 1.  request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name| Type | Description
---- | ---- | ----
refresh_token | string | jwt 토큰
<br>

### 3. response

``` ✔️ status code : 201 ```

Name | Type | Description
---- | ---- | ----
access_token | string | jwt 토큰(암호화된 user_idx와 user_name)
<br>

### 4. request 예제
```javascript
{
    "refresh_token": "eyJ1c2VyX2lkeCI6MzB9sInR5cCI6IkpXVCJ9.eyJhbGciOiJIUzI1NiI.Dm35XWRFwMbPr21HtUKg0Wc5Z07TMrW3nuyL5G7ckxE"
}
```
<br>

### 5. response 예제
```javascript
{
    "access_token": "Dm35XWRFwMbPr21HtUKg0Wc5Z07TMrW3nuyL.eyJ1c2VyX2lkeCI6MzB9.eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ95G7ckxE"
}
```

<br>

## 방 리스트 조회
Method | Path | Description
---- | ---- | ----
GET | /room | 필터링을 통해 대기실(방) 리스트 조회
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room_start_row | query | number | false | 페이지 번호
room_mode | query | string | false | 들어가고자 하는 방의 조건(난이도)(easy / hard)
room_start_member_cnt | query | number | false | 들어가고자 하는 방의 조건(시작 인원)
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 200 ```

Name | Type | Description
---- | ---- | ----
total_room_cnt | number | 전체 대기실 개수
room_list[] | list | 해당 페이지에 표시할 대기실 리스트
room_list[].room_idx | number | 게임 대기실 인덱스
room_list[].room_name | string | 게임 대기실 제목
room_list[].room_mode | string | 게임 대기실 난이도
room_list[].room_start_member_cnt | number | 게임 시작 인원(정원)
room_list[].room_current_member_cnt | number | 현재 대기실 인원
room_list[].room_status | string | 대기실 상태(게임중/대기중)

<br>

### 4. request 예제
```javascript
{}
```
<br>

### 5. response 예제
```javascript
{
    "total_room_cnt": 25,
    "room_list":
        [{"room_idx":1, "room_name":"어서와", "room_mode":"easy", "room_start_member_cnt":5, "room_current_member_cnt":4, "room_status":"waiting"}, 
         {"room_idx":2, "room_name":"초보환영", "room_mode":"hard", "room_start_member_cnt":4, "room_current_member_cnt":2, "room_status":"playing"}]
}
```

<br>


## 방 생성
Method | Path | Description
---- | ---- | ----
POST | /room | 게임 대기실 생성
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
room_name | string | 게임 대기실 이름
room_mode | string | 게임 대기실 난이도
room_private | boolean | 게임 대기실 비밀방/공개방
room_start_member_cnt | number | 게임 시작 인원(정원)
<br>


### 3. response

``` ✔️ status code : 201 ```

Name | Type | Description
---- | ---- | ----
room_idx | number | 생성된 방의 인덱스
<br>

### 4. request 예제
```javascript
{
    "room_name": "초보자 환영",
    "room_mode": "easy",
    "room_private": false,
    "room_start_member_cnt": 5
}
```
<br>

### 5. response 예제
```javascript
{
    "room_idx": "1"
}
```

<br>

## 방 접속
Method | Path | Description
---- | ---- | ----
POST | /room/{type} | 대기실 리스트에서 특정 대기실을 클릭하여 대기실에 접속 하였을 때
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
type | path | string | true | 방에 접속하는 방법 (idx / code / random)
<br>

### 2. request body

``` type == "idx"  ```

Name | Type | Required | Description
---- | ---- | ---- | ----
room_idx | number | true | 들어가고자 하는 방의 인덱스
<br>

``` type == "code" ```

Name | Type | Required | Description
---- | ---- | ---- | ----
room_code | string | true | 들어가고자 하는 방의 코드
<br>

``` type == "random" ```

Name | Type | Required | Description
---- | ---- | ---- | ----
room_mode | string | false | 들어가고자 하는 방의 조건(난이도) 
room_start_member_cnt | number | false | 들어가고자 하는 방의 조건(방 시작 인원)
<br>

### 3. response

``` ✔️ status code : 201 ```

Name | Type | Description
---- | ---- | ----
room_idx | number | 대기실 인덱스
room_start_member_cnt | number | 게임 시작 인원(정원)
room_current_member_cnt | number | 게임 현재 인원
leader_idx | number | 방장 인덱스
waiting_room_member_list[] | list | 대기실에 들어와 있는 회원 정보 리스트, 방장을 포함한다.
waiting_room_member_list[].user_idx | number | 회원의 인덱스
waiting_room_member_list[].user_name | string | 회원의 이름
waiting_room_member_list[].user_color | number | 회원의 색(0부터 시작)
user_list[ ].user_ready | boolean | 사용자의 ready 상태
<br>


``` ❌ status code : 400 ```

Name | Type | Description
---- | ---- | ----
message | string | 방에 입장하지 못하는 이유(인원이 꽉 차있거나, 게임이 이미 시작한 경우)
<br>

### 4. request 예제

``` type == "idx" ```
```javascript
{
    "room_idx": 2
}
```
<br>

``` type == "code" ```
```javascript
{
    "room_code": "X24PDFM"
}
```
<br>

``` type == "random" ```
```javascript
{
    "room_mode": "easy",
    "room-start-member-cnt": 6
}
```
<br>

### 5. response 예제
```javascript
{
   "room_idx" : 2,
   "room_start_member_cnt" : 6,
   "room_current_member_cnt":4,
   "leader_idx":3, 
   "waiting_room_member_list":
   [{"user_idx": 2,"user_name: "내가마피아", "wrm_user_color": 2, "user_ready": false},
    {"user_idx": 12,"user_name: "초보임", "wrm_user_color": 1, "user_ready": true}]
}
```

<br>

## 대기실 정보 조회
Method | Path | Description
---- | ---- | ----
GET | /room/info/{roomIdx} | 대기실에서 대기실 정보 조회하고자 할 때
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
roomIdx | path | number | true | 대기실 인덱스
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 200 ```

Name | Type | Description
---- | ---- | ----
room_idx | number | 대기실 인덱스
room_name | string | 대기실 제목
room_code | string | 대기실 코드
room_private | boolean | 대기실 비밀방/공개방
room_mode | string | 대기실 난이도 (easy/hard)
room_start_member_cnt | number | 대기실 시작 인원 (정원)
<br>

### 4. request 예제
```javascript
{}
```
<br>

### 5. response 예제
```javascript
{
    "room_idx": 2,
    "room_name": "어서오세요", 
    "room_code": "SCSK19",
    "room_private": 0,
    "room_mode": "easy", 
    "room_start_member_cnt": 5 
}
```
<br>


## 대기실 정보 수정
Method | Path | Description
---- | ---- | ----
PUT | /room/info | 대기실 정보 수정
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
room_idx | number | 대기실 인덱스
room_name | string | 대기실 제목
room_mode | string | 대기실 난이도 (easy/hard)
room_start_member_cnt | number | 대기실 시작 인원 (정원)
<br>

### 3. response

``` ✔️ status code : 201 ```

Name | Type | Description
---- | ---- | ----
<br>


``` ❌ status code : 403 ```

Name | Type | Description
---- | ---- | ----
message | string | 방 정보 수정 못하는 이유(방 정보 수정 권한이 없음-방장이 아님)
<br>

### 4. request 예제
```javascript
{
    "room_idx": 2,
    "room_name": "어서오세요", 
    "room_mode": "easy", 
    "room_start_member_cnt": 5
}
```
<br>

## 5. response 예제
```javascript
{}
```
<br>


## 대기실 정보 수정
Method | Path | Description
---- | ---- | ----
PUT | /room/info | 대기실 정보 수정
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
room_idx | number | 대기실 인덱스
room_name | string | 대기실 제목
room_mode | string | 대기실 난이도 (easy/hard)
room_start_member_cnt | number | 대기실 시작 인원 (정원)
<br>

### 3. response

``` ✔️ status code : 201 ```

Name | Type | Description
---- | ---- | ----
<br>


``` ❌ status code : 403 ```

Name | Type | Description
---- | ---- | ----
message | string | 방 정보 수정 못하는 이유(방 정보 수정 권한이 없음-방장이 아님)
<br>

### 4. request 예제
```javascript
{
    "room_idx": 2,
    "room_name": "어서오세요", 
    "room_mode": "easy", 
    "room_start_member_cnt": 5
}
```
<br>

## 5. response 예제
```javascript
{}
```
<br>


## 방 삭제
Method | Path | Description
---- | ---- | ----
DELETE| /room/{roomIdx} | 대기실에서 사용자가 색을 변경하고자 하는 경우
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
roomIdx | path | number | true | 대기실 인덱스
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 201 ```

Name | Type | Description
---- | ---- | ----
<br>

### 4. request 예제
```javascript
{}
```
<br>

### 5. response 예제
```javascript
{}
```

<br>

## 색 변경
Method | Path | Description
---- | ---- | ----
PATCH | /waiting-room/user-color | 대기실에서 사용자의 색을 변경하고자 하는 경우
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
room_idx | number | 대기실 인덱스
user_color | number | 색 인덱스
<br>

### 3. response

``` ✔️ status code : 201 ```

Name | Type | Description
---- | ---- | ----

<br>

### 4. request 예제
```javascript
{
    "room_idx": 1,
    "user_color": 1
}
```
<br>

### 5. response 예제
```javascript
{}
```

<br>


## 준비 상태 변경
Method | Path | Description
---- | ---- | ----
PATCH | /waiting-room/user-ready | 대기실에서 사용자가 준비 상태를 변경하고자 하는 경우
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
room_idx | number | 대기실 인덱스
user_ready| boolean | 레디 여부
<br>

### 3. response

``` ✔️ status code : 201 ```

Name | Type | Description
---- | ---- | ----

<br>

### 4. request 예제
```javascript
{
    "room_idx": 1,
    "user_ready": true
}
```
<br>

### 5. response 예제
```javascript
{}
```

<br>


## 대기실 나가기
Method | Path | Description
---- | ---- | ----
DELETE | /waiting-room/exit/{roomIdx} | 대기실에서 대기실 리스트로 돌아가는 경우
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
roomIdx| path | number | true | 대기실 인덱스
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 204 ```

Name | Type | Description
---- | ---- | ----


<br>

### 4. request 예제
```javascript
{}
```
<br>

### 5. response 예제
```javascript
{}
```

<br>


## 게임 시작
Method | Path | Description
---- | ---- | ----
POST | /game/start | 대기실에서 게임을 시작하면 게임 정보 추가, 방장이 게임 시작 버튼을 누른 경우.

1. request parameter 

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
room_idx| number | 대기실 방 인덱스
<br>

### 3. response

``` ✔️ status code : 200 ```

Name | Type | Description
---- | ---- | ----
game_idx | number | 게임 시작했을 때의 게임 인덱스
game_set_idx | number | 첫 번째 set 인덱스
user_list[ ] | list | 게임방의 멤버들의 목록
user_list[ ].user_idx | number | 사용자의 인덱스
user_list[ ].game_member_order | number | 사용자의 순서
user_list[ ].user_color | number | 사용자의 color 번호
<br>


``` ❌ status code : 403 ```

Name | Type | Description
---- | ---- | ----
message | string | 예외에 대한 메시지(방장이 아니라 게임을 시작할 권한이 없음)

<br>


### 4. request 예제
```javascript
{
    "room_idx": 1
}
```
<br>

### 5. response 예제
```javascript
{
    "game_idx": 2,
    "game_set_idx": 1,
    "user_list": [{"user_idx": 1, "game_member_order": 2, "user_color": 0}, {}, {}]
}
```

<br>


## 게임 멤버 정보 조회
Method | Path | Description
---- | ---- | ----
GET | /game/member/{gameIdx} | 대기실에서 게임을 시작하면 게임 정보 추가, 방장이 게임 시작 버튼을 누른 경우.

1. request parameter 

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
gameIdx | path| number | true | 게임 인덱스
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 200 ```

Name | Type | Description
---- | ---- | ----
keyword | string | 첫 번째 판의 키워드
user_role | string | 게임의 사용자 역할
<br>


``` ❌ status code : 403 ```

Name | Type | Description
---- | ---- | ----
message | string | 예외에 대한 메시지(방장이 아니라 게임을 시작할 권한이 없음)

<br>


### 4. request 예제
```javascript
```
<br>

### 5. response 예제
```javascript
{
    "keyword": "동화",
    "user_role": "maifa"
}
```

<br>


## 세트 시작
Method | Path | Description
---- | ---- | ----
POST | /game/set | 다음 set 시작할 때 set 생성하고, set에 대한 정보 반환, 방장만 요청할 수 있다.
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
game_idx | number | 게임의 인덱스
game_set_no | number | 세트 순서 
<br>

### 3. response

``` ✔️ status code : 200 ```

Name | Type | Description
---- | ---- | ----
before_game_set_img | string | 이전 세트의 그림판 사진
before_game_set_keyword | string | 이전 세트의 키워드
current_set_keyword | string | 현재 세트의 키워드
user_list[ ] | list | 게임방의 멤버들의 목록
user_list[ ].user_idx | number | 사용자의 인덱스
user_list[ ].game_member_order | number | 사용자의 순서
user_list[ ].user_color | number | 사용자의 color 번호
<br>

``` ❌ status code : 403 ```

Name | Type | Description
---- | ---- | ----
message | string | 예외에 대한 메시지(방장이 아니라 게임을 시작할 권한이 없음)
### 4. request 예제
```javascript
{
    "game_idx": 1, 
    "game_set_no": 2
}
```
<br>

### 5. response 예제
```javascript
{
    "before_game_set_img": "이미지url",
    "before_game_set_keyword": "음식",  
    "current_set_keyword":"동화", 
    "user_role":"ghost", 
    "user-list": [{"user_idx": 1, "game_member_order": 2, "user_color": 1}, {}, {}]
}
```

<br>

## 투표
Method | Path | Description
---- | ---- | ----
POST | /game/vote | 투표 결과 저장
<br>

### 1. request parameter 

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
game_set_idx | number | 게임 세트 인덱스
game_set_no | number | 세트 순서
user_idx | number | 투표할 사용자의 인덱스 ( ❗️ 투표할 사용자를 선택하지 않았다면 기본값으로 -1 전송 )
<br>

### 3. response

``` ✔️ status code : 200 ```

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부
<br>

### 4. request 예제
```javascript
{
    "game_set_idx": 1,
    "game_set_no": 1,
    "user_idx": 1
}
```
<br>

### 5. response 예제
```javascript
{}
```

<br>

## 마피아 제시어 입력
Method | Path | Description
---- | ---- | ----
POST | /game/human-keyword | 마피아가 입력한 답안을 저장
<br>

### 1. request parameter 

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
game_set_idx | number | 게임 세트 인덱스
game_set_no | number | 세트 순서
game_set_human_answer | string | 마피아가 입력한 답안
<br>

### 3. response

``` ✔️ status code : 200 ```

Name | Type | Description
---- | ---- | ----
<br>

``` ❌ status code : 403 ```

Name | Type | Description
---- | ---- | ----
message | string | 예외에 대한 메시지(마피아가 아님)

<br>

### 4. request 예제
```javascript
{
    "game_idx": 1, 
    "game_set_no": 2
}
```
### 4. request 예제
```javascript
{
    "game_set_idx": 1,
    "game_set_no": 1,
    "game_set_human_answer": "신데렐라"
}
```
<br>

### 5. response 예제
```javascript
{}
```

<br>


## 투표 결과
Method | Path | Description
---- | ---- | ----
PATCH | /game/vote-result/{gameSetIdx}/{gameSetNo} | 세트의 투표 결과 반환
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
gameSetIdx| path | number | true | 게임 인덱스
gameSetNo| path | number | true | 세트 순서
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 200 ```

- 사용자가 마피아일 때

Name | Type | Description
---- | ---- | ----
vote_list[ ] | list | 득표수 리스트
vote_list[ ].user_idx | number | 사용자 인덱스
vote_list[ ].user_name | string | 사용자 이름
vote_list[ ].game_vote_cnt | number | 득표수
<br>

- 사용자가 시민일 때

Name | Type | Description
---- | ---- | ----
vote_rank[ ] | list | 득표수 순위 리스트
vote_rank[ ].user_idx | number | 사용자 인덱스
vote_rank[ ].user_name | string | 사용자 이름
vote_rank[ ].game_rank_no | number | 득표 순위
<br>

### 4. request 예제
```javascript
```
<br>

### 5. response 예제
- 사용자가 마피아일 때
```javascript
{
    "vote_list": [{"user_idx": 1, "user_name": "홍길동", "game_vote_cnt": 2}, {}, ...]
}
```
<br>

- 사용자가 시민일 때

```javascript
{
    "vote_rank": [{"user_idx": 1, "user_name": "홍길동", "game_rank_no": 2}, {}, ...]
}
```
<br>


## 중간 결과
Method | Path | Description
---- | ---- | ----
GET | /game/interim-result/{gameIdx} | 게임 중간 결과 반환
<br>

### 1. request parameter 

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
gameIdx| path | number | true | 게임 인덱스
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 200 ```

Name | Type | Description
---- | ---- | ----
winner | string | 어느 팀이 이겼는지 (마피아 / 시민)
<br>

### 4. request 예제
```javascript
{}
```
<br>

### 5. response 예제
```javascript
{
    "winner": "마피아"
}
```

<br>


## 최종 결과
Method | Path | Description
---- | ---- | ----
GET | /game/final-result/{gameIdx} | 모든 게임이 끝나고 최종 결과를 반환
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
gameIdx| path | number | true | 게임 인덱스
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 200 ```

Name | Type | Description
---- | ---- | ----
one_game_set_human_score | number | 첫 번째 set 의 마피아 점수
two_game_set_human_score | number | 두 번째 set 의 마피아 점수
three_game_set_human_score | number | 세 번째 set 의 마피아 점수
total_game_set_human_score | number | 모든 set의 마피아 점수
one_game_set_ghost_score | number | 첫 번째 set 의 시민 점수
two_game_set_ghost_score | number | 두 번째 set 의 시민 점수
three_game_set_ghost_score | number | 세 번째 set 의 시민 점수
total_game_set_ghost_score | number | 모든 set의 시민 점수
<br>

### 4. request 예제
```javascript
```
<br>

### 5. response 예제
```javascript
{
    ""one_game_set_human_score": 1, 
    "two_game_set_human_score": 2, 
    "three_game_set_human_score": 0, 
    "total_game_set_human_score": 3,
    "one_game_set_ghost_score": 1,
    "two_game_set_ghost_score": 2, 
    "three_game_set_ghost_score": 0, 
    "total_game_set_ghost_score": 3 
}
```
<br>

## 게임 종료

Method | Path | Description
---- | ---- | ----
DELETE| /game/finish/{gameIdx} | 게임이 모두 끝나고 방장이 대기실로 돌아가기 전에 게임 완료를 알리는 요청. 게임 관련 정보가 삭제된다.
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
gameIdx| path | number | true | 게임 인덱스

<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 204 ```

Name | Type | Description
---- | ---- | ----
<br>


``` ❌ status code : 403 ```

Name | Type | Description
---- | ---- | ----
message | string | 종료 못 하는 이유(권한이 없음-방장이 아님)

<br>

### 4. request 예제
```javascript
{}
```
<br>

### 5. response 예제
```javascript
{}
```

<br>

## 비정상 종료

Method | Path | Description
---- | ---- | ----
DELETE| /game/exit | 대기실, 게임 중일 때 브라우저 종료하면 사용자는 게임, 대기실 정보에서 삭제
<br>

### 1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
<br>

### 2. request body

Name | Type | Description
---- | ---- | ----
<br>

### 3. response

``` ✔️ status code : 204 ```

Name | Type | Description
---- | ---- | ----
<br>

### 4. request 예제
```javascript
{}
```
<br>

### 5. response 예제
```javascript
{}
```
