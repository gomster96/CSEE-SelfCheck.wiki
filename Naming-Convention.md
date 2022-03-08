```yaml
- package: 소문자
- 변수: lowerCamelCase
- 메서드: lowerCamelCase
- 클래스: UpperCamelCase
- 상수: ABC_DEF_GHI
```

```java
- 축약 x 
- 공백 두 줄 x
- end of line(클래스 마지막 줄은 공백으로 두기)
- else 예약어를 쓰지 않는다.
	힌트: if 조건절에서 값을 return하는 방식으로 구현하면 else를 사용하지 않아도 된다.
	else를 쓰지 말라고 하니 switch/case로 구현하는 경우가 있는데 switch/case도 허용하지 않는다.
- 들여쓰기 최대 1줄
- 3항 연산자 x 
- 메서드 15라인 넘지 않게 
- setter 사용하지 않기.
- 변수명에 collection x -> ex) carList
- 스페이스바랑 tab 혼합 x -> tab
```

```java
### 띄어쓰기
int[] array = new int[n];
List<Car> cars = new ArrayList<>();

for (int i = 0; i < n; i++) {
    int value = i;			
}
```

```java
### class 선언 순서
public class Car {
    상수
    클래스 변수
    인스턴스 변수
    생성자
		팩토리메서드
    메서드
		기본 메서드(equals, hashCode, toString...)
}
```