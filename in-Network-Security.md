이 문서는 네트워크 보안과 관련된 용어들을 정리한 문서입니다.

### MAC address (Media Access Control address)
- MAC 주소는 네트워크 세그먼트의 데이터 링크 계층에서 통신을 위한 네트워크 인터페이스에 할당된 고유 식별자다.
- MAC 주소는 이더넷과 와이파이를 포함한 대부분의 IEEE 802 네트워크 기술에 네트워크 주소로 사용된다.
- MAC 주소는 매체 접근 제어 프로토콜이라는 OSI 모델의 하위 계층에서 사용된다.
- MAC 주소는 NIC(Network Interface Controller)제조업체가 할당, 하드웨어에 저장, 이후 식별자코드로 인코딩되고 인코딩 것을 BIA(burned-in address)라 부른다.
- 이더넷 하드웨어 주소, 하드웨어 주소, 물리 주소 라 불리기도 한다.

### SSL Protocol (Secure Socket Layer)
-  Certificate Authority(CA)라 불리는 서드 파티로부터 서버와 클라이언트의 인증을 하는데 사용.
### 순서
1. [웹브라우저] SSL로 암호화된 페이지를 요청하게 된다. (일반적으로 https://가 사용된다)

2. [웹서버] Public Key를 인증서와 함께 전송한다.

3. [웹브라우저] 인증서가 자신이 신용있다고 판단한 CA(일반적으로 trusted root CA라고 불림)로부터 서명된 것인지 확인한다. (웹브라우저에는 이미 Verisign, Thawte와 같은 널리 알려진 root CA의 인증서가 설치되어 있다) 또한 날짜가 유효한지, 그리고 인증서가 접속하려는 사이트와 관련되어 있는지 확인한다.

4. [웹브라우저] Public Key를 사용해서 랜덤 대칭 암호화키(Random symmetric encryption key)를 비릇한 URL, http 데이터들을 암호화해서 전송한다.

5. [웹서버] Private Key를 이용해서 랜덤 대칭 암호화키와 URL, http 데이터를 복호화한다.

6. [웹서버] 요청받은 URL에 대한 응답을 웹브라우저로부터 받은 랜덤 대칭 암호화키를 이용하여 암호화해서 브라우저로 전송한다.

7. [웹브라우저] 대칭 키를 이용해서 http 데이터와 html문서를 복호화하고, 화면에 정보를 뿌려준다.

### Public Key Cryptography(공개 키 암호화 방식)
- 암호 방식의 한 종류로 사전에 비밀 키를 나눠가지지 않은 사용자들이 안전하게 통신할 수 있도록 한다.
- Private Key는 사용자만 알아야 하는 키, Public Key는 외부에 알려진 키 로써 다른 사용자들은 Public 키를 통해서 암호화된 데이터를 전송, 사용자는 Private 키로 복호화 함으로써 안전한 통신을 제공하는 암호기법.