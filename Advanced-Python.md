## **1. `is` vs `==`**
| Tính năng | `==` | `is` |
|---|---|---|
| Mục đích | So sánh giá trị | So sánh nhận dạng |
| Cách thức hoạt động | Kiểm tra giá trị bằng nhau | Kiểm tra cùng vị trí bộ nhớ |
| Khi nào sử dụng | So sánh giá trị | So sánh nhận dạng |
| Lưu ý | Sử dụng thường xuyên hơn | Sử dụng cẩn thận |

* **example**
```python
# So sánh chuỗi
s1 = "Hello"
s2 = "Hello"

print(s1 == s2)  # True 
print(s1 is s2)  # True do cùng địa chỉ

# So sánh số
n1 = 10
n2 = 10

print(n1 == n2)  # True 
print(n1 is n2)  # True do cùng địa chỉ

# So sánh danh sách
l1 = [1, 2, 3]
l2 = [1, 2, 3]

print(l1 == l2)  # True
print(l1 is l2)  # False
```
## **2. `lambda` function**
* `lambda <tham so>: <bieu thuc>`
* **Nhược điểm**:
  * Không có tên nên khó debug, theo dõi
  * Chỉ có thể chứa 1 biểu thức, ko phù hợp với hàm phức tạp
* Thường được sử dụng với `map()`, `filter()`, `reduce()`
## **3. Walrus Operator (:=)**
* Được gọi là toán tử gán biểu thức (python>=3.8)
* `biến := bieu_thuc`
* **example**
```python
def get_info(text: str) -> dict:
  return {
    'text': text,
    'letters': (length := len(text.replace(' ', ''))),
    'words': (words := text.split()),
    'total_words': (word_length := len(words)),
    'avg_per_word': round(length / word_length, 2)
  }

if __name__ == "__main__":
  for key, value in get_info('This is some text!').items():
    print(key, value, sep=": ")
  
# Output
text: This is some text!
letters: 15
words: ['This', 'is', 'some', 'text!']
total_words: 4
avg_per_word: 3.75
```
## **4. Dataclasses**
* **Dataclasses** (`from dataclasses import dataclass`) là một module tích hợp trong Python giúp bạn tạo các lớp dữ liệu đơn giản một cách dễ dàng và hiệu quả. Module này cung cấp các decorator và function để tự động thêm các phương thức đặc biệt như `__init__`, `__repr__`, `__eq__`, v.v. vào lớp của bạn.
* **Khi nào nên sử dụng dataclasses:**
  - Khi bạn cần tạo các lớp dữ liệu đơn giản chỉ chứa các thuộc tính và phương thức `getter/setter`.
  - Khi bạn muốn tiết kiệm thời gian và công sức khi viết code.
  - Khi bạn muốn code dễ đọc và dễ hiểu hơn.
  - Chỉ phù hợp cho các lớp dữ liệu đơn giản
* Các chỉ số quan trọng trong việc khởi tạo `@dataclass`

