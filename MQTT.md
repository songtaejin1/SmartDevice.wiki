<strong> MQTT </strong>
시작하기에 앞서 먼저 MQTT에 관해 설명해 보겠다.
<HR>

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/f663b397-e9a4-43dd-8162-a8aa3609935e)<BR>

<strong><U>MQTT</U></strong>
1. 가볍고 효율적이다.<br>
2. 양방향 통신.<br>
3. 수백만 사물로 확장.<br>
4. 안정적인 메시지 전달.<br>
5. 신뢰할수 없는 네트워크 지원.<br>
6. 보안 활성화.<br>
<HR>

다음으로 <strong>MQTT</strong> 사용 사례<br>
1. 자동차<br>
2. 물류 센터<br>
3. 조작<br>
4. 집<br>
<HR>

![mqttclient화면](https://github.com/songtaejin1/SmartDevice/assets/100738597/5d86543b-d4b8-4f7f-b438-271edf627b26)

여기서 클라이언트id만 원하는 걸로 바꿉니다.<br>

![mqttclient두번째 페이지](https://github.com/songtaejin1/SmartDevice/assets/100738597/206755ff-b653-4cec-bf65-c234b77cc41a)

두번째 페이지로 넘어가면 위와 같은 사진이 뜹니다. 이 때 구독 창에다가 <strong>새 주제 구독 추가</strong>눌러서 temp, humid를 만듭니다. 만들면 메시지 라인에 숫자가 뜹니다.<br>
<HR>
<strong>코드 들어가기 앞서 다운받아야 할 것!</strong>

![mqttclient다운](https://github.com/songtaejin1/SmartDevice/assets/100738597/076014be-6973-4f50-9b7f-a9525a5e5ba0)


<strong>다음으로는 코드 입니다</strong>

#include <EspMQTTClient.h>

#include <DHT.h>

#define DHTTYPE DHT11

DHT dht(13, DHTTYPE);

float temp1,humid1;

char temp[10];

char humid[10];

EspMQTTClient client(

"Ip-time1", // SSID

"songtaejin123456789", // PW

"broker.mqtt-dashboard.com", // MQTT Broker 서버 IP

"MQTT_TestClient", // 클라이언트 이름

1883// MQTT 포트번호

);

void setup()

{

Serial.begin(115200);

dht.begin();

client.enableDebuggingMessages();

client.enableLastWillMessage("TestClient/lastwill", "I am going offline");

}

void onConnectionEstablished(){

}

void loop() {

client.loop();

temp1 = dht.readTemperature();

humid1 = dht.readHumidity();

sprintf(temp, "%.2f" ,dht.readTemperature());

sprintf(humid, "%.2f" ,dht.readHumidity());

Serial.print(F("Humidity : "));

Serial.println(humid1);

Serial.print(F("Temperature : "));

Serial.println(temp1);

client.publish("temp", temp);

client.publish("humid", humid);

delay(5000);

}

<strong>결과</strong>

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/e3aebf81-3169-44af-aa7a-cc0cae5f55fc)
![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/75595e98-02ac-46bd-88a0-ee3e399efab5)
<HR>

<strong>문제점 및 수정사항</strong>
1. 와이파이 연결로 인해 실행이 되지 않았다. [휴대폰 핫스팟을 통해 해결]
2. DHT11 을 잘못 연결해서 실행이 되지 않았다. [DHT11 재 연결후 해결 완료]











