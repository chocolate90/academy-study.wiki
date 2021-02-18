### if 조건문

1. if문은 프로그램의 흐름을 바꾸는데 사용되는 조건 선택 분기문이다.
2. if문의 조건식 결과는 Boolean형이고 참이면 if문이 거짓이면 else문이 실행된다.
3. else문장은 if없이 사용할 수 없고 생략 가능하다.
4. else if는 여러 조건들을 설정할 때 사용한다.
5. else if는 반복 사용이 가능하다.
6. 다중택일로 1개만 실행한다.

```
import java.util.Scanner;

public class IfEx02 {

	public static void main(String[] args) {
		
		// 입력 받은 점수를 A, B, C, D, F 등급으로 분리
		Scanner scan = new Scanner(System.in);
		
		System.out.print("점수: ");
		int point = scan.nextInt();
		
		if(point >= 90) {
			
			System.out.println("축하합니다~");
			
			if(point > 100) {
				System.out.println("잘못 된 점수입니다.");
			} else if(point >= 95) {
				System.out.println("A+ 학점입니다.");
			} else { // 90 <= x < 95
				System.out.println("A 학점입니다.");
			}
			
		} else if(point >= 80) {
			System.out.println("B 학점입니다.");
		} else if(point >= 70) { // 70 <= p < 80
			System.out.println("C 학점입니다.");
		} else if(point >= 60) {
			System.out.println("D 학점입니다.");
		} else {
			System.out.println("F 학점입니다.");
		}
		
		scan.close();
	}
}

```