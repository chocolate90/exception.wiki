### try-catch-finally 

* try 블록에는 예외 발생 가능성이 있는 코드를 작성한다.
* try 블록의 코드가 정상 실행되면 catch 블록은 실행되지 않는다.
* try 블록 내부에서 예외가 발생하면 즉시 실행을 멈추고 catch 블록으로 이동하여   
예외 처리 코드를 실행한다.
* 예외 발생 여부와 상관없이 항상 실행할 내용이 있다면 finally 블록 내부에 작성한다.
* try 블록 내부에서 다양한 종류의 예외가 발생할 수 있다.
* 이때 다중 catch 블록을 작성하여 예외들을 처리한다.
* catch 블록은 위에서부터 차례대로 검색되므로 상위 예외 클래스의 블록이 위에 있다면   
하위 예외 클래스의 블록은 실행되지 않는다.

```
예외처리 예제 try catch finally or exception.trycatch 패키지 참조
예외처리 예제 multicatch or exception.multicatch 패키지 참조
```