| Chỉ số       | Mặc định | Mô tả                                                                                      | Giá trị                                                                                                                          |
| ------------ | -------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| init         | `True`     | Xác định có tạo phương thức `__init__` hay không                                           | `True`: Tạo phương thức `__init__` với các tham số cho tất cả các thuộc tính. `False`: Không tạo phương thức `__init__`.             |
| repr         | `True`     | Xác định có tạo phương thức `__repr__` hay không                                           | `True`: Tạo phương thức `__repr__` trả về chuỗi đại diện cho lớp dữ liệu. `False`: Không tạo phương thức `__repr__`.                 |
| eq           | `True`     | Xác định có tạo phương thức `__eq__` hay không                                             | `True`: Tạo phương thức `__eq__` so sánh hai đối tượng dựa trên giá trị của các thuộc tính. `False`: Không tạo phương thức `__eq__`. |
| order        | `False`    | Xác định có tạo các phương thức so sánh (`__lt__`, `__le__`, `__gt__`, `__ge__`) hay không | `True`: Tạo các phương thức so sánh dựa trên giá trị của các thuộc tính. `False`: Không tạo các phương thức so sánh.                 |
| frozen       | `False`    | Xác định lớp dữ liệu có thể thay đổi hay không                                             | `True`: Lớp dữ liệu không thể thay đổi sau khi được khởi tạo. `False`: Lớp dữ liệu có thể thay đổi.                                  |
| unsafe\_hash | `False`    | Xác định có tạo phương thức `__hash__` hay không                                           | `True`: Tạo phương thức `__hash__` dựa trên giá trị của các thuộc tính. False: Không tạo phương thức `__hash__`.                   |
* **example:**
```python
from dataclasses import dataclass

@dataclass(init=False, repr=True, eq=True, order=False, frozen=True, unsafe_hash=False)
class Person:
    name: str
    age: int

person = Person("John Doe", 30)

print(person)  # Output: Person(name='John Doe', age=30)

# Lớp dữ liệu không thể thay đổi
person.name = "Jane Doe"  # TypeError: 'Person' object does not support item assignment
```
## **5. Generator**
**Generator** là một hàm đặc biệt trong Python trả về một **iterator**. Iterator là một đối tượng cho phép bạn lặp qua các phần tử của một tập dữ liệu một cách tuần tự.

**Cách thức hoạt động:**
- Generator sử dụng từ khóa `yield` để tạm dừng và tiếp tục thực thi.
- Khi gọi `generator`, nó sẽ trả về một `iterator`.
- Mỗi lần gọi `next()` trên iterator, generator sẽ thực thi cho đến khi gặp `yield`, sau đó trả về giá trị được yield.
- Sau khi generator đã yield tất cả các giá trị, nó sẽ kết thúc.

**Khi nào nên sử dụng generator:**
- **Khi bạn cần xử lý một tập dữ liệu lớn:** Generator giúp tiết kiệm bộ nhớ vì nó chỉ tạo ra một giá trị tại một thời điểm.
- **Khi bạn cần tạo một chuỗi vô hạn:** Generator có thể tạo ra các chuỗi vô hạn bằng cách sử dụng `yield` liên tục.
- **Khi bạn cần tạo một iterator một cách nhanh chóng:** Generator có thể được tạo ra một cách dễ dàng bằng cách sử dụng các biểu thức generator.

**Tại sao cần sử dụng generator:**

- **Tiết kiệm bộ nhớ:** Generator chỉ tạo ra một giá trị tại một thời điểm, do đó, nó tiết kiệm bộ nhớ so với việc tạo ra toàn bộ tập dữ liệu.
- **Hiệu quả:** Generator có thể xử lý các tập dữ liệu lớn một cách hiệu quả vì nó không cần phải lưu trữ toàn bộ tập dữ liệu trong bộ nhớ.
- **Dễ sử dụng:** Generator dễ dàng tạo ra và sử dụng bằng cách sử dụng các biểu thức generator.

**Lưu ý**

* Không nên sử dụng `generator` khi cần truy cập ngẫu nhiên các phần từ của tập dữ liệu 
* **example**
```python
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

# Lấy 10 số Fibonacci đầu tiên
fibs = fibonacci()

for i in range(10):
    print(next(fibs))

# Output:
# 0
# 1
# 1
# 2
# 3
# 5
# 8
# 13
# 21
# 34
```
## **6. assert**
* **Assert** là một câu lệnh trong Python dùng để kiểm tra điều kiện. Nếu điều kiện không đúng, assert sẽ raise một lỗi `AssertionError`.
* **Khi nào nên dùng assert:**
  - **Để kiểm tra các giả định trong code:** `assert` giúp bạn đảm bảo rằng code của bạn hoạt động như mong muốn.
  - **Để gỡ lỗi code:** `assert` giúp bạn xác định vị trí lỗi trong code.
  - **Để tạo ra các tài liệu tự động:** `assert` có thể được sử dụng để tạo ra các tài liệu tự động cho code của bạn.
