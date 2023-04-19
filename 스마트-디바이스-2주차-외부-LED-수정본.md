1.아두이노 IDE

2.설치 방법: 오른쪽 상단 파일> 환경설정> 추가 보드 매니저 URL > 오른쪽 버튼 클릭해야한다

3.ESP-32 Dev Module을 다운 받는다.

4.업로드 하기 위해서는 오른쪽 상단에 '->' 표시 클릭

5.<span style="color:red">다음으로는 아두이누에 코드를 작성</span>

![image](https://user-images.githubusercontent.com/100738597/233100336-3f8d21ff-7d18-4270-b427-c4aefbfa891b.png)

6.실행영상
https://user-images.githubusercontent.com/100738597/233096712-17f5421b-35e0-4a9a-8f29-abac692016bb.mp4

7.오류 사항<br/>
(1) 라이브러리는 ESP32 Dev Module로 해야 한다. 없을 경우 라이브러리에서 다운 

8.해결과정<br/>
[1]int ledpin = 2;를 통해서 접근할 내부 LED핀의 핀번호를 가져오려해야 핀을 제어할 수 있다<br/>
[2]digitalWrite() 함수에서 인수 "HIGH"과 "LOW"는 전압을 주는 세기를 나타낸다. 둘 중 하나라도 없으면 실행되지 않는다.
