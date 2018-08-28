# How to run Application

## 개발 환경
* python 3.6
* Django 1.11
* redis
* sqlite3
* django-channels 0.17.3

## 세팅 방법
1. venv 내에서 requiremenst 설치\
<code>pip install -r requirements.txt</code>
2. ateam-chat 폴더 하위의 manage.py migrate 실행\
<code>python manage.py migrate</code>\
또는\
<code>manage.py@ateam-chat > migrate</code>
3. redis 설치 및 서버 실행
> https://redis.io/topics/quickstart
4. Run Server\
<code>python manage.py runserver</code>\
또는\
<code>manage.py@ateam-chat > runserver</code>

## 실행(테스트) 방법
1. 브라우져에서 서버 접속
> 127.0.0.1:8000 
2. 회원가입 or 로그인
3. 생성되어 있는 Chat 또는 `Create new chat room` 을 눌러 대화방을 open
4. 다른 브라우져에서 다른 계정으로 로그인하여 채팅 실행
