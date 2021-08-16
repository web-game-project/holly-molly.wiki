## Sammary
Event Name | Function 
---- | ----
room-create | [방 생성](#방-생성)
room-delete | [방 삭제](#방-삭제)
room-edit | [방 수정](#방-수정)
room-member-count | [방 멤버 가져오기](#방-멤버-가져오기) <= 임시
chatting | [채팅](#채팅)
<br>

## 방 생성

Name | Description 
---- | ----
room-create | 방 생성하고 나서 방에 입장하고, 방 리스트에 추가하기 위해 모든 클라이언트에게 방 정보 전송
 
1. data

Name | Type | Description
---- | ---- | ----
room_idx | number | 방 idx
room_name| string | 방 제목
room_mode | string | 게임 난이도
room_start_member_cnt | number | 게임 시작 인원 (정원)