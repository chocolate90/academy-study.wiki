### While 반복문

* 반복문은 조건식이 참일때 반복해서 실행하고 거짓이 나오면 반복문을 빠져나온다.
* While문에 들어가는 조건식도 if문과 마찬가지로 Boolean 타입으로 결과를 반환한다.
* 조건식에 true를 넣으면 무한루프가 발생하기 때문에 탈출구문을 넣어야 한다.
* int i = 0; -> while(i <= 10) {i++}

```
import java.util.Scanner;

public class WhileEx02 {

	public static void main(String[] args) {
		
		// 입력받은 값까지의 짝수의 개수
		
		Scanner scan = new Scanner(System.in);
		
		System.out.print("정수 입력>");
		int num = scan.nextInt();
		
		int count = 0; // 개수를 누적할 변수
		
		int i = 1;
		while(i <= num) {
			
			if(i % 2 == 0) {
				count++; // 짝수일 경우에 개수를 누적
			}
			i++;
		}
		
		System.out.println(num + "까지 짝수의 개수는: " + count);
	}
}

```

### do while 문

* while문과 구문이 먼저 실행되고 조건식을 검사하므로 조건식 결과와 상관없이 한번 이상 실행시킨다.

```

public class DoWhileEx {

	public static void main(String[] args) {
		
		/*
		 *  do~while문은 조건을 마지막으로 검사 하기 때문에
		 *  false여도 한번은 실행이 된다.
		 *  
		 *  그 이후 부터는 while와 동일
		 */
		
		// While - 1~10까지 합
		
		int sum = 0;
		int i = 1;

		while(i <= 10) {
			
			sum += i;
			
			i++;
		}
		
		System.out.println("1~10까지 합:" + sum);
		
		int sum2 = 0;
		int k = 1;
		do {
			
			sum2 += k;
			k++;
		} while(k <= 10);
	
		System.out.println("1~10까지 합:" + sum2);
	}
}

```
