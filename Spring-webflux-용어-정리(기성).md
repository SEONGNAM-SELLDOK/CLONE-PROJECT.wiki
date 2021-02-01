### 동기
- 함수를 호출한 곳에서 응답을 받는것, 동시에 일어나는 것

### 비동기
- 함수를 호출했을 때 바로 반환받아 결과를 처리하는 것이 아닌 추후에 처리가 완료 되어 불특정 시점에 전달 받는 것을 의미한다.

### Blocking
- 함수를 호출 할때 응답을 받기 위해 멈춰있는 상태이다.
- Spring MVC 방식의 Application들은 Blocking 방식임에도 불구하고 마치 Block이 안된듯 동작하는 것처럼 보인다. Single Thread 기반이 아닌 Multi Thread를 기반으로 동작하기 때문이다. Block이 되는 순간 다른 Thread를 동작함으로써 Block문제를 해소한다. 그러나 Thread간 비용이 존재하므로 여러개를 사용하는 것은 비효율적으로 보인다.


### Non-blocking
- 함수를 호출 할때 Blocking과 다르게 함수에 결과가 오기전에 다음줄을 실행하는 상태
- 호출된 함수가 호출한 함수에게 제어권을 바로 건네주어 호출한 함수가 다른 업무를 볼 수 있음
![](https://musma.github.io/assets/song/2019-04-17/figure3.gif)

## 참고
https://musma.github.io/2019/04/17/blocking-and-synchronous.html
https://victorydntmd.tistory.com/8