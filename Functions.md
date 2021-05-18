## 0) void readSong(Song s)
- song 하나 출력
<img width="600" alt="0read함수" src="https://user-images.githubusercontent.com/82192918/118389333-80dec500-b664-11eb-962c-fc8a3c7f9c40.png">  



## 1) int addSong(Song *s)

- 성공시 1 리턴, main에서 count+=   
<img width="600" alt="1add함수" src="https://user-images.githubusercontent.com/82192918/118389368-a2d84780-b664-11eb-9a31-8378363ce03f.png">
  
- 실행결과
<img width="600" alt="1add결과" src="https://user-images.githubusercontent.com/82192918/118389370-a5d33800-b664-11eb-810e-66ac87175bf5.png">



## 2) void listSong(Song *s, int count)
<img width="600" alt="2list함수" src="https://user-images.githubusercontent.com/82192918/118389413-d5824000-b664-11eb-80ce-49f06ffab0a7.png">  

- 실행결과  
<img width="600" alt="2list결과" src="https://user-images.githubusercontent.com/82192918/118389429-e6cb4c80-b664-11eb-935a-9adfca2da96d.png">


## 3) int updateSong(Song *s)
- selectDataNo 후에 해당 곡에 접근하여 정보 수정   
- 성공시 1 리턴   
<img width="600" alt="3update함수" src="https://user-images.githubusercontent.com/82192918/118389479-1f6b2600-b665-11eb-9a4e-20fcc2634bc4.png">
  
- 실행결과  

<img width="600" alt="3update결과2" src="https://user-images.githubusercontent.com/82192918/118389504-33af2300-b665-11eb-88c6-615cc5d18ee0.png">  


<img width="600" alt="3update결과" src="https://user-images.githubusercontent.com/82192918/118389501-314cc900-b665-11eb-9287-9193b9c1cf8a.png">  
  




## 4) int deleteSong(Song *s)

- selectDataNo 후에 해당 곡에 접근하여 곡 삭제   
- 삭제는 likes = -1;    
- 성공시 1 리턴   
- main에서 count—;    
<img width="600" alt="4del함수" src="https://user-images.githubusercontent.com/82192918/118389539-6527ee80-b665-11eb-9b06-dc227291c554.png">
  
- 실행결과  

 
<img width="600" alt="4del결과" src="https://user-images.githubusercontent.com/82192918/118389557-740ea100-b665-11eb-93a0-3126a3444554.png">  
   
   
       
<img width="600" alt="4del결과2" src="https://user-images.githubusercontent.com/82192918/118389560-7670fb00-b665-11eb-9014-7dce03ada0fd.png">





## 5) void savePlaylist(Song *s, int count)
- 현재 플레이리스트를 파일에 저장
- 다음 프로그램 실행시 저장한 플레이리스트 보존됨
<img width="800" alt="5save함수" src="https://user-images.githubusercontent.com/82192918/118389663-d8c9fb80-b665-11eb-9331-9532b35402bb.png">  
  
- 실행결과  
<img width="600" alt="5save결과" src="https://user-images.githubusercontent.com/82192918/118389662-d798ce80-b665-11eb-9234-806366894285.png">  
  



## 6) int loadPlaylist(Song *s)
- 프로그램 실행 처음에 실행됨
- 저장된 Song 수를 리턴하여 count에 할당
<img width="900" alt="6load함수" src="https://user-images.githubusercontent.com/82192918/118389720-28102c00-b666-11eb-8ef7-f94a16b327a0.png">   
  
- 실행결과  
(저장된 함수가 있는 경우)  


<img width="700" alt="6load결과" src="https://user-images.githubusercontent.com/82192918/118389715-25153b80-b666-11eb-93f5-061cb03c1cc3.png">  
  

(저장된 함수가 없는 경우)  


<img width="700" alt="6load결과2" src="https://user-images.githubusercontent.com/82192918/118389717-27779580-b666-11eb-8cf8-06a56880ff29.png">  
  



## 7) int selectMenu()   

- 선택한 메뉴 번호 리턴   
<img width="900" alt="7menu함수" src="https://user-images.githubusercontent.com/82192918/118389724-29d9ef80-b666-11eb-9fb3-020312d48f58.png">  
    
