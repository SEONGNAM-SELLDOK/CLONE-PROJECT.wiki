# 부하 테스트 툴 선정 기준

1. 쉬운 설정
1. 가벼운 실행환경
1. 확장성, 다양한 플러그인

# Taurus 의 특징

1. python3 기반
1. 쉬운 설정(Jmeter에 비해서, 내부적으로는 Jmeter를 사용)
1. 터미널에서 실행
1. 온라인 기반 테스팅 플랫폼 BlazeMeter에서 공개한 오픈소스 프로젝트. 그래서 BlazeMeter와 통합이 잘 되어 있다
(샘플 : https://a.blazemeter.com/app/?public-token=17gkEYzfIlsUWc2VS3tBMCqG0sQpHQV0vAP8tIedYzSVLFzlY2#/accounts/-1/workspaces/-1/projects/-1/sessions/r-ext-5ff8755e4aa89/summary/summary)

# Taurus 의 사용

제일 간편한 방법은 Docker를 이용하는 방법입니다(Docker image : https://hub.docker.com/r/blazemeter/taurus)

## 구동 환경

1. python3(그리고 pip)
2. Java8 이상

윈도우 환경에서는 WSL(Windows Subsystem for Linux)로 Ubuntu를 설치하여 사용하는 것으로 가정하겠습니다.
(윈도우에서는 'Microsoft Visual C++'이 필요한데 설치에 2GB정도 공간이 필요합니다. 그래서 WSL + Ubuntu로 사용하시는 것을 추천드니다)

## 설치

	sudo apt-get update
	sudo apt-get install python3 default-jre-headless python3-tk python3-pip python3-dev \
	  libxml2-dev libxslt-dev zlib1g-dev net-tools
	sudo python3 -m pip install bzt

## 설치 확인

아래 명령을 실행하면 blazedemo.com 에 대해서 기본 설정으로 부하테스트를 진행합니다. 진행 상황은 터미널 혹은 자동으로 뜨는 브라우저에서 확인 가능합니다.

	bzt http://blazedemo.com/ -report

(blazedemo.com 에 대한 부하는 걱정하시지 마세요. 이 사이트는 부하테스트용으로 blazemeter에서 만든 가짜 사이트입니다)

## CLONE-PROJECT 에서 사용

### 설정 파일 샘플

아리 설정파일을 복사하여 test.yml 이라는 이름으로 저장합니다.
(설정 파일은 JSON 포맷도 지원합니다)

	---
	execution:
	- concurrency: 200
	  #ramp-up: 1m
	  ramp-up: 10s
	  #hold-for: 1m30s
	  hold-for: 10s
	  scenario: POST_employees
	  
	scenarios:
	  view:
		think-time: 0.75
		default-address: http://localhost:9090
		requests:
		- '/'
		- '/employees/view/1'
	  POST_employees:
		timeout: 5s
		retrieve-resources: false
		store-cache: true
		store-cookie: false
		default-address: http://localhost:9090
		headers:
		  User-Agent: 'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36'
		  Accept-Language: 'ru-RU,ru;q=0.8,en-US;q=0.6,en;q=0.4'
		  Accept-Encoding: 'gzip, deflate, sdch'
		requests:
		  - url: '/'
		  - url: '/newHire'
		  - url: '/employees'
			method: POST
			headers:
			  Content-Type: application/json        
			body:
			  name: 'userName'
			  email: '1@2.com'
			  phoneNumber: '010-1234-5678'

설정 내용은 다음과 같습니다.

1. 동시 사용자(execution.concurrency) : 200
1. ramp-up ... 작성 중

터미널에서 다음 명령을 실행합니다.

	bzt test.yml -report

자동으로 보고서 웹화면이 뜨고 동일한 내용을 터미널에서도 볼 수 있습니다.
