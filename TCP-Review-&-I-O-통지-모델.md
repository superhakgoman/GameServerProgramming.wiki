#TCP Review, I/O 이벤트 통지 모델#
##TCP Review##
###TCP Nagle###
**패킷을 사용한 통신 방식**

* 보내는 쪽에서는 전달하려는 데이터를 적절히 쪼개서 사전에 정의한 패킷 형태로 포장해서 송신함
* 받는 쪽에서는 받은 패킷을 파싱해서 패킷 자체에 대한 정보와 내부의 본 목적에 해당하는 데이터를 취득하고, 무사히 수신했다는 의미로 발신자에게 ACK 신호를 송신한다.
* 패킷 방식에서 발생하는 문제점
	* 본래 보내고자 했던 데이터의 크기와 무관하게, 사전에 정의한 패킷의 크기는 일정하기 때문에 효율 문제가 발생한다.
		* 보내려는 데이터는 2바이트뿐인데, 패킷 헤더가 40바이트?
		* 작은 크기의 데이터가 주로 송신된다면?
		* 서버에 접속한 사용자가 아주 많다면 패킷을 조립하는 작업에만 엄청난 시간이 투입되지 않을까?

**Nagle 알고리즘**

* 송신하려는 데이터가 발생했을 때, 이를 바로 보내지 않고 버퍼에 축적한다.
* 수신자로부터 ACK 신호가 오게 되면 버퍼에 모아두었던 데이터를 패킷화하여 송신 
* 송신하는 패킷의 개수가 줄어들기 때문에 그만큼 네트워크 효율이 증가
* 반대로 ACK 신호를 기다리고 있는 시간만큼 반응성에는 손해
* ![Nagle Algorithm](http://www.devians.net/pic/nagle.jpg)
* Nagle ON/OFF 제어
	* TCP 소켓에서는 기본적으로 Nagle 알고리즘을 적용하고 있으며, 이를 해제하려면 `TCP_NODELAY` 옵션을 사용해야 한다.
	* `setsockopt(sock, IPPROTO_TCP, TCP_NODELAY, (char *) &flag, sizeof(int)); `
	([http://forum.falinux.com/zbxe/index.php?document_srl=448212&mid=network_programming#216](http://forum.falinux.com/zbxe/index.php?document_srl=448212&mid=network_programming#216))
	* 위의 코드에서 flag 값이 1이면 Nagle off, 0이면 Nagle on
* 게임서버에서의 응용
	* 게임서버는 한 서버에서 다수의 클라이언트를 상대해야 함
		* 적은 유저에게 매 순간의 데이터가 실시간 전송되는 것을 보장하는 것보다 더 많은 유저에게 일정 수준의 성능이 항시 보장되는 것이 우선(일 것이라고 생각함)
		* I/O 횟수를 줄이는 것이 성능향상의 지름길 -> 그렇다면 Nagle을 쓰는 경우가 많을 것
	* 효과가 있는지는 모르겠지만 북미에서는 클라이언트 레벨에서 Nagle을 꺼서 체감 속도를 늘려보고자 하는 시도가 종종 있는 듯 
		* [Thread: An Old Trick to Improve Latency! Disabling your Nagle Algorithm.](http://forum.square-enix.com/ffxiv/threads/106661-An-Old-Trick-to-Improve-Latency!-Disabling-your-Nagle-Algorithm.)
	* 검색해 보니 클라측 컴퓨터의 Nagle 옵션을 끄는 꼼수가 패스트핑이라고 불리면서 실제 게임 플레이에 이득을 볼 수 있다는 식으로 유행하는 듯함... 진짜로 게임상에서 유의미한 차이가 난다면 그건 게임 디자인에 뭔가 문제가 있다고 봐야 하는 것이 아닌가 싶은데 
		* [FASTPING 온라인 게임에서 필수인가?](http://urzenith.dothome.co.kr/?p=26)
		* [다양한 종류의 패스트핑, 이건 어떠신가요? - 인벤 커뮤니케이션즈](http://www.inven.co.kr/webzine/news/?site=aion&news=85427)


###TCP 상태 확인###
**3-way handshaking**
	
* ![TCP Connection](https://www.usenix.org/legacy/event/bsdcon02/full_papers/lemon/lemon_html/img1.png)
	* TCP에서는 위와 같이 클라이언트와 서버가 3회에 걸쳐 신호를 주고받은 뒤 ESTABLISHED 상태가 되고, 이후 FIN 신호를 주고받아 CLOSE 되기 전까지 연결 상태를 유지한다.

**TCP 단절 감지**

* 위에서 본 바와 같이, 상호 `FIN` 신호를 주고받기 전에는 연결 상태가 유지되고 있는 것으로 간주하는 특성 탓에 실제로는 데이터를 주고받지 않음에도 소켓을 대기하고 있게 되는 유령 세션의 존재가 발생한다.
* 네트워크는 원래 수시로 끊어졌다가 도로 붙었다가 한다. '어떻게 연결이 끊어지지 않게 유지할 것인가'가 아니라 '어차피 끊어져도 기계는 반복작업이 가능하니까 사용자가 최대한 덜 불편하게 하자' 가 네트워크가 발전해 온 방향.
	* 상대가 수신한 게 확인될 때까지 쏜 데이터 반복해서 쏘거나
	* 연락을 주던 애가 갑자기 침묵해도 제한 시간이 지나가기 전에는( == `TIMEOUT` 이전에는) 다시 저쪽에서 반복작업으로 쏜 데이터가 들어올 것이라고 믿고 계속 기다리는 등 (여기서 `침묵한 상대`가 실제로는 더이상 연결을 지속할 수 없는 상황이거나 그럴 용의가 없음을 알아낼 수 없기에 발생하는 것이 `유령 세션`)
* TCP state diagram으로 확인
	* ![TCP state diagram](https://upload.wikimedia.org/wikipedia/commons/f/f6/Tcp_state_diagram_fixed_new.svg)
	* 일단 한번 연결이 성립되고 나면 `FIN` 신호를 통해 `CLOSE`로 진입하기 전에는 `ESTABLISHED` 상태가 유지되기 때문에 실제로 `ESTABLISHED`와 `CLOSE` 사이에 존재할 수 있는 다른 상태에 대한 검출이 불가능 
		* 연결이 물리적으로 완전히 단절되어서 `FIN` 신호도 주고받을 수 없다든가
		* 클라이언트가 `FIN`신호를 쏘긴 쐈는데 `TIME_WAIT` 없이 바로 종료해버리고, 중간에 뭔가 잘못되어서 서버가 신호를 받지 못했다든가
* 게임 서버에서 단절 감지하고 처리하기
	* 연결이 유지되어 있는지 확인하는 패킷을 송신, 응답 여부에 따라 단절 판정을 내림.
	* 소켓 옵션의 `SO_KEEPALIVE` 사용
	* `int setsockopt( (SOCKET) s, (int) SOL_SOCKET, (int) SO_KEEPALIVE, (char *) optval, (int) optlen);`
	* [MSDN : SO_KEEPALIVE socket option](https://msdn.microsoft.com/ko-kr/library/windows/desktop/ee470551%28v=vs.85%29.aspx)
	
**TCP LINGER 옵션**

* TCP 소켓을 사용한 프로그램에서 소켓이 닫힐 때 (`closesocket()`이 호출되었을 때), send 버퍼에 데이터가 남아 있으면 어떻게 되는가?
	* 버퍼째로 폭파하고 그냥 소켓 종료?
	* 버퍼 내용물이 모두 전송될 때까지 대기?
		* 상대가 받지 않으면 영원히 종료되지 않는 프로그램?
		* 반복해서 송신시도 해 보고 안 되면 포기?
* 이런 문제를 어떻게 처리할 것인지를 결정하는 것이 LINGER 옵션
	* `linger`구조체([MSDN : linger structure](https://msdn.microsoft.com/ko-kr/library/windows/desktop/ms739165%28v=vs.85%29.aspx))에 사용 여부와 강제 종료까지의 대기 시간을 지정한 뒤 `setsockopt()`로 등록
		* `linger.l_onoff` : LINGER 옵션 사용 여부. 1이면 사용.
		* `linger.l_linger` : 옵션 적용 후, 소켓 종료 시에 send 데이터가 모두 전송될 때까지 대기하는 시간을 설정. 데이터가 모두 전송되지 않았더라도 대기시간이 경과하면 강제 종료한다.
* LINGER 옵션의 내용에 따른 동작방식
	* `linger.l_onoff = 0`인 경우 : 애플리케이션에서는 `closesocket()`함수가 즉시 리턴되며(Non-Blocking), 운영체제 레벨에서 4-way handshaking에 따른 우아한 종료(Grace Shutdown)을 실시한다. 
	* `linger.l_onoff = 1`이고 `linger.l_linger = 0`인 경우 : send 버퍼에 남아 있던 데이터를 모두 파기하고 `closesocket()`함수를 즉시 리턴함 (그럼 이 경우엔 Blocking인 것인가 생각했는데 답을 아직 못 찾음.. 굳이 구분할 필요는 없을테니 그대로 Non-Blocking이지 않을까)
	* `linger.l_onoff = 1`이고 `linger.l_linger > 0`인 경우 : 우선 첫 번째 경우와 같은 방식으로 종료를 시도하나, `linger.l_linger` 값만큼의 시간(단위는 second)이 지나도 종료되지 않는 경우 자비없이 처형한다.

**우아한 종료(Graceful Shutdown)**

* ![TCP Connection termination](https://upload.wikimedia.org/wikipedia/commons/thumb/5/55/TCP_CLOSE.svg/375px-TCP_CLOSE.svg.png)
* 	TCP의 4-way handshaking 방식을 예로 들면, 연결 종료시에 Initiator와 Receiver는 다음과 같은 과정을 거치게 된다.    
		1. Initiator가 `FIN`송신      
		2. Receiver가 1번의 `FIN` 수신 후 확인의 의미로 `ACK` 송신      
		3. Receiver는 애플리케이션에 정의된 종료 작업을 수행하고 이것이 완료되면 자신도 `FIN`을 송신한다.      
		4. Initiator가 `FIN` 수신 후 이에 대한 `ACK` 송신      
* 그런데 이 때, Receiver가 `FIN` 전송 전에 보냈던 패킷이 네트워크 사정으로 인해 (라우팅 단계에서 헤맸다든가 유실돼서 재전송했다든가) `FIN`보다 늦게 도착할 가능성이 있다.
	* _TCP 모델에서 패킷의 도착순서는 보장되지 않는다!_
* 이런 사태를 예방하기 위해 Initiator는 Receiver가 보낸 `FIN`을 수신하더라도 바로 세션을 종료하지 않고 일정 시간 동안 (혹시 올지도 모르는) 패킷을 기다리는 과정을 거친다.
	* 이 부분이 위의 state diagram에 나왔던 `TIME_WAIT` 상태 
	* 그러나 연결이 제대로 종료된 것이 맞다면 패킷을 기다리는 시간이 무의미한 부하가 될 수도 있음
	* 서버측에는 `TIME_WAIT` 상태인 세션 개수가 생기면 생길 수록 손해
		* 만약 서버 측에서 생성할 수 있는 세션이 최대치에 도달했는데, 그 중 절반이 `TIME_WAIT` 상태라면????
* 따라서 서버 측의 세션은 `TIME_WAIT`에 들어가는 일이 없도록 하자는 것이 우아한 종료(Graceful Shutdown)의 골자
	* `TIME_WAIT` 상태는 반드시 Initiator에게 생김
	* 서버가 아닌 클라이언트가 Initiator가 되도록 보장해야 한다
	* 클라이언트가 `FIN` 전송과 `closesocket()` 호출을 서버보다 먼저 수행하도록 설계
	* 서버가 `FIN` 수신 후 `ACK`를 보낸 뒤 LINGER 옵션을 적용한 상태로 closesocket() 수행 
		* 이 시점에서 서버가 더 송신할 데이터는 없으므로 데이터 파기를 걱정할 필요가 없음
		* 행여 클라이언트쪽 문제로 서버가 마지막 `ACK`를 받지 못하고 기다린다거나 하는 문제를 예방


----

##I/O 이벤트 통지 모델##
###Synchronous vs Asynchronous###

**Syncronous (동기식)**

* 네트워크에서, 요청이 제시되면 그에 대한 결과가 돌아오고 나서 다음 처리를 하는 것이 보장되면 동기식
	* 따라서 동기식으로 작동하는 함수들은 실행 순서가 보장된다 (앞선 작업이 종료되고 나서 다음 작업을 시작하기 때문)
* 동기식 사례 : 풍선 터뜨리기
	* 바늘로 풍선을 찌르면 즉시 터진다
	* 풍선을 찌르는 요청에 대한 결과를 중간에 다른 작업 하면서 기다리거나 하지 않고 그 자리에서 바로 받음
	* 즉 '일단 풍선을 찌른 뒤 내버려 두고, 책 좀 읽으면서 기다리다가 터지는 소리가 들리면 무슨 작업을 개시한다' 같은 흐름이 불가능함

**Asyncronous (비동기식)**

* 요청에 대한 결과가 언제 돌아올 지 확정되어 있지 않고, 프로그램도 요청에 대한 결과를 받은 뒤 다음 작업을 실행하는 것이 아니라 요청이 완료되었을 때 어떤 작업을 실행할지 등록해 놓고 다른 일을 함
	* 그래서 비동기식으로 작동하는 함수들은 정해진 완료 순서가 없다 (똑같은 코드에 A함수와 B함수가 들어 있다면 언제는 A함수가 먼저 완료될 수도 있고 B 함수가 먼저 완료될수도 있고..)
	* 비동기로 동작하는 함수의 결과값을 이용한다거나 하는 이유로 실행 순서에 제어가 필요할 경우는 콜백을 사용해서 등록해야 한다
* 비동기식 사례 : 웹브라우저 이미지 로딩
	* [CANVAS 기반 게임](https://superhakgoman.github.io/games/touchDodge/)을 만들 때 겪었던 에러
	* index.html이 로드되면 이미지 엘리먼트 몇 가지를 이러저러하게 화면에 그리도록 코딩
	<code>document.addEventListener("load", doThis, false); // 페이지의 load 이벤트 발생 = index.html 로드 완료 
	function doThis(){
		// 필요한 이미지 몇 가지를 화면에 그리는 함수 내용
	}
	</code>
	* 결과 : 웹 페이지를 로드하면 멀쩡히 게임이 실행되거나, `doThis()` 함수에서 지정한 이미지 엘리먼트를 찾을 수 없다는 에러 메시지가 뜨면서 정지됨
	* 알고보니 웹 브라우저에서 '페이지가 로드되었다' 라는 것은 '마크업 문서를 모두 읽어 와서 화면에 무엇을 표시하면 될지 파악이 끝났다' 는 의미였음
		* 이미지나 비디오 같은 엘리먼트들의 다운로드가 완료되었는지의 여부는 보장하지 않음 -> 이미지 다운로드가 완료됐는지는 신경쓰지 않고 페이지에 포함되어 있는 자바스크립트 코드를 실행 -> 그런데 자바스크립트 코드에 이미지 파일을 다루는 부분이 있다 -> 분기
			* 필요한 이미지 파일의 다운로드가 끝났다 -> 정상 작동
			* 안 끝났다 -> '??? 이런 파일 없는데요?' -> 에러
		* 웹브라우저는 우선 마크업을 분석한 뒤 필요한 파일들에 대해 추가로 리퀘스트를 보내 받아오는 방식으로 동작한다...! 
		* 동기식에서처럼 '페이지를 구성하는 모든 요소를 차례대로 내려받은 뒤 마지막 파일까지 준비가 끝났으면 최종적으로 사용자에게 통지'하는 방식일 것이라 기대한 것이 문제의 원인
	* 사용하는 모든 이미지 엘리먼트에 대해 '이 엘리먼트가 로드되면 `loadComplete++`을 실행하라' 는 콜백을 등록하고 `loadComplete`가 총 이미지 개수와 같아질 때까지 코드 전체를 실행되지 않도록 대기시켜서 해결


###Blocking vs Non-Blocking###

**Blocking**

* 요청에 대한 응답이 돌아올 때까지 프로그램 실행이 중단되는 것
* 해당 요청을 송신한 함수 내에서 작업이 멈춰 있다 (blocked)
* 상사가 찾아와서 창고에 쌓인 재고가 얼마나 되는지 물어봤다고 가정
	* 상사를 세워 두고 후임을 창고로 보낸다
	* 마냥 기다림
	* 후임이 돌아와 재고 수를 보고하면 그대로 기록해 상사에게 건네 줌


**Non-Blocking**

* 응답이 들어오는지 여부와는 무관하게 함수 실행은 종료하고, 관련 내용은 필요할 때 에러코드 등의 자료구조를 참조해서 작업하도록 함
* 요청을 보내는 함수의 실행이 막히지 않고 종료되기 때문에 전체 작업의 효율성은 증가
* 위와 같은 재고확인 작업을 해야 한다고 가정
	* 일단 상사에게 빈 보고서를 던진다
	* 후임을 창고로 보냄
	* 후임이 돌아오기 전까지는 모든 재고확인 요청에 대해 빈 보고서를 집어던지는 것으로 대응한다


**File I/O와 Blocking vs Non-Blocking**

* 일반적으로 파일 입출력은 Blocking 방식
	* 파일 작업 동안 프로그램 진행은 멈춤
	* 디스크나 네트워크 접근 시에 병목이 크다는 것을 생각하면 Blocking 방식을 그대로 사용하는 것이 부적절할 수 있음
* WINAPI의 `ReadFile`이나 `WriteFile`함수에는 Blocking을 할 것인지 아닌지를 옵션으로 지정할 수 있는 기능이 있다.
	* [`ReadFile`을 `FILE_FLAG_OVERLAPPED`옵션 적용해 호출하면 즉시 `FALSE`를 반환하고, 읽기 작업이 끝날 때까지 `GetLastError` 함수에서 `ERROR_IO_PENDING`을 반환하게 된다](https://msdn.microsoft.com/en-us/library/windows/desktop/aa365467%28v=vs.85%29.aspx#synchronization_and_file_position).
	* [`WriteFile`에서도 마찬가지](https://msdn.microsoft.com/en-us/library/windows/desktop/aa365747%28v=vs.85%29.aspx#synchronization_and_file_position)


**소켓에서 Blocking vs Non-Blocking**

* 소켓은 기본적으로 Blocking 동작
* Non-Blocking으로 동작하게 하기
	* C : `fcntl()` 함수에 `O_NONBLOCK` 플래그 적용
	<code>int flags;
        flags = Fcntl(sockfd, F_GETFL, 0);
        Fcntl(sockfd, F_SETFL, flags | O_NONBLOCK);</code>
    * Windows : [`ioctlsocket()` 함수 사용](https://msdn.microsoft.com/ko-kr/library/windows/desktop/ms738573%28v=vs.85%29)
    <code>int ioctlsocket(
	 *_In_*    SOCKET s,
	 *_In_*     long cmd,
	 *_Inout_*  u_long *argp
	 );
    </code>
	    * `cmd`에 입력하는 인자에 따라 상태가 변화
		    * `FIONBIO` : * 0이면 Blocking, 0이 아니면 Non-Blocking으로 설정


### I/O 이벤트 통지 모델 ###

**구세대 네트워크 I/O 방식(예 : 아파치 웹서버)**

* 기본적으로 Blocking 모델
* 동시 처리를 위해 각 연결별로 스레드를 생성해서 사용함
* 스레드가 많아지면 많아질수록 context switching에 들어가는 비용이 커짐
	* 동시 접속자 수가 많아질수록 심각해진다
	* I/O 이벤트 통지 모델의 필요성

**SELECT 방식**

	int select(
		int nfds,   //select 함수가 관리하는 파일 그룹이 포함하는 파일의 개수
		fd_set* readfds,  // 읽을 데이터가 있는지 검사하는데 사용하는 비트 테이블
		fd_set* writefds, // 쓸 데이터가 있는지 검사
		fd_set* exceptfds, // 예외 사항이 있는지 검사
		struct timeval* timeout // timeout 시간 동안 기다리고 변경이 없을 때 0 반환. NULL인 경우 무한 대기. 0이면 즉시 반환
	);
	
* fd_set에 등록된 여러 파일들 중 데이터에 변화가 생긴 것들을 알려줌
* fd_set은 1024비트짜리 비트 필드. 데이터 변화가 있는 소켓에 대응하는 필드의 값을 1로 설정한다
	* 어느 소켓이 어느 필드에 대응되는지는 정해져 있음(같은 번호인 곳)
* 장점 :
	* 여러 소켓이나 I/O 에 대해서 하나의 스레드로 처리할 수 있게 함
		* 스레드 개수 줄어듦 = 효율성 상승
* 단점 : 
	* 동시에 처리가능한 소켓 개수가 많아도 1024개로 제한
	* 매회 검색시마다 배열 전체를 탐색하므로 O(n)의 복잡도	
	* 데이터 처리가 오래 걸리는 작업인 경우 비효율적 (동기 I/O이므로)
* Sync vs Async?
	* 한 번에 하나씩 처리하고 즉시 결과 확인 -> Sync
* Blocking vs Non-Blocking?
	* 확인한 소켓에 변동사항이 없으면 바로 리턴 -> Non-Blocking

**EPOLL 방식**

* event + poll
* select와 비슷하지만 배열을 일일이 검색하는 대신, 이벤트 풀에 이벤트 관리 대상 파일을 집어넣고, 이벤트가 발생할 때까지 대기하다가 이벤트가 발생하면 해당 파일의 목록을 받아와 작업을 수행함
* 이벤트 발생 여부 검사는 운영체제가 담당
* 장점 :
	* 데이터 변경이 일어난 파일을 찾기 위해 루프를 돌 필요가 없음
	* 동시에 관리 가능한 갯수에 제한이 없음
	* select 방식과 마찬가지로 스레드 절약
* 단점 :
	* 리눅스에서만 사용 가능
	* 구현이 비교적 어렵다
* Sync vs Async?
	* 이벤트 통지는 Async하게 받음
	* 목록 처리 시에는 한 번에 하나씩 처리하고 즉시 결과 확인 -> Sync
* Blocking vs Non-Blocking?
	* 확인한 소켓에 변동사항이 없으면 바로 리턴 -> Non-Blocking

####Windows I/O 통지 모델####
**WSAEventSelect**

* 이벤트 객체와 select 함수를 사용한 비동기 입출력 모델
* 소켓에 입출력 이벤트가 발생하면 비동기 입출력 개시
	* epoll과 유사
* 동작방식
	1. `WSACreateEvent()` : 이벤트를 관리할 소켓에 대한 이벤트 객체 설정 
	2. `WSAEventSelect() `: 이벤트 객체를 소켓에 연동
	3. `WSAWaitForMultipleEvents()` : 이벤트 대기
	4. 소켓에  변화가 생기면 이벤트 객체가 신호 상태가 되며, `WSAWaitForMultipleEvents()`가 이벤트가 발생한 객체들의 목록을  반환한다.
	5. `WSAEnumNetworkEvents()` 함수로 이벤트 객체의 종류를 확인한 뒤 처리
* 장점: 
	* select나 epoll과 마찬가지로 스레드 부담이 적음
	* 윈도 프로시저를 사용하지 않아도 쓸 수 있음
* 단점 :
	* 한 번에 이벤트 오브젝트 64개만을 대기할 수 있어 그 이상 처리하려면 스레드 추가 생성이 필요
	* 애플리케이션이 일정 시간마다 `WSAWaitForMultipleEvents`를 걸면서 소켓 상태를 확인해야 함 -> 확인하는 횟수만큼의 연산이 필요

* Sync vs Async?
	* 소켓 정보는 비동기로 받아오지만, `WSAWaitForMultipleEvents`함수에서 지정한 대기시간만큼 함수 완료를 기다렸다가 처리하므로 결과적으로는 동기
* Blocking vs Non-Blocking?
	* 위와 같은 이유로 Blocking


**WSAAsyncSelect**

* 윈도우 메시지 형태로 네트워크 이벤트를 처리
	* 윈도우 프로시저 필요
* 동작방식
	1. `CreateWindow` : 윈도우 메시지를 사용하는 방식이므로 윈도우 객체를 생성해야 함.
		* 윈도 객체에서 메시지를 처리할 프로시저도 함께 구현 
	2. `WSAAsyncSelect` : 생성한 윈도 객체 핸들러와 처리할 소켓 이벤트를 지정한다. 
	3. 소켓에서 이벤트가 발생하면 해당 정보가 윈도 객체의 메시지 큐에 들어간다. 이를 윈도 객체가 호출한 윈도 프로시저가 처리한다.

* 장점 : 
	* 네트워크 이벤트 통지를 완전히 윈도 메시지에 맡기므로 애플리케이션이 I/O 상태를 확인할 필요가 전혀 없다
* 단점 : 
	* 이벤트 통지 이후, 윈도 프로시저가 메시지를 통해 소켓 정보를 읽어 오는 과정은 동기 처리라 결국 성능 저하되는 구간 발생
	* 윈도 객체가 필수적 

* Sync vs Async?
	* 위의 `WSAEventSelect`와 마찬가지로, 소켓 정보는 비동기로 받아오지만 윈도 프로시저가 동기 방식으로 작동
* Blocking vs Non-Blocking?
	* 


**Overlapped I/O Callback**

* 소켓은 기본적으로 Blocked / Sync 하게 만들어지는데, 윈도우의 멀티태스킹을 이용해 여러 소켓의 데이터를 동시에 다루면서 Non-Block / Async 입출력 모델을 구현함
* 윈도 커널이 여러 개의 소켓(중첩 소켓들) 데이터를 동시에 처리함
	* 데이터 처리가 끝나면 소켓에서 이벤트를 통지하고, 이벤트 객체를 이용하거나 콜백 함수를 실행해서 처리
* 윈속 확장 함수를 사용해야 중첩 소켓의 데이터 입출력 처리가 가능
* WSASocket 사용시에는 `WSA_FLAG_OVERLAPPED` 지정 필요

* 동작방식
	1. `WSARecv()` 호출. 즉시 반환됨. 
	2. 윈도 커널이 데이터 읽기 작업을 함.
	3. 데이터를 모두 전달받으면 커널이 이를 유저 모드에 통보.
		* `lpOverlapped` 구조체에 이벤트 객체 지정
	4. 유저 모드 프로그램은 콜백 함수를 실행해서 전달받은 데이터를 처리.
		* `lpCompletionRoutine`에 콜백 함수가 지정됨.
		* 지정된 콜백 함수는 APC queue에 등록되며 스레드가 alertable해지면 실행됨 
		* 이 콜백함수는 `Completion Routine`이라고 불린다
		* 만약 콜백함수가 지정되어 있지 않으면, `WSAWaitForMultipleEvents()` 함수로 이벤트 객체 정보를 가져올 수 있다.

* 장점 : 
	* 비동기 I/O 작업으로 인한 높은 효율
	* 리눅스와 달리 커널에서 사용자 버퍼로 바로 복사되므로 효율적
* 단점 : 
	* 
* Sync vs Async?
	* 멀티태스킹으로 여러 소켓에 대한 I/O 작업이 중첩 가능
		* 이미 진행중인 다른 I/O 작업이 있든말든 새 I/O 작업 개시를 요청 가능
		* == 비동기가 가능
	* 그러나 콜백을 등록하지 않으면 결국 `WSAEventSelect` 처럼 `WSAWaitForMultipleEvents()`를 사용해 동기 방식으로 처리하게 됨
* Blocking vs Non-Blocking?
	* Non-Blocking

**IOCP**

* I/O Completion Port
* 입력 처리용 스레드를 하나 두고, 입력이 완료된 시점에 스레드 풀에 미리 마련해 둔 워커 스레드들에 작업해야 할 내용과 함께 전달
	* 리눅스라면 직접 구현해야 하나 윈도에선 IOCP가 맡아서 해줌
* 입출력 완료를 작업 단위로 삼으며, 이를 위해 윈도우의 중첩 입출력 모듈 활용

* 작동 방식
	1. CP(Completion Port) 객체를 만든다
		* `createIoCompletionPort()` 
		* 특정 소켓 또는 파일의 완료 결과를 대기하는 객체
	2. CP가 처리할 소켓을 등록함
		* 이 소켓의 작업이 완료되면 CP에게 전달하게 됨
	3. 해당 소켓에 데이터 입출력이 완료되면 CP가 스레드에게 통지한 뒤 워커 스레드를 생성
	4. 소켓에 입출력 작업이 완료되면 운영체제가 워커 스레드에게 알림
	5. 지정된 워커 스레드가 데이터를 처리
	
* 장점 : 
	* 가장 효율적인 입출력 처리 방식
	* 스레드 활용도를 높이기 좋음
* 단점 :
	* 작성이 어려움
	* 윈도우 종속적

---

##코루틴(Co-routine)##

* 동시 실행 루틴
* 호출하는 쪽과 호출되는 쪽이 대등한 관계를 유지하는 처리 절차
	* 일반적으로 사용하는 함수는 어떤 지점에서 호출하면 해당 함수로 진입한 뒤 함수가 return될 때까지 모두 실행한 뒤 다시 호출 지점으로 돌아와 작업을 이어 감 (subroutine)
	* 코루틴은 부차적 프로그램의 수행이 완전히 끝나기 전에 제어가 호출 루틴으로 돌아갈 수 있고, 제어가 다시 부차적 프로그램으로 돌아가면 중단했던 부분부터 다시 진행할 수 있다.
	* 서브루틴이 호출될 때 초기화되는 것과 달리 호출 시에 이미 사용했던 관련 정보를 보존하고 있음
* 커스텀 스레드들을 만들어서 컨텍스트 스위칭하는 거라고 생각하면 비슷한 듯도 
* 재개(Resume)나 양보(Yield) 개념 사용
	* 유니티에서 `yield return` 처리해서 빠져나가는 스크립팅
* ![유니티에서 코루틴](http://www.unitystudy.net/data/cheditor4/1212/91912afe8b5e0b9df32021b5a0dbf685_2uAaBuNDqauVX9UoVyCk8N7Ri.png)
	* 일반적인 서브루틴이 `return` 명령으로 작업을 모두 종료하고 원래 호출 위치로 돌아가는 것과 달리, 코루틴에서는 `yield return`으로 현재 상태를 저장한 채 제어 위치만 되돌릴 수 있다.
	* 또는 코루틴 실행 중에 또 다른 코루틴으로 넘어갈 수도 있음
* C++에서 지원?
	* 기본 스펙에는 포함되어 있지 않음
	* [Boost.coroutine](https://github.com/boost-vault/Concurrent-Programming/blob/master/boost-coroutine-2009-12-01.tar.gz)같은 라이브러리를 사용하거나 직접 구현해야 함
* Async + Blocking 개념으로 설명
	* A코루틴에서 B코루틴으로 제어가 넘어갔다고 했을 때, A코루틴은 더이상 작업이 진행되지 않고 B코루틴만이 진행된다. 이 때, A코루틴은 실행 중에 (제어를 넘긴 것에 대한 유의미한 결과가 나올 때까지) 그대로 대기하고 있는 것으로 볼 수 있으므로 Blocking으로 설명할 수 있을 듯
	* 코루틴의 실행이 곧 코루틴 실행의 결과 도출을 이끌어 내는 것이 아니라 호출된 뒤 계속 코루틴끼리 건너뛰니 비동기라고 볼 수 있을 듯