### 파악한 문제점 및 해결법
- 요청 들어올때마다 Thread 생성 -> 매우 비효율적
  > Thread 생성/종료 비용은 싸지 않다. <br/>
  > 요청이 들어올때마다 생성하고 종료하는 과정을 없애 성능 개선을 가져가기 위해
  > Concurrent package에서 제공하는 스레드 풀을 사용했다.

- 입력을 출력하기 위해서 전체 content를 입력받아야 하는데, Socket이 계속 연결된 상태여서 입력이 끝나지 않음
  > Http Header와 Body 사이에 공백이 존재한다. <br/>
  > 현재 요구사항은 Body가 존재하지 않는 요청에 대한 고려만 되어 있기 때문에, 
  > 받아온 String이 공백이면 입력을 종료시키고 있다. <br/>
  > 하지만 해당 방식은 추후 Body까지 고려할 때는 불가능한 방식이므로, 
  > 이후 Content-length로 Body 식별할 예정이다.

- 스레드 풀과 소켓의 종료 시점 조정 필요
  > 만약 작업 서버 종료전, 소켓보다 스레드 풀의 스레드들을 먼저 종료시키면,
  > 소켓을 통해 처리중이던 요청들이 비정상적 종료된다. <br/>
  > 이러한 일들을 방지하기 위해 서버 종료전 소켓을 먼저 정리하고, 그 후 스레드들을 종료시킨다.

- 요청마다 tcp handshake 가 발생한다.

- API 요청 툴(postman) 로 요청시 의미없는 요청이 추가적으로 들어옴

### 학습 내용
- 자바의 입출력 스트림 클래스들
  - [Java에서 스트림을 사용한 입출력 (InputStream, OuputStream)](https://hudi.blog/java-inputstream-outputstream/)
  - [Java 문자 변환 및 성능 향상 필터 스트림](https://hudi.blog/java-filter-stream/)

- HTTP Message 파싱을 위한 Message Format 구조 파악
  - [HTTP Message Format](https://developer.mozilla.org/ko/docs/Web/HTTP/Messages)

- Concurrent package의 executor
  - [제공하는 스레드 풀들의 종류와 특성](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=2feelus&logNo=220728222140)

- 브라우져로 요청시에 발생하는 /favicon.ico 요청
  > /favicon.ico는 웹 브라우저의 주소 표시줄, 북마크 바, 새 탭 페이지 등에 표시되는 웹사이트의 아이콘,
  > 즉 파비콘(favicon)을 가리키는 URL 이다