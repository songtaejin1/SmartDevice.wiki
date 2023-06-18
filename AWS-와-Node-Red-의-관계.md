<strong> AWS 와 Node-Red </strong> <BR>
AWS: 아마존에서 제공하는 클라우드 컴퓨팅 플랫폼을 구성하는 원경 컴퓨팅 서비스 모음입니다. 이러한 서비스는 전 세계 12개 지리적 지역에서 운영되며 성능, 스토리지, 데이터 베이스 및 분석과 같은 다양한 서비스 제공 한다. <BR>

Node-Red:  하드웨어 장치들, API, 온라인 서비스를 사물 인터넷의 일부로 와이어링 시키기 위해 본래 개발한 시각 프로그래밍 이고 그래픽 인터페이스를 통해 노드들을 연결하여 IoT 장치와 클라우드 서비스 흐름을 쉽게 구축 하는 것. <BR>

<HR>

<strog><U>AWS 와 Node-Red 관계 및 장/단점</U></strong> <BR>
AWS는 MQTT 프로토콜을 지원하며, Node-Red 에서는 AWS 와 Node-RED를 연결하여 데이터를 주고 받는 것입니다. 이 뜻은 애플리케이션 개발에 필요한 것들 입니다. <BR>

<strong>장점</strong> <BR>
- 안정성, 확장성 보안성 등에 강점을 보이며 클라우드 기능을 통해 다양한 기능을 구현할수 있다 <BR>
- 복잡한 방법들을 시각적으로 쉽게 구성하고 이를 통해 코드 작성 없이 애플리케이션을 쉽게 개발 가능 <BR>
- 다양한 노드들을 통해 AWS 서비스와 통합을 쉽게 만들수 있다 <BR>

<strong>단점</strong> <BR>
- 각각 다른 곡선을 가지고 있기 때문에 프로그래밍의 개념과 노드들의 사용법을 익혀야 한다. <BR>
- 복잡 플로우를 구성해야하기 때문에 복잡성으 관리하고 오류를 디버깅하는 것이 도전적일 수도 있다 <BR>
- 이용에 따라 다양한 비용이 발생할수 있고 서버 운영비용이 발생할수 있기때문에 조심해야 한다. <BR>

<HR>

<strong> string 전처리 해야하는 이유 </strong> <BR>
(1) 데이터 유효성 검사: 수신한 문자열 데이터가 올바른 형식인지 검사 <BR>
(2) 보안 및 취약점 방지: 악의적인 공격이나 취약점을 이용한 공격을 방지 <BR>
(3) 인코딩 및 디코딩: 통신에는 인코딩을 통해 데이터를 전송 할 수 있고 디코딩을 하여 복원 <BR>
(4) 문자열 형식 맞추기: 서로 다른 시스템간 데이터 교환에서는 문자열을 맞추는 것이 중요 <BR>
(5) 성능 개선: 문자열 데이터의 크기를 줄이거나 특정 문자열의 작업을 효율적으로 수 <BR>

<HR>

<strong> 코드 </strong>

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/ea5559a1-ade4-4a6a-8075-ec86b79a4929) 

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/df38396f-e98c-4163-8c22-8fa3276c4de9)

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/c4b4c2d7-bc12-41d2-891d-66a37a47e5be)

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/ef3b095f-3704-477c-bb67-7315f526f7a2)










 
