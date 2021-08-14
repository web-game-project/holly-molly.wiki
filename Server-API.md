### API server URL : http://localhost:3000 (임시)
### FILE server URL : http://localhost/files (임시)

## Sammary
번호 | 메소드 | 경로 | 기능|  
---- |---- | ---- | ----
1| POST | /login | [아이디 생성 및 접속](#1-아이디-생성-및-접속) |
2| GET | /room-list | [방 리스트 조회](#2-방-리스트-조회) |
3| POST | /room-creation | [방 생성](#3-방-생성) |
4| POST | /room-entrance-idx | [방 접속(클릭)](#4-방-접속(클릭))|
5| POST | /room-entrance-code | [방 접속(코드)](#5-방-접속(코드))|
6| POST | /room-entrance-random | [방 접속(랜덤)](#6-방-접속(랜덤))|
7| PATCH | /user-color | [색 변경](#7-색-변경)|
8| PATCH | /user-ready | [준비 상태 변경](#8-준비-상태-변경)|
9| DELETE | waiting-room-exit | [정상 종료](#9-정상-종료)|
10| GET | /room-info/{room-idx} | [대기실 정보 조회](#10-대기실-정보-조회)|
11| PUT | /room-info | [대기실 정보 수정](#11-대기실-정보-수정)|
12| POST | /game-start | [게임 시작](#12-게임-시작)|
13| POST | /voting | [투표](#13-투표)|
14| POST | /mafia-keyword | [마피아 제시어 입력](#14-마피아-제시어-입력)|
15| POST | /set-result | [투표 결과](#15-투표-결과)|
16| POST | /set-two-result | [중간 결과](#16-중간-결과)|
17| GET | /game-result/{game-idx} | [최종 결과](#17-최종-결과)|
18| POST | /next-game-set | [세트 시작](#18-세트-시작)|
19| DELETE | /abnormal-termination/{user-idx} | [비정상 종료](#19-비정상-종료)|

## 1. 아이디 생성 및 접속
Method | Path| Description
---- | ---- | ----
POST | /login | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

2. request body

Name| Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제

## 2. 방 리스트 조회
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 3. 방 생성
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 4. 방 접속(클릭)
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 5. 방 접속(코드)
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 6. 방 접속(랜덤)


## 7. 색 변경
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 8. 준비 상태 변경
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 9. 정상 종료
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 10. 대기실 정보 조회
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 11. 대기실 정보 수정
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 12. 게임 시작
Method | Path | Description
---- | ---- | ----
POST | /game-start | 대기실에서 게임을 시작하면 게임 정보 추가

1. request parameter 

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

## 13. 투표
Method | Path | Description
---- | ---- | ----
POST | /voting | 투표 결과 저장

1. request parameter 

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

## 14. 마피아 제시어 입력
Method | Path | Description
---- | ---- | ----
POST | /mafia-keyword | 마피아가 입력한 답안을 저장

1. request parameter 

2. request body

Name | Type | Description
---- | ---- | ----
game_set_idx | number | 게임 세트 인덱스
game_set_no | number | 세트 순서
game_set_mafia_answer | string | 마피아가 입력한 답안

3. response

status code : 200

4. request 예제
```javascript
{
    "game_set_idx": 1,
    "game_set_no": 1,
    "game_set_mafia_answer": "신데렐라"
}
```

5. response 예제


## 15. 투표 결과
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
room-start-row | query | number | false | 페이지 번호
mode | query | string | false | 모드 (easy / hard)
room-start-member-cnt | query | number | false | 인원

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 16. 중간 결과
Method | Path | Description
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter 

2. request body

Name | Type | Description
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

Name | Type | Description
---- | ---- | ----
result | string | 성공 여부

4. request 예제
```javascript
{
    "name": "test"
}
```

5. response 예제
```javascript
{
    "result": "success"
}
```

## 17. 최종 결과
Method | Path | Description
---- | ---- | ----
POST | /game-final-result/{game-idx} | 모든 게임이 끝나고 최종 결과를 반환

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
game-idx | path | number | true | 게임의 인덱스

2. request body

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

5. response 예제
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

## 18. 세트 시작
Method | Path | Description
---- | ---- | ----
POST | /next-game-set | 다음 set 시작할 때 set 생성하고, set에 대한 정보 반환

1. request parameter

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

## 19. 비정상 종료
Method | Path | Description
---- | ---- | ----
DELETE| /abnormal-termination/{user-idx} | 대기실, 게임 중일 때 브라우저 종료하면 사용자는 게임, 대기실 정보에서 삭제

1. request parameter

Name | In | Type | Required | Description
---- | ---- | ---- | ---- | ----
user-idx | path | number | true| 종료하는 사용자의 인덱스

2. request body

3. response

status code : 200

4. request 예제

5. response 예제

