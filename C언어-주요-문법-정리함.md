C언어는 매우 강력하고 널리 사용되는 프로그래밍 언어로, 시스템 프로그래밍과 임베디드 시스템 개발에 자주 사용됩니다. C언어의 주요 문법을 아래에 정리했습니다.

### 1. **주석 (Comments)**
C언어에서 주석은 프로그램에 설명을 추가할 때 사용됩니다. 주석은 컴파일러가 무시합니다.
- **한 줄 주석**: `//` 뒤에 주석 작성
- **여러 줄 주석**: `/*`로 시작하고 `*/`로 끝냄

```c
// 이것은 한 줄 주석입니다.
/*
   이것은 여러 줄 주석입니다.
*/
```

### 2. **변수 선언 (Variable Declaration)**
변수는 데이터를 저장하는 공간으로, 변수 선언 시 데이터 타입을 지정해야 합니다.
- `int`: 정수형
- `float`: 실수형
- `char`: 문자형
- `double`: 더블형 실수형

```c
int x;       // 정수형 변수 x 선언
float y;     // 실수형 변수 y 선언
char ch;     // 문자형 변수 ch 선언
```

### 3. **데이터 타입 (Data Types)**
C언어에서 자주 사용되는 기본 데이터 타입은 다음과 같습니다:
- `int`: 정수형
- `float`: 부동소수점형 (소수점이 있는 숫자)
- `char`: 문자형 (1바이트 크기)
- `double`: 더 정밀한 부동소수점형

```c
int a = 10;    // 정수형
float b = 3.14; // 실수형
char c = 'A';   // 문자형
double d = 3.14159; // 더블형
```

### 4. **입력과 출력 (Input/Output)**
- `printf`: 콘솔에 출력
- `scanf`: 사용자로부터 입력 받기

```c
#include <stdio.h>

int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num); // 사용자로부터 정수 입력 받기
    printf("You entered: %d\n", num); // 입력된 값 출력
    return 0;
}
```

### 5. **연산자 (Operators)**
C언어에는 다양한 연산자가 있습니다:
- **산술 연산자**: `+`, `-`, `*`, `/`, `%`
- **비교 연산자**: `==`, `!=`, `<`, `>`, `<=`, `>=`
- **논리 연산자**: `&&`, `||`, `!`
- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`
- **증감 연산자**: `++`, `--`

```c
int a = 5, b = 3;
int sum = a + b; // 덧셈
int diff = a - b; // 뺄셈
int mul = a * b; // 곱셈
int div = a / b; // 나눗셈
int mod = a % b; // 나머지
```

### 6. **조건문 (Conditionals)**
조건에 따라 프로그램 흐름을 제어합니다.
- `if`, `else if`, `else` 
- `switch`, `case`

```c
int x = 10;

if (x > 5) {
    printf("x는 5보다 큽니다.\n");
} else {
    printf("x는 5보다 작거나 같습니다.\n");
}
```

```c
switch (x) {
    case 1:
        printf("x는 1입니다.\n");
        break;
    case 10:
        printf("x는 10입니다.\n");
        break;
    default:
        printf("x는 1이나 10이 아닙니다.\n");
        break;
}
```

### 7. **반복문 (Loops)**
- `for`문: 반복 횟수가 정해져 있을 때
- `while`문: 조건에 따라 반복
- `do-while`문: 최소한 한 번은 실행되는 반복문

```c
// for 문
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}

// while 문
int j = 0;
while (j < 5) {
    printf("%d\n", j);
    j++;
}

// do-while 문
int k = 0;
do {
    printf("%d\n", k);
    k++;
} while (k < 5);
```

### 8. **함수 (Functions)**
C언어에서 함수는 특정 작업을 수행하는 코드 블록입니다.
- 함수 선언
- 함수 정의
- 함수 호출

```c
#include <stdio.h>

// 함수 선언
int add(int a, int b);

int main() {
    int result = add(3, 5);  // 함수 호출
    printf("Result: %d\n", result);
    return 0;
}

// 함수 정의
int add(int a, int b) {
    return a + b;
}
```

### 9. **배열 (Arrays)**
배열은 같은 타입의 데이터를 순차적으로 저장할 수 있는 자료구조입니다.

```c
int arr[5] = {1, 2, 3, 4, 5}; // 크기가 5인 정수형 배열
printf("%d\n", arr[0]); // 첫 번째 요소 출력
```

### 10. **포인터 (Pointers)**
포인터는 변수의 메모리 주소를 저장하는 변수입니다. 포인터는 메모리 주소를 참조하여 값에 접근합니다.

```c
int a = 10;
int *ptr = &a;  // a의 주소를 ptr에 저장
printf("%d\n", *ptr);  // ptr이 가리키는 값 출력
```

### 11. **구조체 (Structures)**
구조체는 여러 개의 다른 타입의 데이터를 하나로 묶는 방법입니다.

```c
struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person p1 = {"John", 25};
    printf("Name: %s, Age: %d\n", p1.name, p1.age);
    return 0;
}
```

### 12. **파일 입출력 (File I/O)**
파일을 읽고 쓰는 기능을 제공합니다.

```c
#include <stdio.h>

int main() {
    FILE *file = fopen("example.txt", "w"); // 파일 열기 (쓰기 모드)
    if (file == NULL) {
        printf("파일을 열 수 없습니다.\n");
        return 1;
    }
    fprintf(file, "Hello, World!\n"); // 파일에 쓰기
    fclose(file); // 파일 닫기
    return 0;
}
```

이것은 C언어의 기본적인 문법 요소들입니다. C언어를 배우면서 점차적으로 더 복잡한 문법과 기법들을 익힐 수 있습니다.