```python
assert condition, message

# Ví dụ:
assert age >= 18, "Bạn phải đủ 18 tuổi để tham gia"
```
## **7. match-case (>= python=3.10)**
* Để thay thế cho các câu lệnh `if-else` dễ đọc, ngắn gọn hơn (pattern-matching)
* Có thể khó sử dụng với các kiểu dữ liệu phức tạp
* example
```python
person = {
    "name": "John Doe",
    "age": 30,
    "address": {
        "city": "Hanoi",
        "country": "Vietnam"
    }
}

match person:
    case {"name": "John Doe", "age": 30}:
        print("John Doe, 30 tuổi")
    case {"name": name, "age": age}:
        print(f"{name}, {age} tuổi")
    case _:
        print("Thông tin người không xác định")

# Output:
# John Doe, 30 tuổi
```
```python
user_input: str = input("Command: ")
p_command: list[str] = user_input.split()

match p_command:
  case ['find', *images]:
    print(f"Finding: {images})
  case ['cancel' | 'delete', *images] if len(images) > 1:
    print(f"Deleting: {images}")
  case _:
    print("Command not recognise...")
          
# Output
# Command: cancel mario.png
# -> Command not recognise...
# Command: cancel mario.png hello.py
# -> Deleting: ['mario.png', 'hello.py']
```
## **8. Decorators**
> A **`decorator`** is a design pattern in Python that allows a user to add new functionality to an existing object without modifying its structure. 
> **`Decorators`** are typically applied to functions, and they play a crucial role in enhancing or modifying the behavior of functions.

* Traditionally, `decorators` are placed before the definition of a function you want to decorate.
```python
def decorator_maker_with_arguments(decorator_arg1, decorator_arg2, decorator_arg3):
    def decorator(func):
        def wrapper(function_arg1, function_arg2, function_arg3) :
            "This is the wrapper function"
            print("The wrapper can access all the variables\n"
                  "\t- from the decorator maker: {0} {1} {2}\n"
                  "\t- from the function call: {3} {4} {5}\n"
                  "and pass them to the decorated function"
                  .format(decorator_arg1, decorator_arg2,decorator_arg3,
                          function_arg1, function_arg2,function_arg3))
            return func(function_arg1, function_arg2,function_arg3)

        return wrapper

    return decorator

pandas = "Pandas"
@decorator_maker_with_arguments(pandas, "Numpy","Scikit-learn")
def decorated_function_with_arguments(function_arg1, function_arg2,function_arg3):
    print("This is the decorated function and it only knows about its arguments: {0}"
           " {1}" " {2}".format(function_arg1, function_arg2,function_arg3))

decorated_function_with_arguments(pandas, "Science", "Tools")
```
## **9. contextmanager**
> **`Context manager`** là một công cụ trong Python giúp bạn quản lý tài nguyên một cách hiệu quả. Context manager bao gồm một **`object`** và **`hai phương thức`**: `__enter__` và `__exit__`.
* **Khi nào nên sử dụng context manager:**
  - Khi bạn cần quản lý các tài nguyên có thể đóng (closeable) như file, socket, database connection, v.v.
  - Khi bạn cần đảm bảo rằng tài nguyên được đóng đúng cách ngay cả khi xảy ra ngoại lệ.
  - Khi bạn muốn viết code ngắn gọn và dễ đọc hơn.
 
* **Sử dụng context manager như thế nào:**
  - **Sử dụng context manager với câu lệnh `with`:** Đây là cách phổ biến nhất để sử dụng context manager.
  - **Tự tạo context manager:** Bạn có thể tự tạo context manager bằng cách định nghĩa một class với hai phương thức `__enter__` và `__exit__`.
```python
class MyContextManager:
    def __enter__(self):
        print("Mở tài nguyên")
        return self

    def __exit__(self, exc_type, exc_value, exc_traceback):
        print("Đóng tài nguyên")
        if exc_type:
            print(f"Lỗi: {exc_type}")

with MyContextManager() as cm:
    # Sử dụng tài nguyên
    print("Sử dụng tài nguyên")
    
# Output
# Mở tài nguyên
# Sử dụng tài nguyên
# Đóng tài nguyên
```

