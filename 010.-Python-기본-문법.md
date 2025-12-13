## 1. 들여쓰기 (Indentation)와 블록 구조
파이썬의 가장 중요하고 독특한 문법입니다. **들여쓰기(공백 4칸 또는 탭)**를 사용하여 코드 블록을 정의하며, 다른 언어의 중괄호({}) 역할을 합니다.

```Python
# 함수 정의
def calculate_sum(a, b):
    # 4칸 들여쓰기: 함수 블록 시작
    total = a + b
    if total > 0:
        # 8칸 들여쓰기: if 조건문 블록 시작
        print("결과는 양수입니다.")
    return total
# 들여쓰기가 끝나면 블록 종료
```

## 2. 변수와 자료형 (Variables and Data Types)
파이썬은 변수 선언 시 자료형을 명시할 필요가 없습니다 (동적 타이핑).

#### A. 기본 자료형자료형

자료형 (Type) | 예시 | 설명
-- | -- | --
int | age = 30 | 정수 (Integer)
float | pi = 3.14159 | 실수 (Floating point number)
str | name = "Python" | 문자열 (String)
bool | is_active = True | 논리형 (Boolean), True 또는 False

#### B. 컬렉션 자료형 (Collection Types)

자료형 (Type) | 문법 | 수정 가능 여부 | 설명
-- | -- | -- | --
list | ['apple', 10, True] | 가능 (Mutable) | 순서 O, 중복 O
tuple | ('a', 20, False) | 불가능 (Immutable) | 순서 O, 중복 O
dict | {'key': 'value', 'age': 20} | 가능 (Mutable) | 키(Key)-값(Value) 쌍 저장
set | {'a', 'b', 'c'} | 가능 (Mutable) | 순서 X, 중복 불가능

## 3. 연산자 (Operators)

종류 | 연산자 | 설명 | 예시
-- | -- | -- | --
산술 | +, -, *, / | 더하기, 빼기, 곱하기, 나누기 | 10 * 5
  | // | 몫 (정수 나눗셈) | 10 // 3 $\rightarrow$ 3
  | ** | 거듭제곱 | 2 ** 4 $\rightarrow$ 16
비교 | ==, !=, >, < | 같다, 같지 않다, 크다, 작다 | x > 5
논리 | and, or, not | 그리고, 또는, 아니다 | A and B

## 4. 조건문 (if, elif, else)
```Python
temperature = 28

if temperature > 30:
    print("매우 더움")
elif temperature > 25:
    print("활동하기 좋음") # 28도는 여기에 해당
else:
    print("서늘함")
```

## 5. 반복문 (Loops)
#### A. for 반복문
시퀀스(리스트, 문자열 등)의 각 요소를 순회합니다.
```Python
# 리스트 순회
colors = ['red', 'green', 'blue']
for color in colors:
    print(color)

# 범위 순회
for i in range(3): # 0, 1, 2
    print(i)
```

##### B. while 반복문
조건이 참(True)인 동안 코드를 반복 실행합니다.
```Python
count = 5
while count > 0:
    print(f"카운트: {count}")
    count -= 1 # count = count - 1
```

## 6. 함수 정의 (Function Definition)
def 키워드를 사용하여 재사용 가능한 코드 블록을 만듭니다.
```Python
def multiply(a, b):
    """두 수를 곱하여 결과를 반환하는 함수"""
    result = a * b
    return result

# 함수 호출
output = multiply(7, 8)
print(f"결과는 {output}입니다.")
```


## 7. 예외 처리 (try, except)
프로그램 실행 중 오류(예외)가 발생했을 때 프로그램이 멈추지 않고 처리할 수 있도록 합니다.
```Python
try:
    data = 10 / 0 # ZeroDivisionError 발생 예상
except ZeroDivisionError:
    print("오류: 0으로 나눌 수 없습니다.")
except ValueError:
    print("오류: 값 형식이 잘못되었습니다.")
finally:
    print("예외 발생 여부와 상관없이 항상 실행됩니다.")
```






