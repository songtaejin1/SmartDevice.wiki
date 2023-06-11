![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/3d83d8c2-e98b-4117-ab27-592049aa07ec)

<strong>목차</strong>
1. AWS 및 클라우드 설명 <BR>
2. AWS 디바이스 생성 방법 <BR>
3. 코드 <BR>
4. AWS 실습을 통해 배운점 <BR>
<HR>
<strong>AWS 설명</strong> <BR>
(1) Amazon Web Service 약자 <BR>
(2) 서버, 네트워크 등 인프라 전체 빌려주는 서비스 <BR>
(3) 다양한 서비스를 제공하고 있어서 AWS가 제공하는 서비스 만으로 필요한 기능 구축 가능 <BR>
(4) 대표적인 서비스 : Amazon EC2, Amazon S3 <BR><BR>

<strong>클라우드 설명</strong> <BR>
(1) 데이터를 보관, 정리, 분석하고 새로운 서비스를 빠르게 추진할 수 있도록 <U>각종 인프라와 IT 기술을 빌려주는 서비스</U><BR>

(2) 언제 어디서나 인터넷을 통해서 접속이 가능한 환경 <BR>

(3) 3가지 형태의 클라우드 <BR>
- 퍼블릭 클라우드 <BR>
- 하이브리드 클라우드 <BR>
- 프라이빗 클라우드 <BR>

(4) 핵심 서비스 <BR>
- IaaS <BR>
- PaaS <BR>
- SaaS <BR>
- EaaS <BR>

![img](https://github.com/songtaejin1/SmartDevice/assets/100738597/51464c34-74de-435d-bd12-ac196b9035ec)
<HR>
<strong>AWS 디바이스 생성 방법</strong><br>
(1)

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/2a8193dd-c394-4bd3-8889-afb37040b369)<BR>

[무료 계정 아이디 생성] <BR>
(2) AWS IoT console -> Register a new thing -> Crete a single thing 선택 <BR>
(3) 새 항목 MyNewESP32 지정 후 필드는 기본값 설정 <BR>
(4) Create certificate 클릭 후 thin cert 와 private key 그리고 Amazon Root CA1 을 다운로드 한다. <BR>
(5) Activate, Attach a policy 선택 <BR>
(6) Policy 추가 건너뛴 후 Register Thing 선택 <BR>
(7) AWS Iot console 메뉴에서 Secure, Policies, Creat a policy 선택 <BR>
(8) Policy 이름을 ESP32Policy 로 바꾼 후 Advanced 선택
(9) Policy 템플릿을 붙여 넣기 
<HR>

<strong>코드</strong> <BR>
![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/b09c5a46-d915-4170-b67a-471f335a65a4)

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/59e82db9-6af5-4eec-8737-88d6b1efc5a0)

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/cb732f4e-038d-43fb-a569-8cbc7cafc0f0)

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/4c4fffae-80a5-4020-8f36-bd2fa6378829)

![image](https://github.com/songtaejin1/SmartDevice/assets/100738597/bac2a24c-8067-437e-8872-496fa1ba5794)
<HR>

<strong>실습을 통해 배운점</strong> <BR>
- AWS 에 대해 자세히 알아볼수 있었다 <BR>
- 클라우드 에 대해 알수 있게 되었다 <BR>
- AWS 와 클라우드 용어에 대해 알게 되었다. <BR>

<strong>오류사항 과 해결 방법</strong> <BR>
- 가정용 핫스팟을 사용하였지만 연결이 잘 안돼 -> 휴대폰 핫스팟을 통해 문제 해결 <BR>










