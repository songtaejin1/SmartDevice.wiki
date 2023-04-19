1. GND: - <br/>
   pinnumber: + <br/>

<strong>red LED를 사용하였다<br/></strong>
![2주차 점등1개](https://user-images.githubusercontent.com/100738597/233126454-07a56ba5-19e9-4d30-b480-e96c9ed046dd.jpg)

<strong>연결 방법!!<br/></strong>
1) green 선은 + 로 하였고 yellow 선은 - 로 선정하였습니다.<br/>
2) green 선은 GPIO21번과 연결하였고 yellow 선은 - 인 GND에다가 연결하였다.<BR>
3) 중간에 저항선을 연결한 이유는 전류가 흐름에있어서 넘치지 않게 하기 위해 + 와 - 사이에 저항선을 연결하였다.</br>

<strong>다음으로는 코드 입니다</strong>
![image](https://user-images.githubusercontent.com/100738597/233127843-d6730c91-dcd0-467a-9ed5-d62840609680.png)

2. 코드 설명<br/>
1) 코드에 표시되는 핀모드에다가 + 부분을 연결한 핀번호 21을 작성하였다<br/>
2) 두 개의 LED를 실행해야 하기 때문에 digitalwrite high 와 low부분을 1개씩 넣었다</br>

<strong>마지막으로는 실행 영상입니다.<br/></strong>
https://user-images.githubusercontent.com/100738597/233128363-e124da8b-8584-4d28-bd9d-a0e35125caeb.mp4

