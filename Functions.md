## 1) int addSong(Song *s)

- 성공시 1 리턴, main에서 count+=   
![1function](https://user-images.githubusercontent.com/82192918/117559512-f70d8580-b0c0-11eb-8c39-88362963d892.png)
![1](https://user-images.githubusercontent.com/82192918/117550339-c9055280-b07a-11eb-98be-423e35814d0d.png)

## 3) int updateSong(Song *s)

- selectDataNo 후에 해당 곡에 접근하여 정보 수정   
- 성공시 1 리턴   

![3](https://user-images.githubusercontent.com/82192918/117550582-19c97b00-b07c-11eb-8785-7cc8fb4e00d5.png)

## 4) int deleteSong(Song *s)

- selectDataNo 후에 해당 곡에 접근하여 곡 삭제   
- 삭제는 likes = -1;    
- 성공시 1 리턴   
- main에서 count—;    

![4](https://user-images.githubusercontent.com/82192918/117550734-d7ed0480-b07c-11eb-9a80-1183256aa300.png)

## 7) int selectMenu()   

- 선택한 메뉴 번호 리턴   

![7](https://user-images.githubusercontent.com/82192918/117550776-12ef3800-b07d-11eb-835f-3d13845f435c.png)

