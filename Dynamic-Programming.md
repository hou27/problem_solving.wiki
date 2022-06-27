# DP(Dynamic Programming)
DP란, 동적 계획법으로 하나의 큰 문제를 여러 개의 작은 문제로 나누어  
그 결과를 저장하여 큰 문제를 해결하는 기법으로 문제 해결 패러다임 중 하나이다.  

## DP를 사용하는 이유
일반적인 재귀 알고리즘을 사용하는 경우,  
작은 문제들이 비효율적으로 반복되어 시간 복잡도가 불필요하게 증가하게 된다.  

## DP를 사용하는 상황
## 1. DP를 사용하는 경우는 보통 반복되는 문제들이 있는 경우이다.  
해당 문제의 결과를 저장하고 재사용하여 효율적으로 문제를 해결하게 된다.  

대표적인 예로 피보나치 수열을 계산하는 경우가 있다.

https://github.com/hou27/problem_solving/blob/561296e033835fc6d9b67079f200b9e569822933/java/baekjoon/1003/Main.java
### 일반적인 피보나치 수열 계산을 통해 코드를 작성한 경우
```java
// 시간 초과 에러 발생
public class Main {
  private static int zeroCnt = 0;
  private static int oneCnt = 0;
  public void fibonacci(int n) {
    if (n == 0) {
      zeroCnt++;
    } else if (n == 1) {
      oneCnt++;
    } else {
      fibonacci(n - 1);
      fibonacci(n - 2);
    }
  }

  public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    int N = sc.nextInt();
    Main main = new Main();
    for (int i = 0; i < N; i++) {      
      int n = sc.nextInt();
      main.fibonacci(n);
      System.out.println(zeroCnt + " " + oneCnt);
      zeroCnt = 0;
      oneCnt = 0;
    }
    sc.close();
  }
}
```

### Dynamic Programming을 통해 코드를 작성한 경우
```java
public class Main {
  public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    int fibonacciArr[][] = new int[41][2];

    int N = sc.nextInt();
    
    fibonacciArr[0][0] = 1;
    fibonacciArr[0][1] = 0;
    fibonacciArr[1][0] = 0;
    fibonacciArr[1][1] = 1;

    for (int i = 2; i < 41; i++) {
      fibonacciArr[i][0] = fibonacciArr[i - 1][0] + fibonacciArr[i - 2][0];
      fibonacciArr[i][1] = fibonacciArr[i - 1][1] + fibonacciArr[i - 2][1];
    }

    for (int i = 0; i < N; i++) {      
      int n = sc.nextInt();
      System.out.println(fibonacciArr[n][0] + " " + fibonacciArr[n][1]);
    }
    sc.close();
  }
}
```


위의 두 가지 경우의 프로그램을 실행해보면, 상당한 시간의 차이가 발생하는 것을 알 수 있다.  

## 2. 