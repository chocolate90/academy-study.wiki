### break문

1. break는 반복문 내의 어느 곳에서든 위치할 수 있고, 처리도중에 break를 만나면 반복문을 빠져나온다.
2. 중첩 반복문의 경우 내부 반목문에서 break가 사용되었을 경우 그 break문이 속한 내부 반복문만 빠져나온다.
3. 중첩 반복문에서 완전히 반복문을 종료시키려면 바깥 반복문에 이름(label)을 붙이고 break 이름;을 사용

```

public class BreakEx03 {

	public static void main(String[] args) {
		
		// 중첩 반복문의 탈출
		
//		boolean flag = false; // 탈출을 위한 변수
//		
//		for(char u = 'A'; u <= 'Z'; u++) {
//			
//			for(char l = 'a'; l <= 'z'; l++) {
//				System.out.println(u + " - " + l);
//				
//				if(l == 'c') {
//					flag = true;
//					break;
//				}
//			} // inner for
//			
//			if(flag) break;
//		} // outer for
		
		
		// 탈출할 반복문에 라벨을 붙이고 break 뒤에 라벨을 붙여 탈출
		es:for(char u = 'A'; u <= 'Z'; u++) {
			
			for(char l = 'a'; l <= 'z'; l++) {
				
				System.out.println(u + " - " + l);
				if(l == 'c') break es;
			}
		}
	}
}

```
