1. [1]GND = - <br/>
   [2]pin = + <br/>
2. LED를 봤을때 긴쪽이 + <br/>
   LED를 봤을때 짧은쪽이 - <br/>

다음으로는 핀 번호 맵 이다.<br/>
![esp32pinmap](https://user-images.githubusercontent.com/100738597/233117263-1f795c9c-d6ca-468c-8bcc-b4ea072b39e5.png)

<strong>저는 red와 green LED 를 사용하였습니다.</strong>
![3주차 점등2개](https://user-images.githubusercontent.com/100738597/233118435-b46669c2-3486-4302-a3c8-958e6be01b8e.jpg)

<strong>연결 방법!!<br/></strong>
먼저 red PIN번호 GPIO21 에 연결하였고, green PIN번호 GPIO23 에 연결했다.<br/>
LED 긴 부분이 + 부분이기 때문에 PIN번호들은 LED 긴 부분과 연결하였습니다.<br/>
저항선 연결하는 이유는 전류가 흐르면서 넘쳐 문제가 발생하지 않기 하기 위해 저항선을 연결했다.<br/>
GND는 - 부분이기 때문에 LED 짧은 부분이랑 연결했다.<br/>

다음으로는 코드 이다.<br/>
![image](https://user-images.githubusercontent.com/100738597/233121617-be752250-f179-4e43-aec0-e6488d570b55.png)
