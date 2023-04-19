1.아두이노 IDE

2.설지 방법: 오른쪽 상단 파일> 환경설정> 추가 보드 매니저 URL > 오른쪽 버튼 클릭해야한다

3. ESP-32 Dev Module을 다운 받는다.

4. 업로드 하기 위해서는 오른쪽 상단에 '->' 표시 클릭

5. 다음으로는 아두이누에 코드를 작성 
[해결과정]
[1] ledpin = 2; 통해서 접근할 핀번호가 있어야 핀 제어 가능
[2] digitalWrite() = Hight 와 Low는 전압의 세기. 둘 중 하나라도 없으면 점등x 

int LED_BUILTIN = 2;

void setup(){
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop(){
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}

delay을 써서 깜빡이는 불빛 텀을 주었다.

6. 실행영상
https://user-images.githubusercontent.com/100738597/233096712-17f5421b-35e0-4a9a-8f29-abac692016bb.mp4

7. 오류 사항
(1) 라이브러리는 ESP32 Dev Module로 해야 한다. 없을 경우 라이브러리에서 다운 