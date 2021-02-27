### method
1. method는 반복되는 코드 블록에 이름을 붙여 놓은 것이다.
2. method는 반복되는 코드를 줄여주고, 좀 더 구조화시켜 우리가 코드를 알아보기 쉽게 한다.
3. 객체지향프로그래밍에서 method는 객체가 가져야할 기능을 구현하기 위해 만든다라고도 한다.
4. method의 이름 뒤에는 반드시 소괄호()가 붙는다.

#### method의 선언 방법
* <반환 유형> <method 식별자 이름>(매개 변수) { 기능 상세; }

#### method의 구분
* 매개 변수가 있고 반환 값도 있는 경우 : int(반환 유형) name(int a(매개 변수))
* 매개 변수가 있고 반환 값이 없는 경우 : void name(int a)
* 매개 변수가 없고 반환 값이 있는 경우 : int name()
* 매개 변수가 없고 반환 값도 없는 경우 : void name()

#### 매개 변수(parameter)
1. 매개 변수는 method가 실행될 때 필요한 데이터를 외부로부터 받기 위해 사용한다.
2. 매개 변수도 일종의 변수이기 때문에 method의 소괄호()에 데이터 타입과 함께 선언한다.
3. 매개 변수를 여러개 선언할 수 있으며 선언 하지 않을 수도 있다.(외부로부터 받을 데이터x)

#### 반환 유형(return type)
1. 반환 유형은 method 실행 후 method를 호출한 곳에 반환하는 값의 데이터 타입을 말한다.
2. method는 반환값이 없을 경우 반환 유형에 void를 적어준다.
3. 반환값이 있는 method를 호출할 때는 해당 반환 유형에 맞는 변수에 반환값을 저장한다.
4. method가 실행의 결과값을 반환할 때는 return 키워드를 사용한다.

#### return
1. return문에는 값의 변환과 method의 종료라는 두가지 기능이 담겨있다.
2. void형 method에서 사용되는 return은 종료를 의미한다.
3. 반환 유형이 있는 method에서는 단순 return을 사용할 수 없다. 

```
package basic;

import java.util.Scanner;

public class MethodQuiz02 {

	public static void main(String[] args) {
		
		/*
		//print()
		System.out.println("정수 두개를 입력하세요.");
		
		//input() 2번 호출
		Scanner scan = new Scanner(System.in);
		System.out.print("정수>");
		int i = scan.nextInt();
		System.out.print("정수>");
		int j = scan.nextInt();
		
		//add() 결과를 반환
		int result = i + j;
		
		//result() 결과 값을 출력
		System.out.println(result);
		*/
		
		print();
		int a = input();
		int b = input();
		
		int result = add(a,b);
		result(result);
	}
	
	static void print() { // 매개변수, 반환유형이 없는 경우
		System.out.println("정수 두개를 입력하세요");
	}
	
	static int input() { // 반환유형이 있고 매개변수가 없는 경우
		Scanner scan = new Scanner(System.in);
		System.out.print("정수>");
		int a = scan.nextInt();
		
		return a;
	}
	
	static int add(int a, int b) { // 반환유형이 있고 매개변수도 있는경우
		
		int result = a + b;
		return result;
	}
	
	static void result(int a) { // 반환유형이 없고 매개변수가 있는경우
		System.out.println("두수의 합: " + a);
	}
}

```