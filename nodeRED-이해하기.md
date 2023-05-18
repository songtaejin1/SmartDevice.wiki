<strong>목차</strong>
1. nodeRED 이해하기</br>
2. 플로우 구성 및 노드 설정</br>
3. 결과 및 후기</br>
<hr>

<strong> nodeRED 이해하기</strong>

<U> nodeRED란 Node.js위에서 작동되는 것으로 Node.js에서 웹에 get을 요청하는 방법</U></br>



<strong>플로우 구성 및 노드 설정</strong>

![노드레드1](https://github.com/songtaejin1/SmartDevice/assets/100738597/22f091d5-41ca-4985-9656-2f075ef64d92)</br>

플로우 구성 이유는 Node-RED에서 그 값을 일고 디버그창에 나타내기 위해 순서를 HTTP IN - FUNCTION - HTTP Re - Debug 로 구성하였다 </br>

<strong>노드 설정</strong>
1. HTTP IN 노드 설정</br>

![속성메소드1](https://github.com/songtaejin1/SmartDevice/assets/100738597/da969536-c57e-45a6-8aed-60854549e06f)</br>
<hr>

2. function 노드 설정</br>
<strong>코드</strong></br>
msg.payload = msg.payload.temperature;</U></br>
<hr>

3. HTTP 노드 설정</br>

![http1](https://github.com/songtaejin1/SmartDevice/assets/100738597/c829a792-ae0a-4c8c-bc5a-a7c6fabbac43)</br>

HTTP Response 노드는 HTTP에서 request가 성공했음을 알려주는 상태코드로 간략하게 200 작성</br>
<hr>

4. Debug 설정</br>

![디버그1](https://github.com/songtaejin1/SmartDevice/assets/100738597/34ebbddd-60e6-4056-a9c3-114314a8defb)</br>

대상을 msg로 설정</br>
<hr>

<strong>5.결과</strong>

![Node-red결과1](https://github.com/songtaejin1/SmartDevice/assets/100738597/67c6f920-bc65-4454-80bc-6036fb17eea3)</br>

![Node-red결과2](https://github.com/songtaejin1/SmartDevice/assets/100738597/0294f759-e205-4ff8-9050-0f071cc7e549)




