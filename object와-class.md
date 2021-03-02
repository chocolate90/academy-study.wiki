### object와 class
* 자바에서 클래스는 객체를 만들기 위한 틀이다.
* 클래스의 변수는 객체의 속성이고, 메서드는 객체의 기능이다.




#### 기존에 사용하던 방법
* 다른 계산기가 필요할 때마다 새로운 메서드를 만들어서 사용해야 한다.
```

public class Objectbasic01 {

	public static void main(String[] args) {
		
		// 기존에 사용하던 방법
		
		System.out.println("1번 계산기로 계산");
		System.out.println(add(1));
		System.out.println(add(2));
		System.out.println(add(3));
		
		System.out.println("2번 계산기로 계산");
		System.out.println(add2(10));
		System.out.println(add2(20));
		System.out.println(add2(30));
	}
	
	// 1번 계산기
	static int result = 0;
	
	static int add(int a) {
		
		result += a;
		
		return result;
	}
	
	// 2번 계산기
	static int result2 = 0;
	
	static int add2(int a) {
		
		result2 += a;
		
		return result2;		
	}
	
}

```
#### 클래스를 이용하는 방법
* main이 없는 클래스(틀)를 만들어서 필요할 때마다 생산해서 사용한다.
1. 클래스(틀) 만들기
```

public class Calculator {

	int result = 0;

	int add(int a) {

		result += a;

		return result;
	}
}

```
2. 클래스 이용하기
```

public class ObjectBasic02 {

	public static void main(String[] args) {
		
		// 클래스를 이용하는 방법
		
		Calculator cal1 = new Calculator();
		
		System.out.println("1번 계산기로 계산");
		System.out.println(cal1.add(1));
		System.out.println(cal1.add(2));
		System.out.println(cal1.add(3));
		
		Calculator cal2 = new Calculator();
		
		System.out.println("2번 계산기로 계산");
		System.out.println(cal2.add(10));
		System.out.println(cal2.add(20));
		System.out.println(cal2.add(30));
		
	}
}

```
#### 멤버변수(필드)와 메서드

* 멤버변수 - 대량 생산틀의 속성을 나타낸다.
* 메서드 - 대량 생상틀의 기능을 나타낸다.

```

// 설계용 클래스(라이브러리 클래스)는 메인이 없다.
public class Pen {

	// 클래스 안에 소속될 속성을 나타내는 것을 멤버변수(필드)라고 부른다.
	
	String ink;
	int price;
	String company;
	
	// 클래스 안에 기능을 나타내는 것을 매서드로 표현한다.
	void write() {
		System.out.println(ink + "색상 글씨를 씁니다.");
	}
	
	void info() {
		System.out.println("====펜의 정보====");
		System.out.println("색상:" + ink);
		System.out.println("가걱:" + price);
		System.out.println("제조사:" + company);
	}
	
}

```
```

public class PenMain {

	public static void main(String[] args) {
		
		// Pen의 기능, 속성을 사용하려면 설계용 클래스를 생성해야 한다. 
		Pen black = new Pen();
		
		black.ink = "검정"; // . 은 참조하다의 의미
		black.price = 1000;
		black.company = "모나미";
		
		black.write();
		black.info();
		
		System.out.println();
		
		Pen red = new Pen();
		
		red.ink = "빨강";
		red.price = 2000;
		red.company = "하이테크";
		
		red.write();
		red.info();
		
		Calculator cal = new Calculator();
		
		cal.add(black.price);
		System.out.println(cal.add(red.price));
	}
}

```

#### 멤버변수와 지역변수

##### 멤버변수
* 클래스 안에서 선언 된 변수
* 객체를 생성할 때 각 데이터 타입의 기본 값으로 자동 초기화 된다.
* 기본값: 정수형 0, 실수형 0.0, 논리형 false, 객체 null
##### 지역변수
* 메서드 안에서 선언된 변수
* 사용하기 전에 반드시 초기화 해야 한다.
```

public class Variable {

	// 멤버변수: 초기화 하지 않으면 기본 값으로  자동 초기화
	int a; 
	
	void printNumber(int c) {
		int b = 1; // 지역변수로 int b; 오류 초기화 해줘야 한다.
		
		System.out.println("멤버 변수:" + a);
		System.out.println("지역 변수:" + b); // 지역 변수는 초기화 하지 않으면 사용할 수 없다.
		System.out.println("매개변수:" + c ); // 매개 변수도 지역 변수의 일종
	}
}

```

