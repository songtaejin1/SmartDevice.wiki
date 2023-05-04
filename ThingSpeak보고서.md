<strong>ThingSpeak란?</strong>
* IoT 디바이스에서 수집한 센서 데이터를 클라우드에 저장하고, 분석하는 것
* MATLAB을 사용한 분석도 제공하기 때문에 단순히 센서값 축적뿐만 아니라 정밀한 데이터 분석도 가능
* 분산 컴퓨팅 시스템
<HR>
<strong>ThingSpeak설정 방법</strong><br/><br/>

<b>1.</b> <b>ThingSPeak</b> 사이트 접속<br/>
<b>2.</b> 사이트 접속 한다음  내 채널 들어가서 새 채널 클릭!<br/>

![image](https://user-images.githubusercontent.com/100738597/236243785-ba8a5c1c-af28-4b81-9a4d-04f281ee78b3.png)

<b>3.</b> <b>새 채널</b> 클릭하면 이런 화면이 뜬다<br/>

![image](https://user-images.githubusercontent.com/100738597/236244273-bd4f0532-c3a6-4e6b-81b3-ed3196b719e3.png)

* <b>새 채널</b> 이름 칸에 넣고 싶은 이름 넣기<br/>
* 설명은 간단하게 자기 학번 넣기<br/>
* 온도 와 습도 두가지를 위해 필드1 에다가 temperature, 필드2 에다가 humidity 를 만든다<br/>

<b>4.</b> 위에 모든 활동을 <b>완료</b>하면 이런 화면이 나온다.

![THINGSPEAK3](https://user-images.githubusercontent.com/100738597/236245936-7f2b9008-6c3b-41fc-a388-621b8db9a431.png)

<HR>

<strong>아두이노 실행하기</strong><br/>

<b>1.</b> 아두이노에 들어가면 제일 먼저 해야할 것은 라이브러리 에서 <b>ThingSpeak by MathWorks</b> 를 다운 해야한다.<br/>

![THINGSPEAK4](https://user-images.githubusercontent.com/100738597/236250622-a3fa1489-e5db-4318-bcf2-4f1997dcb756.png)

<b>2.</b> 다음으로는 코드 작성해야 한다.<br/>
<u>기본적 코드를 알고 싶다면 <b>(1)sketch</b> - <b>(2)Include Library</b> - <b>(3)ThingSpeak</b></u><br/>

![image](https://user-images.githubusercontent.com/100738597/236252750-81d257ce-bce9-477a-98bd-34fc2b7f163b.png)
![image](https://user-images.githubusercontent.com/100738597/236252899-b02013dc-53ec-488d-882b-912e332a1e76.png)
![image](https://user-images.githubusercontent.com/100738597/236253014-91905ecf-ea2a-4efe-b9c0-64a1ef1f6eae.png)

<b>3.</b> 위의 코드를 작성하고 upload하면 된다.<br/>

<b>4.</b> 문제가 없을시 이런 화면이 뜨면 성공이다.<br/>

![THINGSPEAK6](https://user-images.githubusercontent.com/100738597/236253339-13e87888-69e4-4828-988f-a5f90f0bd733.png)

<HR>

<strong>주의 해야할 점</strong>
* 위에 코드를 보면 sside[] 부분과 pass[] 부분이 있는데 sside[]부분에는 현재 노트북과 연결 되어 있는 와이파이 아이디 pass[] 부분에는 그 와이파이 비밀번호를 적어야 한다.<br/>
* myChannelNumber 부분과 myWriteAPIKey 부분에는 밑에 그림과 같이 id를 myChannelNumber에다가 key에 적혀있는 것은 myWriteAPIkey 부분에다가 작성하면 된다.<br/>

![image](https://user-images.githubusercontent.com/100738597/236257164-7aa4f661-b51e-4a23-8a41-1f26e37e5ce7.png)
 
* 측정되는 시간을 바꾸고 싶으면 delay의 숫자를 바꾸면 된다. 

<HR>

<strong>오류 사항</strong>

![THINGSPEAK5](https://user-images.githubusercontent.com/100738597/236257748-57996985-9fe3-49aa-a047-710432e331a8.png)

모든걸 완료하고 업로드를 했는데 위에 같이 문장이 떠서 여러가지 시도 끝에 와이파이를 바꾸니 잘 되었다<br/>







