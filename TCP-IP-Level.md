### IP spoofing
쉽게 패킷의 출발 IP 주소를 변경할 수 있다.
C를 사용한 원시의 소켓프로그래밍을 사용하면 쉽게 변경 할 수 있다. ( ex. int fd = socket (PF_INET, SOCK_RAW, IPPROTO_TCP);
누구든 쉽게 패킷의 소스(송신자) IP주소를 변환 할 수 있다.
* 문제점
   1. DoS(Denial of Service)
      * SYN flooding
   2. DDoS(Distributed Denial of Service)
      * Smurf(already covered)
### Session hijacking
   
### Injecting false routing information

### Port scan