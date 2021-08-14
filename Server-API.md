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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /login | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter
2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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

## 2. 방 리스트 조회
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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

## 7. 색 변경
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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

## 13. 투표
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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

## 14. 마피아 제시어 입력
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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

## 15. 투표 결과
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
## 18. 세트 시작
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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

## 19. 비정상 종료
메소드 | 경로 | 설명
---- | ---- | ----
POST | /room-list | 닉네임 적고 시작하기 누를 때, 아이디 생성하고 회원 정보 반환

1. request parameter

속성 | 타입 | 필수 | 설명
---- | ---- | ---- | ----
room-start-row | integer | 선택 | 페이지 번호
mode | string | 선택 | 모드 (easy / hard)
room-start-member-cnt | integer | 선택 | 인원

2. request body

속성 | 타입 | 설명
---- | ---- | ----
name | string | 사용자가 입력한 이름

3. response

status code : 200

속성 | 타입 | 설명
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
