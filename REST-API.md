### API server URL : http://localhost:3000 (임시)
### FILE server URL : http://localhost/files (임시)

## Sammary
번호 | 메소드 | 경로 | 기능|  
---- |---- | ---- | ----
1| POST | /login | [아이디 생성 및 접속](#1-아이디-생성-및-접속) |
2| GET | /room-list | [방 리스트 조회](#2-방-리스트-조회) |
3| POST | /room-creation | [방 생성](#3-방-생성) |
4| POST | /room-entrance-idx | [방 접속(클릭)](#4클릭으로-방-접속)|
5| POST | /room-entrance-code | [방 접속(코드)](#5코드로-방-접속)|
6| POST | /room-entrance-random | [방 접속(랜덤)](#6랜덤-방-접속)|
7| PATCH | /user-color | [색 변경](#7-색-변경)|
8| PATCH | /user-ready | [준비 상태 변경](#8-준비-상태-변경)|
9| DELETE | waiting-room-exit | [정상 종료](#9-정상-종료)|
10| GET | /room-info/{room-idx} | [대기실 정보 조회](#10-대기실-정보-조회)|
11| PUT | /room-info | [대기실 정보 수정](#11-대기실-정보-수정)|
12| POST | /game-start | [게임 시작](#12-게임-시작)|
13| POST | /voting | [투표](#13-투표)|
14| POST | /mafia-keyword | [마피아 제시어 입력](#14-마피아-제시어-입력)|
15| POST | /vote-result/game_set_idx/{game_set_idx}/game_set_no/{game_set_no} | [투표 결과](#15-투표-결과)|
16| POST | /game-interim-result | [중간 결과](#16-중간-결과)|
17| GET | /game-final-result/{game-idx} | [최종 결과](#17-최종-결과)|
18| POST | /next-game-set | [세트 시작](#18-세트-시작)|
19| DELETE | /abnormal-termination/{user-idx} | [비정상 종료](#19-비정상-종료)|

<br>

## 1. 아이디 생성 및 접속
Method | Path| Description
---- | ---- | ----
POST | /login | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name| Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{}
```

<br>

## 2. 방 리스트 조회
Method | Path | Description
---- | ---- | ----
GET | /room-list | 필터링을 통해 대기실(방) 리스트 조회

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room_start_row | query | number | false | 페이지 번호
room_mode | query | string | false | 들어가고자 하는 방의 조건(난이도)(easy / hard)
room_start-member_cnt | query | number | false | 들어가고자 하는 방의 조건(시작 인원)

2. request body

Name | Type | Description
---- | ---- | ----

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
total_room_cnt | number | 전체 대기실 개수
room_list[] | list | 해당 페이지에 표시할 대기실 리스트
room_list[].room_idx | number | 게임 대기실 번호
room_list[].room_name | string | 게임 대기실 제목
room_list[].room_mode | string | 게임 대기실 난이도
room_list[].room_start_member_cnt | number | 게임 시작 인원(정원)
room_list[].room_current_member_cnt | number | 현재 대기실 인원
room_list[].game_status | string | 대기실 상태(게임중/대기중)

4. request 예제
```javascript
{}
```

5. response 예제
```javascript
{
    "total_room_cnt": 25,
    "room_list":
        [{"room_idx":1, "room_name":"어서와", "room_mode":"easy", "room_start_member_cnt":5, "room_current_member_cnt":4, "game_status":"waiting"}, 
         {"room_idx":2, "room_name":"초보환영", "room_mode":"hard", "room_start_member_cnt":4, "room_current_member_cnt":2, "game_status":"playing"}]
}
```

<br>


## 3. 방 생성
Method | Path | Description
---- | ---- | ----
POST | /room-creation | 게임 대기실 생성

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Description
---- | ---- | ----
room_name | string | 게임 대기실 이름
room_mode | string | 게임 대기실 난이도
room_private | boolean | 게임 대기실 비밀방/공개방
room_start_member_cnt | number | 게임 시작 인원(정원)

3. response

status code : 201

Name | Type | Description
---- | ---- | ----
room_idx | number | 생성된 방의 인덱스

4. request 예제
```javascript
{
    "room_name": "초보자 환영",
    "room_mode": "easy",
    "room_private": false,
    "room_start_member_cnt": 5
}
```

5. response 예제
```javascript
{
    "room_idx": "1"
}
```

<br>

## 4. 클릭으로 방 접속
Method | Path | Description
---- | ---- | ----
POST | /room-entrance-idx | 대기실 리스트에서 특정 대기실을 클릭하여 대기실에 접속 하였을 때

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Description
---- | ---- | ----
room_idx | number | 들어가고자 하는 방의 인덱스

3. response

status code : 201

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


status code : 400

Name | Type | Description
---- | ---- | ----
message | string | 방에 입장하지 못하는 이유(인원이 꽉 차있거나, 게임이 이미 시작한 경우)

4. request 예제
```javascript
{
    "room_idx": 2
}
```

5. response 예제
```javascript
{
   "room_idx" : 2,
   "room_start_member_cnt" : 6,
   "room_current_member_cnt":4,
   "leader_idx":3, 
   "waiting_room_member_list":
   [{"user_idx": 2,"user_name: "내가마피아", "wrm_user_color": 2},
    {"user_idx": 12,"user_name: "초보임", "wrm_user_color": 1}]
}
```

<br>


## 5. 코드로 방 접속
Method | Path | Description
---- | ---- | ----
POST | /room-entrance-code | 특정 대기실의 코드를 통해 대기실에 접속 하였을 때

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Description
---- | ---- | ----
room_code | string | 들어가고자 하는 방의 코드

3. response

status code : 201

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


status code : 400

Name | Type | Description
---- | ---- | ----
message | string | 방에 입장하지 못하는 이유(인원이 꽉 차있거나, 게임이 이미 시작한 경우)

4. request 예제
```javascript
{
    "room_code": "X24PDFM"
}
```

5. response 예제
```javascript
{
   "room_idx" : 2,
   "room_start_member_cnt" : 6,
   "room_current_member_cnt":4,
   "leader_idx":3, 
   "waiting_room_member_list":
   [{"user_idx": 2,"user_name: "내가마피아", "wrm_user_color": 2},
    {"user_idx": 12,"user_name: "초보임", "wrm_user_color": 1}]
}
```

<br>


## 6. 랜덤 방 접속
Method | Path | Description
---- | ---- | ----
POST | /room-entrance-random | 랜덤으로 방에 접속 할 때

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Required | Description
---- | ---- | ---- | ----
room_mode | string | false | 들어가고자 하는 방의 조건(난이도) 
room_start_member_cnt | number | false | 들어가고자 하는 방의 조건(방 시작 인원)

3. response

status code : 201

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


status code : 400

Name | Type | Description
---- | ---- | ----
message | string | 방에 입장하지 못하는 이유(조건에 부합하는, 들어갈 수 있는 대기실 없음)

4. request 예제
```javascript
{
    "room_mode": "easy",
    "room-start-member-cnt": 6
}
```

5. response 예제
```javascript
{
   "room_idx" : 2,
   "room_start_member_cnt" : 6,
   "room_current_member_cnt":4,
   "leader_idx":3, 
   "waiting_room_member_list":
   [{"user_idx": 2,"user_name: "내가마피아", "wrm_user_color": 2},
    {"user_idx": 12,"user_name: "초보임", "wrm_user_color": 1}]
}
```

<br>


## 7. 색 변경
Method | Path | Description
---- | ---- | ----
PATCH | /user-color | 대기실에서 사용자가 색을 변경하고자 하는 경우

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Description
---- | ---- | ----
user_color | number | 사용자가 선택한 색

3. response

status code : 201

Name | Type | Description
---- | ---- | ----

status code : 400

Name | Type | Description
---- | ---- | ----
message | string | 색 변경 실패 이유(다른 사람이 이미 선택)

4. request 예제
```javascript
{
    "user_color": 3
}
```

5. response 예제
```javascript
{}
```

<br>


## 8. 준비 상태 변경
Method | Path | Description
---- | ---- | ----
PATCH | /user-ready | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Description
---- | ---- | ----
user_ready| number | 레디 여부(레디=1)

3. response

status code : 201

Name | Type | Description
---- | ---- | ----


4. request 예제
```javascript
{
    "user_ready": 1
}
```

5. response 예제
```javascript
{}
```

<br>


## 9. 대기실에서 나가기 (정상 종료)
Method | Path | Description
---- | ---- | ----
DELETE | /waiting-room-exit | 대기실에서 대기실 리스트로 돌아가는 경우

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Description
---- | ---- | ----

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
total_room_cnt | number | 전체 대기실 개수
room_list[] | list | 해당 페이지에 표시할 대기실 리스트
room_list[].room_idx | number | 게임 대기실 번호
room_list[].room_name | string | 게임 대기실 제목
room_list[].room_mode | string | 게임 대기실 난이도
room_list[].room_start_member_cnt | number | 게임 시작 인원(정원)
room_list[].room_current_member_cnt | number | 현재 대기실 인원
room_list[].game_status | string | 대기실 상태(게임중/대기중)


4. request 예제
```javascript
{}
```

5. response 예제
```javascript
{
    "total_room_cnt": 25,
    "room_list":
        [{"room_idx":1, "room_name":"어서와", "room_mode":"easy", "room_start_member_cnt":5, "room_current_member_cnt":4, "game_status":"waiting"}, 
         {"room_idx":2, "room_name":"초보환영", "room_mode":"hard", "room_start_member_cnt":4, "room_current_member_cnt":2, "game_status":"playing"}]
}
```

<br>


## 10. 대기실 정보 조회
Method | Path | Description
---- | ---- | ----
GET | /room-info/{room-idx} | 대기실에서 대기실 정보 조회하고자 할 때

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-idx | path | number | false | 대기실 인덱스


2. request body

Name | Type | Description
---- | ---- | ----

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
room_idx | number | 대기실 인덱스
room_name | string | 대기실 제목
room_code | string | 대기실 코드
room_private | string | 대기실 비밀방/공개방
room_mode | string | 대기실 난이도 (easy/hard)
room_start_member_cnt | number | 대기실 시작 인원 (정원)

4. request 예제
```javascript
{}
```

5. response 예제
```javascript
{
    "room_idx": 2,
    "room_name": "어서오세요", 
    "room_code": "SCSK19",
    "room_private": "private",
    "room_mode": "easy", 
    "room_start_member_cnt": 5 
}
```

<br>


## 11. 대기실 정보 수정
Method | Path | Description
---- | ---- | ----
PUT | /room-info | 대기실 정보 수정

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Description
---- | ---- | ----
room_idx | number | 대기실 인덱스
room_name | string | 대기실 제목
room_mode | string | 대기실 난이도 (easy/hard)
room_start_member_cnt | number | 대기실 시작 인원 (정원)

3. response

status code : 201

Name | Type | Description
---- | ---- | ----

status code : 403

Name | Type | Description
---- | ---- | ----
message | string | 방 정보 수정 못하는 이유(방 정보 수정 권한이 없음-방장이 아님)



4. request 예제
```javascript
{
    "room_idx": 2,
    "room_name": "어서오세요", 
    "room_mode": "easy", 
    "room_start_member_cnt": 5,
}
```

5. response 예제
```javascript
{}
```

<br>


## 12. 게임 시작
Method | Path | Description
---- | ---- | ----
POST | /game-start | 대기실에서 게임을 시작하면 게임 정보 추가

1. request parameter 

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Description
---- | ---- | ----
room_idx| number | 대기실 방 번호

3. response
- success

status code : 200

Name | Type | Description
---- | ---- | ----
game_idx | number | 게임 시작했을 때의 게임 번호
game_set_idx | number | 첫 번째 set 번호
keyword | string | 첫 번째 판의 키워드
user_role | string | 게임의 사용자 역할
user_list[ ] | list | 게임방의 멤버들의 목록
user_list[ ].user_idx | number | 사용자의 인덱스
user_list[ ].game_member_order | number | 사용자의 순서
user_list[ ].user_color | number | 사용자의 color 번호

- fail

설명 : url 조작해서 들어왔는데, 로그인 되지 않았을 때

status code : 401

Name | Type | Description
---- | ---- | ----
message | string | 예외에 대한 메시지

- fail

설명 : url 조작해서 들어왔는데, 게임 멤버가 아닐 때

status code : 403

Name | Type | Description
---- | ---- | ----
message | string | 예외에 대한 메시지

4. request 예제
```javascript
{
    "room_idx": 1
}
```

5. response 예제
```javascript
{
    "game_idx": 2,
    "game_set_idx": 1,
    "keyword": "동화",
    "user_role": "maifa",
    "user_list": [{"user_idx": 1, "game_member_order": 2, "user_color": 0}, {}, {}]
}
```

<br>


## 13. 투표
Method | Path | Description
---- | ---- | ----
POST | /voting | 투표 결과 저장

1. request parameter 

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----

2. request body

Name | Type | Description
---- | ---- | ----
game_set_idx | number | 게임 세트 인덱스
game_set_no | number | 세트 순서
user_idx | number | 사용자의 인덱스

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "game_set_idx": 1,
    "game_set_no": 1,
    "user_idx": 1
}
```

5. response 예제
```javascript
{}
```

<br>


## 14. 마피아 제시어 입력
Method | Path | Description
---- | ---- | ----
POST | /mafia-keyword | 마피아가 입력한 답안을 저장

1. request parameter 

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----


2. request body

Name | Type | Description
---- | ---- | ----
game_set_idx | number | 게임 세트 인덱스
game_set_no | number | 세트 순서
game_set_mafia_answer | string | 마피아가 입력한 답안

3. response

status code : 200

Name | Type | Description
---- | ---- | ----


4. request 예제
```javascript
{
    "game_set_idx": 1,
    "game_set_no": 1,
    "game_set_mafia_answer": "신데렐라"
}
```

5. response 예제
```javascript
{}
```

<br>


## 15. 투표 결과
Method | Path | Description
---- | ---- | ----
GET | /vote-result/game_set_idx/{game_set_idx}/game_set_no/{game_set_no} | 세트의 투표 결과 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
game_set_idx | path | number | true | 게임 인덱스
game_set_no | path | number | true | 세트 순서

2. request body

Name | Type | Description
---- | ---- | ----


3. response

status code : 200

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

4. request 예제
```javascript
{
    "game_set_idx" : 1, 
    "game_set_no": 1, 
    "user_idx":1
}
```

5. response 예제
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


## 16. 중간 결과
Method | Path | Description
---- | ---- | ----
GET | /game-interim-result/{game_set_no} | 게임 중간 결과 반환

1. request parameter 

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
game_set_idx | path | number | true | 게임 세트 인덱스

2. request body

Name | Type | Description
---- | ---- | ----

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
game_set_mafia_score | number | 마피아 점수
game_set_citizen_score | number | 시민 점수


4. request 예제
```javascript
{}
```

5. response 예제
```javascript
{
    "game_set_mafia_score": 1,
    "game_set_citizen_score": 2
}
```

<br>


## 17. 최종 결과
Method | Path | Description
---- | ---- | ----
GET | /game-final-result/{game-idx} | 모든 게임이 끝나고 최종 결과를 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
game-idx | path | number | true | 게임 인덱스

2. request body

Name | Type | Description
---- | ---- | ----

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
one_game_set_mafia_score | number | 첫 번째 set 의 마피아 점수
two_game_set_mafia_score | number | 두 번째 set 의 마피아 점수
three_game_set_mafia_score | number | 세 번째 set 의 마피아 점수
total_game_set_mafia_score | number | 모든 set의 마피아 점수
one_game_set_citizen_score | number | 첫 번째 set 의 시민 점수
two_game_set_citizen_score | number | 두 번째 set 의 시민 점수
three_game_set_citizen_score | number | 세 번째 set 의 시민 점수
total_game_set_citizen_score | number | 모든 set의 시민 점수

4. request 예제
```javascript
{
    ""one_game_set_mafia_score": 1, 
    "two_game_set_mafia_score": 2, 
    "three_game_set_mafia_score": 0, 
    "total_game_set_mafia_score": 3,
    "one_game_set_citizen_score": 1,
    "two_game_set_citizen_score": 2, 
    "three_game_set_citizen_score": 0, 
    "total_game_set_citizen_score": 3 
}
```

5. response 예제
```javascript
{}
```

<br>


## 18. 세트 시작
Method | Path | Description
---- | ---- | ----
POST | /next-game-set | 다음 set 시작할 때 set 생성하고, set에 대한 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----


2. request body

Name | Type | Description
---- | ---- | ----
game_idx | number | 게임의 인덱스
game_set_no | number | 세트 순서 

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
before_game_set_img | string | 이전 세트의 그림판 사진
before_game_set_keyword | string | 이전 세트의 키워드
current_set_keyword | string | 현재 세트의 키워드
user_list[ ] | list | 게임방의 멤버들의 목록
user_list[ ].user_idx | number | 사용자의 인덱스
user_list[ ].game_member_order | number | 사용자의 순서
user_list[ ].user_color | number | 사용자의 color 번호

4. request 예제
```javascript
{
    "game_idx": 1, 
    "game_set_no": 2
}
```

5. response 예제
```javascript
{
    "before_game_set_img": "이미지url",
    "before_game_set_keyword": "음식",  
    "current_set_keyword":"동화", 
    "user_role":"mafia", 
    "user-list": [{"user_idx": 1, "game_member_order": 2, "user_color": 1}, {}, {}]
}
```

<br>


## 19. 비정상 종료
Method | Path | Description
---- | ---- | ----
DELETE| /abnormal-termination | 대기실, 게임 중일 때 브라우저 종료하면 사용자는 게임, 대기실 정보에서 삭제

1. request parameter

2. request body

Name | Type | Description
---- | ---- | ----


3. response

status code : 200

Name | Type | Description
---- | ---- | ----


4. request 예제
```javascript
{}
```

5. response 예제
```javascript
{}
```
