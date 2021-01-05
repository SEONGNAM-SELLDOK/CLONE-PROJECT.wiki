# 소개

Karate는 API 자동화 테스트, Mock Servlet, 부하 테스트, UI 테스트를 지원하는 통합 테스트 프레임워크입니다. 

Cucumber의 BDD(Behaviour-Driven Development)문법을 이용해서 시나리오를 작성할 수 있어 비개발자도 쉽게 이용할 수 있습니다(라고 하지만 비개발자가 사용하기에 쉽지는 않습니다 -.-).

assertion을 작성할 때 JSON 혹은 XML을 그대로 사용할 수 있으며 속도를 향상 시키기 위해 병렬 실행도 가능합니다.

* 홈페이지 : https://intuit.github.io/karate/

# 구동

1. Junit test suite : Maven, Gradle 을 이용하여 의존성을 추가한 후 junit 테스트를 작성하여 task형태로 실행 혹은 Eclipse, IntelliJ 같은 IDE에서 실행
1. stand-alone : jar 다운로드 후 스크립트를 만들어서 실행. 이 방식을 이용해서 설명을 진행하겠습니다.

# 설치

1. 현재 최신버전 https://dl.bintray.com/ptrthomas/karate/karate-0.9.6.zip 을 다운로드 받습니다(최신 버전을 확인하시려면 https://dl.bintray.com/ptrthomas/karate/ 여기를 방문해주셔요)
1. 압축을 해제합니다.

# 샘플