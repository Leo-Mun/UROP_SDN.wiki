### IP spoofing
쉽게 패킷의 출발 IP 주소를 변경할 수 있다.
C를 사용한 원시의 소켓프로그래밍을 사용하면 쉽게 변경 할 수 있다. ( ex. int fd = socket (PF_INET, SOCK_RAW, IPPROTO_TCP);
누구든 쉽게 패킷의 소스(송신자) IP주소를 변환 할 수 있다.
* 공격법
   1. DoS(Denial of Service)
      * SYN flooding
   2. DDoS(Distributed Denial of Service)
      * Smurf(already covered)
      * 만약 트래픽이 많은 소스 IP를 차단한다면, 우린 정상 사용자의 접근을 막아야 한다.
   3. 공격자 은신
      * 만약 소스 IP주소가 가짜라면, 실제 소스를 어떻게 추적해야 하는가?
   4. 특히 공격하기 쉬운 서비스들
      1. RPC (원격 프로시저 호출 서비스)
      2. R서비스 묶음(rlogin, rsh, etc)
      3. IP주소 인증을 사용하는 모든 서비스
* 대응책
   1. 출입구 필터링
      * 패킷 필터링에 기반을 두고있다.
      * 입구 필터링 : 소스 주소가 내부 네트워크인데 외부 네트워크에서 오는 패킷을 막는다.
      * 출구 필터링 : 내부 네트워크에 존재하지 않는 소스 주소를 갖는 내부 네트워크 패킷을 막는다.
      * RFC 2827
### Session hijacking
   
### Injecting false routing information

### Port scan