### 생성자
1. 생성자는 객체가 생설될 때 멤버변수를 초기화하는데 사용된다.
2. 객체가 생성될 때 new 키워드 다음에 오는 것을 생성자라고 한다.
3. 생성자는 메서드와 모양이 비슷하지만 반환 타입을 적지 않고 클래스 이름과 대/소문자까지 똑같이 만들어야 한다.
4. 생성자는 반드시 클래스 안에 하나 이상 선언해야 하며, 만일 생성자를 만들지 않을 경우,
JVM이 대신해서 기본 생성자를 자동으로 하나 만들어 준다.
5. 프로그래머가 생성자를 만들 경우 기본 생성자가 자동으로 만들어지지 않고 직접 만들어야 한다.

### 생성자 만드는 규칙
1. 생성자의 이름은 클래스 이름과 대/소문자까지 정확히 같아야 한다.
만약 클래스 이름과 다른 이름으로 만들면 메서드로 간주한다.
2. 생성자는 메서드와 달리 반환 유형을 적지 않는다.
3. 생성자는 다른 유형으로 여러개 생성이 가능하다.(생성자 오버로딩)

```

public class Phone {

	// 멤버 변수
	String model;
	int price;
	String color;
	
	// 생성자 : 생성자는 클래스 이름과 대/소문자까지 동일하다.
	// 반환 유형은 없다.
	
	Phone() {
		System.out.println("생성자 호출!");
		model = "큐리텔";
		price = 100000;
		color = "검정";
	}
	
	// 생성자는 여러개 선언할 수 있다.
	// 단, 매개변수의 종류, 개수가 달라야 한다.
	
	Phone(String pColor) {
		model = "애니콜";
		price = 200000;
		color = pColor;
	}
	
	Phone(int pPrice, String pColor) {
		model = "가로본능";
		price = pPrice;
		color = pColor;
	}
	
	Phone(String pModel, String pColor) {
		model = pModel;
		price = 1000000;
		color = pColor;
	}
	
	Phone(String pModel, int pPrice, String pColor) {
		model = pModel;
		price = pPrice;
		color = pColor;
	}
	
	// 메서드
	void info() {
		System.out.println("----폰의 정보----");
		System.out.println("모델:" + model);
		System.out.println("가격:" + price);
		System.out.println("색상:" + color);
		
	}
}

```
```

public class PhoneMain {

	public static void main(String[] args) {
		
		Phone basic = new Phone();
		basic.info();
		
		Phone any = new Phone("빨강");
		any.info();
		
		Phone red = new Phone(300000, "빨강");
		red.info();
		
		Phone galaxy = new Phone("갤럭스 노트 10+", "블랙");
		galaxy.info();
		
		Phone shaomi = new Phone("샤오미", 900000, "그린");
		shaomi.info();
	}
}

```
* Quiz
```
package quiz02;

public class Person {

	String name;
	int age;
	int tall;
	
	// 생성자를 프로그래머가 인위적으로 생산하면,
	// 기본생성자를 자동으로 만들지 않는다.
	Person(String pName, int pAge, int pTall) {
		name = pName;
		age = pAge;
		tall = pTall;
	}
	// 기본 생성자
	Person() {
		
	}

	void info() {
		System.out.println(name);
		System.out.println(age + "세");
		System.out.println("키:" + tall);
	}
}

```
```
package quiz02;

public class PersonMain {

	public static void main(String[] args) {
		
		Person per = new Person("홍길동", 20, 180);
		per.info();
		
		System.out.println("--------------------");
		
		Person per1 = new Person();
		
		per1.name = "김길동";
		per1.age = 40;
		per1.tall = 170;
		
		per1.info();
	}
}

```