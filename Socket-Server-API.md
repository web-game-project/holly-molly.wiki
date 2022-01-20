## Summary
Event Name | Function 
---- | ----
create room | [방 생성](#방-생성)
delete room | [방 삭제](#방-삭제)
edit room | [방 정보 수정](#방-정보-수정)
change member count | [방 멤버 변동](#방-멤버-변동)
change game status | [방 상태 변동](#방-상태-변동)
enter room | [방 입장](#방-입장)
exit room | [방 퇴장](#방-퇴장)
change member ready | [레디 상태 변경](#레디-상태-변경)
change member color | [색 변경](#색-변경)
change host | [방장 변경](#방장-변경)
chat| [채팅 보내기](#채팅-보내기)
chat | [채팅 받기](#채팅-받기)
draw | [그림 좌표 전송](#그림-좌표-전송)
draw | [그림 좌표 받기](#그림-좌표-받기)
start set | [세트 시작](#세트-시작)
vote | [투표 결과](#투표-결과)
wait human answer | [인간 답안 제출 대기](#인간-답안-제출-대기)
submit human answer | [인간 답안 제출 완료](#인간-답안-제출-완료)
start game | [게임 시작 정보](#게임-시작-정보)
get interim result | [중간 결과](#중간-결과)
get final result | [최종 결과](#최종-결과)
send next turn | [다음 순서 받을 준비 완료](#다음-순서-받을-준비-완료) 
get next turn | [다음 순서 받기](#다음-순서-받기)

<br>

## 방 생성

Event Name | Description 
---- | ----
create room | 모든 클라이언트들에게 새로 생성된 대기실 정보 전송

### 1. detail
생성된 대기실을 대기실 리스트에 추가하기 위해  <br>
서버에서 모든 클라이언트들에게 새로 생성된 대기실 정보를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 생성될 때 부여되는 방 인덱스
room_name| string | 방 제목
room_mode | string | 방의 게임 난이도
room_start_member_cnt | number | 게임 시작 인원 (정원)
room_current_member_cnt | number | 게임 현재 인원
room_status | string | 대기실 상태(게임중/대기중)

### 3. data 예제
```javascript
{
    "room_idx": 30,
    "room_name": "이거만하고잘거다",
    "room_mode": "hard",
    "room_start_member_cnt": 5,
    "room_current_member_cnt": 1,
    "room_status": "waiting"
}
```
<br>

## 방 삭제

Event Name | Description 
---- | ----
delete room | 모든 클라이언트들에게 삭제된 대기실 정보 전송
 
### 1. detail
삭제된 대기실을 대기실 리스트에서 제거하기 위해 <br>
서버에서 모든 클라이언트들에게 삭제된 대기실 정보를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 삭제하는 방 인덱스

### 3. data 예제
```javascript
{
    "room_idx": 1
}
```
<br>

## 방 정보 수정
Event Name | Description 
---- | ----
edit room | 모든 클라이언트들에게 수정된 대기실 정보 전송 

### 1. detail
특정 대기실에서 대기실 정보를 수정했을 때 발생하는 이벤트로, 총 2가지 경우를 위해 전송한다. <br>
1. 수정된 대기실의 정보를 대기실 리스트에 반영하기 위해 <br>
2. (정보가 수정된) 대기실의 클라이언트들에게 방 정보가 수정되었음을 알려주기 위해 (인원 칸 수 수정, 방 제목 수정) <br>

서버에서 모든 클라이언트들에게 수정된 대기실의 정보를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 수정한 방의 인덱스
room_name | string | 수정한 방의 제목
room_mode | string | 수정한 방의 난이도
room_start_member_cnt | number | 수정한 방의 게임 시작 인원 (정원)

### 3. data 예제
```javascript
{
    "room_idx": 5
    "room_name": "초보자 환영",
    "room_mode": "easy",
    "room_start_member_cnt": 5
}
```
<br>

## 방 멤버 변동
Event Name | Description 
---- | ----
change member count | 모든 클라이언트들에게 수정된 대기실 인원 수 전송
 
### 1. detail
(특정 대기실에 사용자가 입장/퇴장 시) 수정된 대기실 인원 수를 대기실 리스트에 반영하기 위해 <br>
서버에서 모든 클라이언트들에게 수정된 대기실 인원 수를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 방의 인덱스
room_member_count | number | 방의 인원

### 3. data 예제
```javascript
{
    "room_idx" : 1,
    "room_member_count" : 1,
}
```
<br>

## 방 상태 변동
Event Name | Description 
---- | ----
change game status | 모든 클라이언트들에게 수정된 대기실 상태 전송
 
### 1. detail
특정 대기실이 게임 시작/게임 종료 시 발생하는 이벤트로, 총 2가지 경우를 위해 전송한다. <br>
1. 수정된 대기실의 상태를 대기실 리스트에 반영하기 위해 <br>
2. (게임이 시작된) 대기실의 클라이언트들에게 게임이 시작되었음/게임이 종료되었음을 알려주기 위해 <br>

서버에서 모든 클라이언트들에게 수정된 대기실의 상태를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 방의 인덱스
room_status | string | 대기실 상태(게임중/대기중)

### 3. data 예제
```javascript
{
    "room_idx" : 1,
    "room_status" : "waiting"
}
```
<br>

## 방 입장
Event Name | Description 
---- | ----
enter room | 같은 대기실에 있는 클라이언트들에게 새로 들어온 user에 대한 정보 전송

### 1. detail
새로 들어온 user의 정보를 대기실에 표시하기 위해 <br>
서버에서 새로 들어온 user와 같은 대기실에 있는 클라이언트들에게 새로 들어온 user의 정보를 전송한다.

### 2. data 

Name | Type | Description
---- | ---- | ----
user_idx | number | 새로 들어온 user의 index 
user_name | string | 새로 들어온 user의 name
user_color | string | 새로 들어온 user의 color

### 3. data 예제
```javascript
{
    "user_idx" : 10,
    "user_name " : "hailie",
    "user_color" : "RED"
}
```
<br>

## 방 퇴장
Event Name | Description 
---- | ----
exit room| 같은 대기실/게임방에 있던 클라이언트들에게 퇴장한 user에 대한 정보 전송
 
### 1. detail
대기실/게임에서 퇴장한 user를 대기실/게임에 표시 및 반영하기 위해 <br>
서버에서 퇴장한 user와 같은 대기실/게임에 있는 클라이언트들에게 퇴장한 user의 idx를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
user_idx | number | 나간 user의 index
user_color | string | 나간 user의 color
user_name | string | 나간 user의 name

### 3. data 예제
```javascript
{
    "user_idx" : 10,
    "user_color": "RED",
    "user_name": "테스트"
}
```
<br>

## 레디 상태 변경
Event Name | Description 
---- | ----
change member ready | 같은 대기실에 있는 클라이언트들에게 user의 레디 상태 전송
 
### 1. detail
(user가 ready 상태를 변경하면) 변경된 user의 ready 상태를 대기실에 표시 및 반영하기 위해 <br>
서버에서 ready 상태가 변경된 user와 같은 대기실에 있는 클라이언트들에게 ready 상태가 변경된 user의 idx와 그 user의 ready 상태를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
user_idx | number | 레디 상태가 변경된 user의 index
user_ready | boolean | user의 (변경된) 레디 상태

### 3. data 예제
```javascript
{
    "user_idx" : 10,
    "user_ready" : false
}
```
<br>

## 색 변경
Event Name | Description 
---- | ----
change member color | 같은 대기실에 있는 클라이언트들에게 바뀐 색 정보 전송
 
### 1. detail
(user가 색을 변경하면) 변경된 user의 바뀐 색을 대기실에 표시 및 반영하기 위해 <br>
서버에서 색이 변경된 user와 같은 대기실에 있는 클라이언트들에게 색이 변경된 user의 idx와 그 user의 색을 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
user_idx | number | 레디 상태가 변경된 user의 index
before_color | string | user의 변경 전의 색
current_color | string | user의 변경된 색

### 3. data 예제
```javascript
{
    "user_idx" : 10,
    "before_color" : "ORANGE",
    "current_color" : "YELLOW"
}
```
<br>

## 방장 변경
Event Name | Description 
---- | ----
change host | 같은 대기실에 있는 클라이언트들에게 바뀐 방장에 대한 정보 전송
 
### 1. detail
(방장이 대기실에서 퇴장하여 방장이 변경되었을 때) <br> 
변경된 방장의 정보를 대기실에 표시하고, 방장의 ready/start 버튼을 변경하기 위해 <br>
서버에서 방장이 변경된 대기실에 있는 클라이언트들에게 새로 방장이 된 user의 idx를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
user_idx | number | 방장 user의 index

### 3. data 예제
```javascript
{
    "user_idx" : 10
}
```
<br>

## 채팅 보내기
Event Name | Description 
---- | ----
chat | 특정 클라이언트가 메시지 전송
 
### 1. detail
같은 대기실에 있는 사람들에게 메시지를 전송하기 위해 <br>
클라이언트가 서버로 메시지를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
user_color | string | 발신자 색
msg | string | 전송할 메시지

### 3. data 예제
```javascript
{
    "user_color" : "#FFFFFF",
    "msg" : "누가 봐도 j가 사람이다!!!"
}
```
<br>

## 채팅 받기
Event Name | Description 
---- | ----
chat | 같은 대기실에 있는 클라이언트에게 메시지 전송
 
### 1. detail
(user가 새 메시지를 전송했을 때, 즉 클라이언트로부터 'chat' 이벤트를 받았을 때) <br>
받은 메시지를 같은 대기실에 있는 클라이언트의 채팅방에 표시하기 위해 <br>
서버에서 채팅을 보낸 user와 같은 대기실에 있는 클라이언트들에게 채팅을 보낸 user의 idx와 user가 보낸 메시지를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
user_idx | number | 발신자 index
user_name | string | 발신자 이름
user_color | string | 발신자 색
msg | string | 전송할 메시지

### 3. data 예제
```javascript
{
    "user_idx" : 10,
    "user_name" : "hailie",
    "user_color" : "#FFFFFF",
    "msg" : "누가 봐도 j가 사람이다!!!"
}
```
<br>

## 그림 좌표 전송

Event Name | Description 
---- | ----
draw | 같은 대기실에 있는 클라이언트들에게 그리고 있는 그림의 좌표 전송

### 1. detail
같은 대기실에 있는 사람들에게 그리고 있는 그림의 좌표를 전송하기 위해 <br>
클라이언트가 서버로 좌표를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 그림 그리는 사람의 room index
color | string | 그림 그리는 유저의 색
previous_x| number | 전의 좌표 x
previous_y | number | 전의 좌표 y
current_x | number | 현재 좌표 x
current_y | number | 현재 좌표 y

### 3. data 예제
```javascript
{
   "room_idx": 1,
   "draw_info": {
       "color": "#000000",
       "previous_x": 374.3999996185303,
       "previous_y": 358.3999996185303,
       "current_x": 374.3999996185303,
       "current_y": 358.3999996185303
   }
}
```
<br>

## 그림 좌표 받기

Event Name | Description 
---- | ----
draw | 같은 대기실에 있는 클라이언트들에게서 받는 그림 좌표 

### 1. detail
(user가 좌표를 전송했을 때, 즉 클라이언트로부터 'draw' 이벤트를 받았을 때) <br>
받은 좌표를 같은 대기실에 있는 클라이언트의 그림판에 그리기 위해 <br>
서버에서 좌표를 보낸 user와 같은 대기실에 있는 클라이언트들에게 그림을 그린 user가 보낸 좌표를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
color | string | 그림 그리는 유저의 색
previous_x| number | 전의 좌표 x
previous_y | number | 전의 좌표 y
current_x | number | 현재 좌표 x
current_y | number | 현재 좌표 y

### 3. data 예제
```javascript
{
   "color": "#000000",
   "previous_x": 374.3999996185303,
   "previous_y": 358.3999996185303,
   "current_x": 374.3999996185303,
   "current_y": 358.3999996185303
}
```
<br>

## 세트 시작

Event Name | Description 
---- | ----
start set | 게임의 다음 세트가 시작되었음을 알림 

### 1. detail
(게임의 다음 세트가 시작되었을 때=방장이 다음 세트 시작 request를 날렸을 때) <br>
방장과 같은 게임방에 있는 클라이언트들에게 다음 세트가 시작했음과 세트의 정보를 알리기 위해<br>
서버에서 방장과 같은 게임방에 있는 클라이언트들에게 다음 세트의 정보를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
before_game_set_img | string | 이전 세트의 그림판 사진
before_game_set_human_answer | string | 이전 세트의 인간이 입력한 답안
before_game_set_keyword | string | 이전 세트의 키워드
current_game_set_idx | number | 이번 세트의 인덱스
user_list[ ] | list | 게임방의 멤버들의 목록
user_list[ ].user_idx | number | 사용자의 인덱스
user_list[ ].game_member_order | number | 사용자의 순서
user_list[ ].user_color | string | 사용자의 color 번호
user_list[ ].user_name | string | 사용자의 이름

### 3. data 예제
```javascript
{
    "before_game_set_img": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAA6oAAAIACAIAAAAE7gZ1AAA...",
    "before_game_set_keyword": "카레",  
    "before_game_set_human_answer": "망고",
    "current_game_set_idx ": 30,
    "user-list": [{"user_idx": 1, "game_member_order": 2, "user_color": "YELLOW", "user_name": "닉네임1"}, {}, {}]
}
```
<br>

## 투표 결과

Event Name | Description 
---- | ----
vote | 게임방의 클라이언트들이 모두 투표를 완료하여 투표 결과를 전송

### 1. detail
게임방의 클라이언트들이 모두 투표를 완료하여, 투표 결과를 게임방에 있는 클라이언트에게 알리기 위해<br>
서버에서 게임방에 있는 클라이언트들에게 투표 결과를 전송한다.<br>
이 정보는 인간, 유령 모두에게 전송되는 결과이다.

### 2. data

Name | Type | Description
---- | ---- | ----
vote_rank[] | list | 득표수 순위(후보) 리스트
vote_rank[].user_idx | number | 사용자 인덱스
vote_rank[].user_name | string | 사용자 이름
vote_rank[].game_rank_no | number | 득표 순위

### 3. data 예제
```javascript
{
    "vote_rank": [{"user_idx": 1, "user_name": "홍길동", "game_rank_no": 2}, {}, ...]
}
```
<br>


## 인간 답안 제출 대기

Event Name | Description 
---- | ----
wait human answer | 게임방의 클라이언트들(유령)이 서버에게 인간의 답안 제출을 기다리고 있다고 알림 

### 1. detail
(게임의 인간이 답안을 제출할 타이밍일 때) <br>
게임방의 클라이언트(유령)이 인간의 답안 제출을 기다리고 있음을 서버에게 알리기 위해 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
game_set_idx | number | 게임 세트 인덱스

### 3. data 예제
```javascript
{ 
   "game_set_idx": 1536 
}
```
<br>


## 인간 답안 제출 완료

Event Name | Description 
---- | ----
submit human answer | 게임방의 클라이언트들에게서 인간이 답안을 제출했다고 알림 

### 1. detail
(게임의 인간이 답안을 제출했을 때) <br>
답안 제출을 완료했음/제출 시간이 지났음을 같은 게임방에 있는 클라이언트에게 알리기 위해<br>
서버에서 인간과 같은 게임방에 있는 클라이언트들에게 인간이 답안을 제출했음을 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
human_submit | boolean | 인간이 답안을 제출하거나 제출 시간이 지났음을 의미

### 3. data 예제
```javascript
{
   human_submit: true
}
```
<br>


## 게임 시작 정보

Event Name | Description 
---- | ----
start game | 모든 클라이언트들에게 게임 정보 전달

### 1. detail
게임을 시작할 때 생성되는 정보를 전달하기 위해  <br>
서버에서 같은 대기실에 있는 모든 클라이언트들에게 새로 생성된 대기실 정보를 전송한다. <br>
()

### 2. data

Name | Type | Description
---- | ---- | ----
game_idx | number | 게임 시작했을 때의 게임 인덱스
game_set_idx | number | 첫 번째 set 인덱스
user_list[ ] | list | 게임방의 멤버들의 목록
user_list[ ].user_idx | number | 사용자의 인덱스
user_list[ ].user_name | string | 사용자의 이름
user_list[ ].game_member_order | number | 사용자의 순서
user_list[ ].user_color | string | 사용자의 color 번호

### 3. data 예제
```javascript
{
    "game_idx": 2,
    "game_set_idx": 1,
    "user_list": [{"user_idx": 1, "user_name": "헬로", "game_member_order": 2, "user_color": "GREEN"}, {}, {}]
}
```
<br>


## 중간 결과

Event Name | Description 
---- | ----
get interim result | 같은 대기실에 있는 클라이언트들에게 중간 결과 전송

### 1. detail
중간 결과를 출력하기 위해 <br>
서버에서 같은 대기실에 있는 클라이언트들에게 최종 결과를 전송한다.

### 2. data

Name | Type | Description
---- | ---- | ----
winner | string | 이기고 있는 팀 (human or ghost or same)

### 3. data 예제
```javascript
{
    "winner": "human"
}
```
<br>


## 최종 결과

Event Name | Description 
---- | ----
get final result | 같은 대기실에 있는 클라이언트들에게 최종 결과 전송

### 1. detail
최종 결과를 출력하기 위해 <br>
서버에서 같은 대기실에 있는 클라이언트들에게 최종 결과를 전송한다.

### 2. data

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
human_color | string | 인간 유저의 색
human_name | string | 인간 유저의 이름

### 3. data 예제
```javascript
{
    "one_game_set_human_score": 1, 
    "two_game_set_human_score": 2, 
    "three_game_set_human_score": 0, 
    "total_game_set_human_score": 3,
    "one_game_set_ghost_score": 1,
    "two_game_set_ghost_score": 2, 
    "three_game_set_ghost_score": 0, 
    "total_game_set_ghost_score": 3,
    "human_color": "RED",
    "human_name": "테스트"
}
```
<br>


## 다음 순서 받을 준비 완료

Event Name | Description 
---- | ----
send next turn | 다음으로 그릴 순서를 받을 준비가 완료되었다는 것을 전송

### 1. detail
준비가 되었으니 다음 사람의 순서로 넘어가자는 이벤트를 서버에 전달한다.
(참고사항: 이벤트를 호출하고 5초 내에 get next turn 이벤트를 받지 못 한다면 네트워크에 문제 생겼으므로 강제종료 -> 강제종료는 서버에서 처리)

### 2. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 방 번호
user_idx | number | 사용자의 인덱스
member_count | number | 전체 멤버 수 
draw_order | number | 그림 순서

### 3. data 예제
```javascript
{
    "room_idx": 5,
    "user_idx": 1,
    "member_count": 5,
    "draw_order": 1
}
```
<br>


## 다음 순서 받기

Event Name | Description 
---- | ----
get next turn | 다음 순서로 넘어가라는 신호 받기

### 1. detail
다음 순서로 넘어가기 위해 <br>
서버에서 같은 대기실에 있는 클라이언트들에게 "success" 문자를 전송한다. 

### 2. data

Name | Type | Description
---- | ---- | ----
data| string | 성공 메시지

### 3. data 예제
```javascript
{
    "data": "success"
}
```
<br>