- 실행결과  
<img width="700" alt="7menu결과" src="https://user-images.githubusercontent.com/82192918/118389722-29415900-b666-11eb-83a8-4a0cbc9ec2e9.png">  
  



## 8) int selectDataNum(Song *s, int count)

- 리스트 수정시 노래 항목들의 번호를 선택할때 필요한 함수
- 성공시 번호 no를 리턴  
<img width="385" alt="스크린샷 2021-05-10 오후 7 02 57" src="https://user-images.githubusercontent.com/74174059/117642530-57d0b700-b1c2-11eb-8121-97657ed44789.png">




## 9) void searchSongName(Song *s, int count)

플레이 리스트에 있는 노래를 노래 제목으로 찾고싶을때 사용<br/> 
코드<br/>
<img width="454" alt="9번 코드" src="https://user-images.githubusercontent.com/74174059/118611067-6852e400-b7f7-11eb-9d3a-288aae1c96d0.png">

결과화면<br/>
<img width="354" alt="9 SearchName결과화면" src="https://user-images.githubusercontent.com/74174059/118611253-96d0bf00-b7f7-11eb-9692-3fddc118a08f.png">


## 10) void searchArtist(Song *s, int count) 

플레이 리스트에 있는 노래를 노래를 부른 아티스트의 이름으로 찾고싶을때 사용 <br/>
코드<br/>
<img width="450" alt="10번 코드" src="https://user-images.githubusercontent.com/74174059/118611440-d0092f00-b7f7-11eb-8cb3-dd39f571f6fe.png">

결과화면<br/>
<img width="342" alt="10 SearchArtist결과화면" src="https://user-images.githubusercontent.com/74174059/118611484-d9929700-b7f7-11eb-9339-10ce72fd2b40.png">


## 11) void searchAlbum(Song *s, int count)

플레이 리스트에 있는 노래를 노래가 담긴 앨범의 이름으로 찾고싶을때 사용  <br/>  
코드  <br/>  
<img width="439" alt="11번 코드" src="https://user-images.githubusercontent.com/74174059/118611561-f202b180-b7f7-11eb-8778-6c65696b3bd1.png">

결과화면  <br/>
<img width="398" alt="11 searchAlbum결과화면" src="https://user-images.githubusercontent.com/74174059/118611581-f9c25600-b7f7-11eb-8167-cb4cbe3fd55f.png">


## 12) void listBySongName(Song *s, int count)

플레이 리스트의 목록을 노래 제목순으로 정렬<br/>
코드<br/>
<img width="480" alt="12번 코드" src="https://user-images.githubusercontent.com/74174059/118611669-1199da00-b7f8-11eb-959f-ff4d0af09427.png">

결과화면<br/>
<img width="404" alt="12 ListbyName결과화면" src="https://user-images.githubusercontent.com/74174059/118611694-178fbb00-b7f8-11eb-9474-70df18aedf15.png">


## 13) void listByLikes(Song *s, int count)

플레이 리스트의 목록을 노래가 가지는 좋아요 개수순으로 정렬<br/>
코드<br/>
<img width="393" alt="13번 코드" src="https://user-images.githubusercontent.com/74174059/118611822-32622f80-b7f8-11eb-9e16-2f7f6f196e7c.png">

결과화면<br/>
<img width="320" alt="13 ListbyLikes결과화면" src="https://user-images.githubusercontent.com/74174059/118611866-38f0a700-b7f8-11eb-9448-ca1ecc513c53.png">


## 추가적으로 필요했던 함수들 
> 1) 정렬에 필요한 compare함수<br/> 
>> <img width="381" alt="정렬에 필요한 비교함수" src="https://user-images.githubusercontent.com/74174059/118611935-473ec300-b7f8-11eb-872f-931c64fb0a37.png">
<br/>

> 2) 오름차순 정렬함수 <br/> 
>> <img width="367" alt="오름차순 정렬함수" src="https://user-images.githubusercontent.com/74174059/118611984-51f95800-b7f8-11eb-89f9-41c8b6f0d6eb.png">





