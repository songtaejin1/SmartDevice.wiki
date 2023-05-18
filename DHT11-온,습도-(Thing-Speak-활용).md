<strong>목차</strong><br>
1. 코드 및 결과</br>
2. 실습하면서 알게된점 과 해결방법</br>
<HR>

<strong>코드</strong>

![온,습도 코드1](https://github.com/songtaejin1/SmartDevice/assets/100738597/fa4fb84b-9048-4f89-a8e0-b68212132013)

![온,습도 코드2](https://github.com/songtaejin1/SmartDevice/assets/100738597/1e224852-619a-4012-8633-f90914cad1cc)

![온,습도 코드3](https://github.com/songtaejin1/SmartDevice/assets/100738597/328c08c3-c26e-47ad-a6a5-2955321553b4)

<strong>코드 설명</strong>
* SSID에는 와이파이 이름, PASSWORD에는 와이파이 비밀번호</br>
* 온, 습도를 하기 위해서 DHT11을 연결했다!</br>

![온습도dht11사진](https://github.com/songtaejin1/SmartDevice/assets/100738597/7e68f286-1333-47b1-bf56-acfc5bac9e0e)</br>
위에 사진이 DHT11 연결 사진 입니다</br>

* SERVER는 thingspeak 주소, KEY에는 나의 thingspeak key 번호 입력 을 했다</br>
<hr>

<strong>결과</strong>

![온,습도](https://github.com/songtaejin1/SmartDevice/assets/100738597/e0ca8a40-c419-42d1-bfa1-8967df0a3b3f)
<hr>

<strong>오류사항 및 해결</strong>
1. 와이파이 문제로 인해 connect   ing network 이런식으론 떠서 와아피이을 후정해 보니 되었다            
2. dht11 데이터 연결은  #define DHT13번에 꼭 연결해냐 한다


