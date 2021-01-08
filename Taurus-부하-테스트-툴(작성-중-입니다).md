# 부하 테스트 툴 선정 기준

1. 쉬운 설정
1. 가벼운 실행환경
1. 확장성, 다양한 플러그인

# Taurus 의 특징

1. python3 기반
1. 쉬운 설정(Jmeter에 대비해서. 내부적으로는 Jmeter를 사용)
1. 터미널에서 실행
1. 온라인 기반 테스팅 플랫폼 BlazeMeter에서 공개한 오픈소스 프로젝트. 그래서 BlazeMeter와 통합이 잘 되어 있다

# Taurus 의 사용

제일 간편한 방법은 Docker를 이용하는 방법입니다(Docker image : https://hub.docker.com/r/blazemeter/taurus)

## 구동 환경

1. python3(pip)
2. Java8 이상

윈도우 환경에서는 WSL(Windows Subsystem for Linux)로 Ubuntu를 설치하여 사용하는 것으로 가정하겠습니다.
(윈도우에서는 'Microsoft Visual C++'이 필요한데 설치에 2GB정도 필요합니다. 그래서 WSL + Ubuntu로 사용하시는게 훨씬 낫습니다)

## 설치

	sudo apt-get update
	sudo apt-get install python3 default-jre-headless python3-tk python3-pip python3-dev \
	  libxml2-dev libxslt-dev zlib1g-dev net-tools
	sudo python3 -m pip install bzt

## 설치 확인

아래 명령을 실행하면 blazedemo.com 에 대해서 기본 설정으로 부하테스트를 진행합니다. 진행 상황은 터미널 혹은 자동으로 뜨는 브라우저에서 확인 가능합니다.

	bzt http://blazedemo.com/ -report

blazedemo.com 에 대한 부하는 걱정하시지 마세요. blazedemo.com 는 부하테스트용으로 blazemeter에서 만든 가짜 사이트입니다.