### 파악한 문제점
- Redirect를 위한 응답값 분리
  > 기존에는 Status 200 성공에 해당하는 Response만 반환해주면 되었다. 하지만 Redirect를 추가함으로써 어떠한 Response를 반환할지에 대한 분기 처리를 해줘야 됐다.
  > 이 요구사항에 대해 고려를 하지 못했던 설계여서 기존 코드를 상당히 고쳐야하는 상황이 발생했고, 수정 과정에서 많은 시간과 노력이 들었다.
  > 앞으로 이와 같은 요구사항이 더 추가될 여지가 있는지를 잘 판단해서 단순 클래스 추가만으로 대응할 수 있는 구조로의 변경을 고려해봐야겠다.

### 학습 내용
- HTTP Redirect Spec
  > Redirect 는 기본적으로 3xx의 Status값을 가진다. Status별로 의미하는 동작 방식이 다르기에 정확히 어떠한 동작하는지에 대한 파악이 중요하다.
  > 현재 요구사항에는 Redirect시 302 FOUND로 응답하도록 되어있다. 하지만 refresh시 멱등성이 보장되지 않는 회원가입 요청의 특성을 생각했을때, 
  > 302 FOUND 보다는 303 See Other을 사용함으로써 더 명시적으로 Redirect 시켜주는 방식을 선택했다.
  > [HTTP Redirect](https://developer.mozilla.org/ko/docs/Web/HTTP/Redirections)