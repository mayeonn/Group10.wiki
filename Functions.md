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
(저장된 함수가 없는 경우)  


<img width="700" alt="6load결과" src="https://user-images.githubusercontent.com/82192918/118389715-25153b80-b666-11eb-93f5-061cb03c1cc3.png">  
  

(저장된 함수가 있는 경우)  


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




