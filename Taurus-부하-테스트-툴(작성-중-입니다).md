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

## 설치 환경

1. python3(pip)
2. Java8 이상

윈도우 환경에서는 WSL(Windows Subsystem for Linux)로 Ubuntu를 설치하여 사용하는 것으로 가정하겠습니다.
(윈도우에서는 'Microsoft Visual C++'이 필요한데 설치에 2GB정도 필요합니다. WSL + Ubuntu로 사용하시는게 훨씬 낫습니다)

## 설치

	sudo apt-get update
	sudo apt-get install python3 default-jre-headless python3-tk python3-pip python3-dev \
	  libxml2-dev libxslt-dev zlib1g-dev net-tools
	sudo python3 -m pip install bzt

