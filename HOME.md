### 초기 동작 원리
> 서버 실행시 소켓이 생성되고, 해당 소켓은 8080 포트로 들어오는 요청을 listening 한다.
> 
> 요청이 들어오면 복제 소켓이 생성되고, 새로운 스레드에 해당 소켓을 넘겨주며 스레드를 시작시킨다.
> 
> 소켓의 InputStream 으로 요청이 들어오면 미리 만들어둔 템플릿대로 HTTP 성공 응답을 생성하고, 
> OutputStream 으로 해당 응답을 보낸다.


***
## [웹 서버 1단계 ‐ index.html 응답](https://github.com/jjddhh/be-was/wiki/%EC%9B%B9-%EC%84%9C%EB%B2%84-1%EB%8B%A8%EA%B3%84-%E2%80%90-index.html-%EC%9D%91%EB%8B%B5)

## [웹 서버 2단계 - GET으로 회원가입](https://github.com/jjddhh/be-was/wiki/%EC%9B%B9-%EC%84%9C%EB%B2%84-2%EB%8B%A8%EA%B3%84-%E2%80%90-GET%EC%9C%BC%EB%A1%9C-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)

## [웹 서버 3단계 - 다양한 컨텐츠 타입 지원](https://github.com/jjddhh/be-was/wiki/%EC%9B%B9-%EC%84%9C%EB%B2%84-3%EB%8B%A8%EA%B3%84-%E2%80%90-%EB%8B%A4%EC%96%91%ED%95%9C-%EC%BB%A8%ED%85%90%EC%B8%A0-%ED%83%80%EC%9E%85-%EC%A7%80%EC%9B%90)

## [웹 서버 4단계 - POST로 회원 가입](https://github.com/jjddhh/be-was/wiki/%EC%9B%B9-%EC%84%9C%EB%B2%84-4%EB%8B%A8%EA%B3%84-%E2%80%90-POST%EB%A1%9C-%ED%9A%8C%EC%9B%90-%EA%B0%80%EC%9E%85)

## [웹 서버 5단계 - 쿠키를 이용한 로그인](https://github.com/jjddhh/be-was/wiki/%EC%9B%B9-%EC%84%9C%EB%B2%84-5%EB%8B%A8%EA%B3%84-%E2%80%90-%EC%BF%A0%ED%82%A4%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8)

## [웹 서버 6단계 - 동적인 HTML](https://github.com/jjddhh/be-was/wiki/%EC%9B%B9-%EC%84%9C%EB%B2%84-6%EB%8B%A8%EA%B3%84-%E2%80%90-%EB%8F%99%EC%A0%81%EC%9D%B8-HTML)

## [웹 서버 7단계 - 게시판 기능 완성](https://github.com/jjddhh/be-was/wiki/%EC%9B%B9-%EC%84%9C%EB%B2%84-7%EB%8B%A8%EA%B3%84-%E2%80%90-%EA%B2%8C%EC%8B%9C%ED%8C%90-%EA%B8%B0%EB%8A%A5-%EC%99%84%EC%84%B1)