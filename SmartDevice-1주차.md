2023년 3월 10일 스마트 디바이스 실습 보고서
코드:
intLED_BUILTIN = 2;
void setup(){
// initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}
// the loop function runs over and over again forever
void loop(){
  digitalWrite(LED_BUILTIN, HIGH);// turn the LED on (HIGH is the voltage level)
  delay(1000);// wait for a second
  digitalWrite(LED_BUILTIN, LOW);// turn the LED off by making the voltage LOW
  delay(1000);// wait for a second
}
오류사항: 컴파일 에러가 떠서 확인해보니 연결된 장치가 ESP32S2 Dev Module 이였습니다. ESP32 Dev Module 로 변경하니 오류사항이 해결 되었습니다. 

https://user-images.githubusercontent.com/100738597/226078457-61e9b2d7-426a-42b1-9a56-b930a436e0b8.mp4

