# webRTC (web Real time communication)
webRTC는 실시간 음성, 영상, 데이터를 교환할 수 있는 P2P 기술이다. 서로 다른 네트워크에 있는 2개의 클라이언트 간 미디어 포맷 등을 상호 연동하기 위한 협의과정이 필요하다.  
이 프로세스를 시그널링이라고 부른다.  

시그널링 : 서로 다른 네트워크에 있는 2개의 클라이언트 간 미디어 포맷 등을 상호 연동하기 위한 협의 과정이다. 서로 실시간 미디어를 주고 받기 위해 서로 사전 작업을 하는 것으로 이해

두 디바이스를 사이에 webRTC 커넥션을 만들기 위해, 인터넷 네트워크에서 그 둘을 연결 시키는 작업을 해줄 signaling server가 필요하다.   
여기서 중요한 점은 시그널링 서버는 시그널링 데이터 내용을 몰라도 된다는 것이다.  
SDP이지만, 몰라도 큰 문제가 되진 않는다. 메세지의 내용들은 그저 시그널링 서버를 통해 상대편으로 가기만 하면 된다.  
중요한 점은 ICE Subsystem이 신호 데이터를 다른 피어에게 보내도록 지시하면, 다른 피어는 이 정보를 수신하여 자체 ICE subsystem에 전달하는 방법을 알고 있다는 것이다.   

즉, WebRTC에서 Peer는 음성, 영상 또는 데이터를 교환하는 통신 상대입니다. 예를 들어, 두 사용자가 비디오 통화를 할 때, 그 두 사용자가 바로 Peer입니다. Peer 간의 연결은 다음과 같은 과정을 거칩니다:  

Signaling 과정: 두 Peer는 중앙 서버를 사용해 서로에게 연결을 제안하고 정보를 교환합니다. 이 과정은 WebSocket 같은 프로토콜을 이용합니다.  
ICE(Interactive Connectivity Establishment) 과정: Peer 간에 가능한 경로(네트워크)를 찾고, NAT 방화벽을 넘어 연결을 설정합니다.  
Direct Media Exchange: 연결이 성립되면 음성, 비디오 또는 데이터 스트림이 Peer 간에 직접 전달됩니다.  
따라서 WebRTC에서 Peer는 통신하는 두 장치나 애플리케이션을 의미하며, P2P 연결은 두 Peer가 직접 데이터를 주고받는 구조를 말합니다.  

![](https://doublems.github.io/assets/postphoto/20210720/img_1.png)

1~4는 Offer-Answer에 관한 내용이고 WebRTC가 아닌 SDP를 생성하여 서로 주고 받으며 시그널링을 수행한다고 한다.  
SDP는 Session Description Protocol로 RFC 4566에 규정된 스트리밍 미디어의 초기화 인수를 기술하고 협상하기 위한 것이다.  



![](https://doublems.github.io/assets/postphoto/20210720/img_3.png)

webRTC CodeLab Alice와 Bob 두명의 Peer가 있다. Alice와 Bob은 서로 SDP 기반의 Offer와 Answer 메시지를 주고 받는다.  

1. Alice 가 SDP 형태의 Offer 메시지를 생성한다.  
2. Alice가 생성된 Offer 메시지를 본인의 LocalDescription으로 등록한다.  
3. Alice가 Offer메시지를 시그널링 서버에게 전달한다.  
4. 시그널링서버는 상대방 Bob을 찾아서 SDP 정보를 전달한다.  
5. Bob은 전달받은 Offer메시지를 본인의 RemoteDecsription에 등록한다.  
6. Bob은 Answer 메시지를 생성한다.  
7. 생성된 Answer 메시지를 본인의 LocalDescription으로 등록한다.  
8. Bob은 Answer 메시지를 시그널링서버에게 전달한다.  
9. 시그널링서버는 상대방 Alice를 찾아서 Answer 메시지를 전달한다.  
10. Alice는 전달받은 Anser 메시지를 본인의 RemoteDescription에 등록한다.  


ICE 협상 (ICE Negotiation)
SDP를 서로 교환한 후, 각 Peer Alice와 Bob은 서로의 주소 값을 알기 위해 ICE Candidate를 교환한다. 이때 사용되는 기술이 NAT Traversal이다.  

ICE(Interactive Connectivity Establishment)는 P2P 네트워킹에서 두 컴퓨터가 가능한 한 직접 서로 통신하는 방법을 찾기 위해 컴퓨터 네트워킹에 사용되는 기술
각 ICE 메세지들은 두 개의 컴퓨터를 서로 연결하기 위한 정보들에 덧붙여 프로토콜(TCP or UDP), IP 주소, 포트 넘버, 커넥션 타입 등을 제안한다.  

정리하면,  
WebRTC에서 시그널링서버는 이런일을 한다고 생각하면 쉽다.  
- 각 Peer간 SDP 메시지 Offer, Answer 를 전달해주고, ICE 후보를 주고 받을 수 있도록 돕는 서버  
- Peer 관리를 해주는 포워딩 서버  


웹소켓은 L7에서 동작하는 실시간 웹브라우저 통신 프로토콜이다. 사전적 정의는 아래와 같다.  

웹소켓 프로토콜은 HTTP 풀링과 같은 반이중방식에 비해 더 낮은 부하를 사용하여 웹 브라우저(또는 다른 클라이언트 애플리케이션)과 웹 서버 간의 통신을 가능케 하며, 서버와의 실시간 데이터 전송을 용이케 한다. 이는 먼저 클라이언트에 의해 요청을 받는 방식이 아닌, 서버가 내용을 클라이언트에 보내는 표준화된 방식을 제공함으로써, 또 연결이 유지된 상태에서 메시지들을 오갈 수 있게 허용함으로써 가능하게 되었다. 이러한 방식으로 양방향 대화 방식은 클라이언트와 서버 간에 발생할 수 있다. - 

webRTC에서 시그널링서버는 각 Peer간 SDP 메시지 Offer, Answer를 전달해주고, ICE후보를 주고 받을 수 있도록 돕는 서버  

Peer 관리를 해주는 포워딩 서버  


![](https://doublems.github.io/assets/postphoto/20210720/img_9.png)





## 참조
https://developer.mozilla.org/ko/docs/Web/API/WebRTC_API/Signaling_and_video_calling

