![](https://musma.github.io/assets/song/2019-04-17/figure1.gif)

### 동기
- 함수를 호출한 곳에서 응답을 받는것, 동시에 일어나는 것
- 동기 방식은 서버에서 요청을 보냈을 때 응답이 돌아와야 다음 동작을 수행할 수 있다. 즉 A작업이 모두 진행 될때까지 B작업은 대기해야한다.

### 비동기
- 함수를 호출했을 때 바로 반환받아 결과를 처리하는 것이 아닌 추후에 처리가 완료 되어 불특정 시점에 전달 받는 것을 의미한다.
- 비동기 방식은 반대로 요청을 보냈을 때 응답 상태와 상관없이 다음 동작을 수행 할 수 있다. 즉 A작업이 시작하면 동시에 B 작업이 실행된다. A 작업은 결과값이 나오는대로 출력된다.

### Blocking
- 함수를 호출 할때 응답을 받기 위해 멈춰있는 상태이다.
- Spring MVC 방식의 Application들은 Blocking 방식임에도 불구하고 마치 Block이 안된듯 동작하는 것처럼 보인다. Single Thread 기반이 아닌 Multi Thread를 기반으로 동작하기 때문이다. Block이 되는 순간 다른 Thread를 동작함으로써 Block문제를 해소한다. 그러나 Thread간 비용이 존재하므로 여러개를 사용하는 것은 비효율적으로 보인다.
- Blocking은 직접 제어할 수 없는 대상의 작업이 끝날 때까지 제어권을 넘겨주지 않는 것이다. 예를 들어 호출하는 함수가 IO를 요철했을 때 IO처리가 완료 될때까지 아무 일도 하지 못한 채 기다리는 것을 말한다.

### Non-blocking
- 함수를 호출 할때 Blocking과 다르게 함수에 결과가 오기전에 다음줄을 실행하는 상태
- 호출된 함수가 호출한 함수에게 제어권을 바로 건네주어 호출한 함수가 다른 업무를 볼 수 있음
- Non-Blocking은 Blocking과 반대되는 개념이다. 직접 제어할 수 없는 대상의 작업 처리 여부와 상관이 없다. 예를 들어 호출하는 함수가 IO를 요청한 후 IO처리 완료 여부와 상관없이 바로 자신의 작업을 할 수 있다.
![](https://musma.github.io/assets/song/2019-04-17/figure3.gif)

### ## AIO(Asynchronous IO)

## 참고
https://musma.github.io/2019/04/17/blocking-and-synchronous.html

https://victorydntmd.tistory.com/8