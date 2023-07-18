### 학습 내용
- HTTP Redirect Spec
  > Redirect 는 기본적으로 3xx의 Status값을 가진다. 기본 명세별로 동작 방식이 다르기에, Status별로 정확히 어떠한 동작하는지에 대한 파악이 중요하다.
  > 현재 요구사항에는 Redirect시 302 FOUND로 응답하도록 되어있다. 하지만 refresh시 멱등성이 보장되지 않는 회원가입 요청의 특성을 생각했을때, 
  > 302 FOUND 보다는 303 See Other을 사용함으로써 더 명시적으로 Redirect 시켜주는 방식을 선택했다.
  > [HTTP Redirect](https://developer.mozilla.org/ko/docs/Web/HTTP/Redirections)