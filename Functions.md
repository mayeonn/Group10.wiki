## 1) int addSong(Song *s)

- 성공시 1 리턴, main에서 count+=   
<img width="385" src="https://user-images.githubusercontent.com/82192918/117559512-f70d8580-b0c0-11eb-8c39-88362963d892.png">  
  
- 실행결과
<img width="385" src="https://user-images.githubusercontent.com/82192918/117550339-c9055280-b07a-11eb-98be-423e35814d0d.png">


## 3) int updateSong(Song *s)

- selectDataNo 후에 해당 곡에 접근하여 정보 수정   
- 성공시 1 리턴   
<img width="385" src="https://user-images.githubusercontent.com/82192918/117559513-f96fdf80-b0c0-11eb-8208-9aafdd89052e.png">  
  
- 실행결과
<img width="385" src="https://user-images.githubusercontent.com/82192918/117550582-19c97b00-b07c-11eb-8785-7cc8fb4e00d5.png">


## 4) int deleteSong(Song *s)

- selectDataNo 후에 해당 곡에 접근하여 곡 삭제   
- 삭제는 likes = -1;    
- 성공시 1 리턴   
- main에서 count—;    
<img width="385" src="https://user-images.githubusercontent.com/82192918/117559514-fa087600-b0c0-11eb-9e54-ea96ff7a50b7.png">  
  
- 실행결과
<img width="385" src="https://user-images.githubusercontent.com/82192918/117550734-d7ed0480-b07c-11eb-9a80-1183256aa300.png">


## 7) int selectMenu()   

- 선택한 메뉴 번호 리턴   
<img width="385" src="https://user-images.githubusercontent.com/82192918/117560907-009cea80-b0cd-11eb-9683-2919001fa0d5.png">  
  
- 실행결과
<img width="385" src="https://user-images.githubusercontent.com/82192918/117560927-26c28a80-b0cd-11eb-8122-a82cb29d32f4.png">


## 8) int selectDataNum(Song *s, int count)

- 리스트 수정시 노래 항목들의 번호를 선택할때 필요한 함수
- 성공시 번호 no를 리턴  
<img width="385" alt="스크린샷 2021-05-10 오후 7 02 57" src="https://user-images.githubusercontent.com/74174059/117642530-57d0b700-b1c2-11eb-8121-97657ed44789.png">




