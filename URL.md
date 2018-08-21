# URL 정보

***

## 계정 관련
1. 127.0.0.1:8000 루트\
<code>GET / </code>
* 로그인이 되어 있으면 Chat list 페이지로 이동
* 로그인이 되어있지 않으면 Login 페이지로 이동


2. 로그인 페이지\
<code>GET /login</code>


3. 회원가입 페이지
- 회원가입 페이지 조회\
<code>GET /signup</code>
- 회원가입 완료(제출)\
<code>POST /signup</code>
* 회원가입 완료시 Chat list 페이지로 이동 


4. 로그아웃\
<code>Get /logout</code>

***

## 채팅 관련
1. 채팅 목록\
<code>GET /chat</code>
* 현재 만들어져 있는 채팅방 목록을 나타냄


2. 채팅 생성\
<code>GET /chat/new</code>
* 새로 채팅방을 생성함(채팅방 이름은 랜덤)


3. 채팅 조회\
<code>GET /chat/:label</code>
* 채팅방 label로 채팅방을 조회함