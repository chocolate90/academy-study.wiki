### switch문

1. 다중 분기 구조로 if문 보다 간결하게 표현할 수 있다.
2. if문과 다리 조건식이 사용되지 않고, 값을 가지는 변수 또는 표현식이 사용된다.
3. 데이터 타입은 int, String, Enum(열거형)이 사용된다.
4. case문 뒤에 사용되는 값은 반드시 상수를 사용해야 한다.
5. default는 else와 비슷한 효과를 가진다.
6. case안에 if를 사용할 수 있다.

```
import java.util.Scanner;

public class SwitchEx02 {

	public static void main(String[] args) {
		
		Scanner scan = new Scanner(System.in);
		System.out.println("점수>");
		int point = scan.nextInt();
		
		switch (point/10) {
		case 9:
			if(point >= 95) {
				System.out.println("A+학점");
			} else {
				System.out.println("A학점");
			}
			break;
		
		case 8:
			System.out.println("B학점");
			break;
		case 7:
			System.out.println("C학점");
			break;
			
		case 6:
			System.out.println("D학점");
			break;
			
		default:
			System.out.println("F학점");
			break;
		}
	}
}

```