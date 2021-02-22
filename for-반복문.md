### for 반복문

* for문은 제어 조건을 한번에 지정한다.
* 정확한 반복 횟수를 알고 있을 때는 while 문보다 유용하다.
* for(초기값; 조건식; 반복 표현식)

```

public class ForEx01 {

	public static void main(String[] args) {
		
		int sum = 0;
		for(int i = 1; i <= 10; i++) {
			// while의 3가지 필요값을  ()안에 적어놓은 형태
			sum += i;
			
		}
		System.out.println("1~10까지의 합: " + sum);
		
		// 10에서 1로 감소하는 for문
		
		for(int i = 10; i >= 1; i--) {
			
		System.out.println(i);

		}
		
	}
}

```

### 중첩 for문

```

public class MultiForEx01 {

	public static void main(String[] args) {

		for(int i = 1; i <= 9; i++ ) {

			for(int j = 1; j <= 9; j++) {
				System.out.println(i + "-" + j);
			}

		}

		System.out.println("--------------");

		// 바깥 i의 값에 따라서 안쪽 반복문의 횟수가 변화되는 형태

		for(int i = 1; i <= 9; i++) {

			for(int j = 1; j <= i; j++) {
				System.out.println( i + "-" + j);
			}
		}
	}
}

```