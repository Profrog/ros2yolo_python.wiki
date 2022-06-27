ros2에 대한 이론적 분석

![image](https://user-images.githubusercontent.com/26535065/175884265-83152640-9b9d-40f6-beb2-d78af877104e.png)

link : https://www.science.org/doi/10.1126/scirobotics.abm6074

robotic에 관련된 얘기 & 넒은 범위에서의 상업적 전개를 기대

ros2 안에는 “확장가능하고 안정적인 모듈식 아키텍처”
미들 시스템의 성장(modular하고 adaptable한)

또한 ros1의 성공 또한 영향을 미침
ro2는 DDS에 기초를 두고 잇음
	Data Distibution Service (DDS) :  communication에 중요한 하부구조를 사용하는 시스템
  	또한 미들웨어의 일종, 복잡한 네트워킹 프로그래밍을 단순화 하는 
  	그리고 implement “public-subscribe pattern”

		public-subscribe pattern : 메세징 패턴의 일종으로 호출된 publishers(특정한 receivers		에게만 	보내지 않는다. 대신 메세지 자체의 카테고리화 class안으로의 subscriber 			입장에서는 흥미로운 class를 제시, 해당하는 message를 받을 수 있다.


		(Me : 개인적인 문제점으로 고민사항 : 만약에 특정한  class의 tag로 선별하여 통신이 			이루어진다면 publishers 혹은 subscriber을 가장한 보안적 이슈가 생길 수 있지 않을까?)

		message queue 기반의 설계
			message queue : ipc를 사용한 software-engineering components 또는 같은 			프로세스 안애서의 inter-thread communication
				
				inter-process communication(ipc) : 메커니즘의 일종으로 오퍼레이팅 				시스템이 process가 공유 데이터를 관리하도록 process에 허락
		
			동시에 상호교류할 필요는 없다. 검색되기 전까지 차곡차곡 쌓인다.
			암시적 및 명시적인 사이즈의 큐 그리고 메시지의 부분집합을 담음

		
	node 사이에서 publish-subscribe pattern을 이용하여 데이터의 sending and receiving을 진행
	dds는 또한 data marshalling과 de-marshalling을 다룬다.
		 Serialization : 프로세스의 일종, data structure나 객체를 저장하거나, 전송하거나 			재구축하는 작업을 맡는다, 몇 가지 상황에서는 marshalling이라고 불린다.

	가장 큰 이점 중 하나는 dds를 사용하는 application의 분리됨 → 상호배제를 해결하는 더 적은 	시간




	mqtt : dds가 분배 프로세싱에 집중했다면 mqtt는 중앙 집중식의 data collection을 선호



![image](https://user-images.githubusercontent.com/26535065/175884424-174977a5-14d5-4c11-b064-cb2fc57657e3.png)


 dds는 ros2의 best-in-class-security를 가능하게 함( decoupled한 특성 덕분)

 related work 전까지

	

