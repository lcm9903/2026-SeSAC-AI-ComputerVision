# Python 기초

## Day 07. 객체지향 프로그래밍 I

### 오늘 배운 내용

- 객체는 데이터와 그 데이터를 다루는 기능을 함께 가진다. 예를 들어 리스트는 여러 값을 저장하고 `append()`로 새 값을 추가할 수 있다.
- 동물병원에서 여러 동물의 이름과 나이를 관리하는 예제로 클래스를 배웠다. `Animal`에 공통 구조와 동작을 정의하면 동물마다 별도의 객체를 만들어 관리할 수 있다.
- 이름과 나이는 동물마다 따로 저장하고, 병원명이나 누적 등록 수는 클래스에서 관리한다. 메서드도 어떤 데이터가 필요한지에 따라 구분한다.

### 핵심 개념

- **클래스와 인스턴스** — `class Animal:`로 객체의 구조와 동작을 정의한다. `dog1 = Animal("초코", 3)`에서 생성된 객체는 `Animal`의 인스턴스다.
- **초기화 메서드** — `__init__`은 인스턴스가 만들어질 때 자동으로 호출된다. 전달받은 값을 `self.name = name`처럼 저장해 초기 상태를 설정한다.
- **속성과 메서드** — `dog1.name`은 객체에 저장된 값을 읽는다. `dog1.human_age()`는 괄호를 붙여 메서드를 실행한다.
- **클래스 속성과 인스턴스 속성** — 클래스 본문에 정의한 `clinic`은 여러 객체가 함께 참조한다. `self.name`처럼 각 객체에 직접 저장한 값은 독립적으로 관리된다.

| 메서드 종류 | 자동으로 전달되는 값 | 강의 예시 | 적합한 작업 |
| --- | --- | --- | --- |
| 인스턴스 메서드 | 호출한 객체 `self` | `dog1.human_age()` | 해당 동물의 나이로 계산 |
| 클래스 메서드 `@classmethod` | 클래스 `cls` | `Animal.total_count()` | 누적 등록 수 조회 |
| 정적 메서드 `@staticmethod` | 없음 | `Animal.is_valid_age(3)` | 입력값만으로 형식과 범위 검사 |

### 실습 내용

아래 세 코드 블록은 순서대로 실행한다. 나이에 7을 곱하는 식과 0~30의 입력 범위는 메서드 동작을 살펴보기 위한 강의 예시다.

1. **동물 등록 클래스 정의하기** — 객체를 초기화할 때마다 클래스의 누적 등록 수를 1씩 늘린다.

   ```python
   class Animal:
       clinic = "새싹 동물병원"
       count = 0

       def __init__(self, name, age):
           self.name = name
           self.age = age
           Animal.count += 1

       def human_age(self):
           return self.age * 7

       @classmethod
       def total_count(cls):
           return cls.count

       @staticmethod
       def is_valid_age(age):
           return isinstance(age, int) and 0 <= age <= 30
   ```

2. **두 인스턴스 생성하기** — 이름과 나이는 각각 다르지만, 등록 수는 같은 클래스에서 집계한다.

   ```python
   dog1 = Animal("초코", 3)
   cat1 = Animal("나비", 5)

   print(dog1.name, dog1.human_age())  # 초코 21
   print(cat1.name, cat1.age)           # 나비 5
   print(Animal.total_count())          # 2
   print(Animal.is_valid_age(50))       # False
   ```

3. **병원명을 바꾸며 속성의 차이 확인하기** — 먼저 공통 병원명을 바꾼 뒤 초코에게만 별도의 병원명을 지정한다.

   ```python
   Animal.clinic = "새싹 24시 동물병원"
   print(dog1.clinic)  # 새싹 24시 동물병원

   dog1.clinic = "행복 동물병원"
   print(dog1.clinic)    # 행복 동물병원
   print(cat1.clinic)    # 새싹 24시 동물병원
   print(Animal.clinic)  # 새싹 24시 동물병원
   ```

### 새롭게 알게 된 점

- `dog1.human_age()`를 실행하면 Python이 `dog1`을 첫 번째 인수로 전달한다. 이 예제에서는 `Animal.human_age(dog1)`과 같은 결과를 얻는다.
- `dog1.clinic`에 직접 값을 대입하면 같은 이름의 인스턴스 속성이 생긴다. 이후 `dog1`은 자신의 값을 먼저 읽고, 별도 값이 없는 `cat1`은 클래스의 병원명을 읽는다.

### 어려웠던 점

- `self.name = name`에서 양쪽의 역할이 헷갈렸다. 오른쪽 `name`은 호출할 때 전달받은 지역 변수이고, 왼쪽 `self.name`은 초기화가 끝난 뒤에도 객체에 남는 속성이다.
- 나이 검사 메서드를 정의해도 객체를 만들 때 자동으로 검사되지는 않는다. 현재 예제에서 검사를 적용하려면 객체를 생성하기 전이나 `__init__` 안에서 직접 호출해야 한다.

### 추가로 공부할 내용

- `is_valid_age()`에 `-1`, `0`, `30`, `31`, `"3"`을 넣어 경계값과 자료형에 따른 결과를 비교해 보기.
- `__init__`에서 나이를 먼저 검사하고 유효한 경우에만 등록 수가 늘어나도록 수정해 보기.
