(room_id는 number가 될지 string이 될지 좀 더 생각 필요)

## Sammary
Event Name | Function 
---- | ----
room-create | [방 생성](#방-생성)
room-delete | [방 삭제](#방-삭제)
room-edit | [방 수정](#방-수정)
room-member-count | [방 멤버 가져오기](#방-멤버-가져오기) <= 임시
room-entry | [방 입장](#방-입장)
room-exit | [방 퇴장](#방-퇴장)
room-member-ready | [레디 상태 변경](#레디-상태-변경)
room-member-color | [색 변경](#색-변경)
room-host | [방장 변경](#방장-변경)
chatting | [채팅](#채팅)
<br>

## 방 생성

Event Name | Description 
---- | ----
room-create | 방 생성하고 나서 방에 입장하고, 방 리스트에 추가하기 위해 모든 클라이언트에게 방 정보 전송

(내가 생각한 순서 : 방 생성하고 입장 -> 방 정보 생성되고 조회한 후 그 정보를 가지고 /room/room_idx 페이지로 이동(대기실 페이지) -> 이 때 조회한 정보를 가지고 뿌려줌)

1. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 생성될 때 부여되는 방 인덱스
room_name| string | 방 제목
room_mode | string | 방의 게임 난이도
room_start_member_cnt | number | 게임 시작 인원 (정원)
<br>

## 방 삭제

Event Name | Description 
---- | ----
room-delete | 방 삭제하고, 방 리스트에서 삭제하기 위해 모든 클라이언트에게 방 정보 전송
 
1. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 삭제하는 방 인덱스
<br>

## 방 수정
Event Name | Description 
---- | ----
room-edit | 방 정보 수정하고, 같은 room에 있는 클라이언트에게 방 정보 전송 

(방 리스트 쪽에도 보내야하므로 모든 클라이언트에게도 보내야하는데 다른 room에 있는 클라이언트에게는 보낼 필요 없으니까 더 생각 필요)
 
1. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 수정한 방의 인덱스
room_name | string | 수정한 방의 제목
room_mode | string | 수정한 방의 난이도
room_start_member_cnt | number | 수정한 방의 게임 시작 인원 (정원)
<br>

## 방 멤버 가져오기
Event Name | Description 
---- | ----
room-member-count | 방에 사용자가 입장하면, 방 리스트에서 멤버가 바뀌어야하므로 모든 클라이언트에게 인원 정보 전송
 
1. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 방의 인덱스
room_member_count | number | 방의 인원

<br>

## 방 입장
Event Name | Description 
---- | ----
chatting | 같은 room에 있는 클라이언트에게 메시지 전송
 
1. data

Name | Type | Description
---- | ---- | ----
room_id | number | 전송할 room 번호 (네임스페이스) 
name | string | 발신자 이름
msg | string | 전송할 메시지

<br>

## 방 퇴장
Event Name | Description 
---- | ----
chatting | 같은 room에 있는 클라이언트에게 메시지 전송
 
1. data

Name | Type | Description
---- | ---- | ----
room_id | number | 전송할 room 번호 (네임스페이스) 
name | string | 발신자 이름
msg | string | 전송할 메시지

<br>

## 레디 상태 변경
Event Name | Description 
---- | ----
chatting | 같은 room에 있는 클라이언트에게 메시지 전송
 
1. data

Name | Type | Description
---- | ---- | ----
room_id | number | 전송할 room 번호 (네임스페이스) 
name | string | 발신자 이름
msg | string | 전송할 메시지

<br>

## 색 변경
Event Name | Description 
---- | ----
chatting | 같은 room에 있는 클라이언트에게 메시지 전송
 
1. data

Name | Type | Description
---- | ---- | ----
room_id | number | 전송할 room 번호 (네임스페이스) 
name | string | 발신자 이름
msg | string | 전송할 메시지

<br>

## 방장 변경
Event Name | Description 
---- | ----
chatting | 같은 room에 있는 클라이언트에게 메시지 전송
 
1. data

Name | Type | Description
---- | ---- | ----
room_id | number | 전송할 room 번호 (네임스페이스) 
name | string | 발신자 이름
msg | string | 전송할 메시지

<br>

## 채팅
Event Name | Description 
---- | ----
chatting | 같은 room에 있는 클라이언트에게 메시지 전송
 
1. data

Name | Type | Description
---- | ---- | ----
room_id | number | 전송할 room 번호 (네임스페이스) 
name | string | 발신자 이름
msg | string | 전송할 메시지

<br>