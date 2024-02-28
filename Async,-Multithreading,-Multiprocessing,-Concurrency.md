![clipboard.png](https://github.com/batman-do/Hard-Way-Learn-Python/assets/77484083/bf562877-5483-4c9c-8395-13db58e8f93f)
## **Các thuật ngữ quan trọng**
> **Parallelism** consists of performing multiple operations at the same time. 

> **Multiprocessing** is a means to effect parallelism, and it entails spreading tasks over a computer’s central processing units (CPUs, or cores). Multiprocessing is well-suited for CPU-bound tasks: tightly bound [`for` loops](https://realpython.com/python-for-loop/) and mathematical computations usually fall into this category.

> **Concurrency** is a slightly broader (mở rộng) term than parallelism. It suggests that multiple tasks have the ability to run in an overlapping manner. (There’s a saying that concurrency does not imply parallelism.)

> **Threading** is a concurrent execution model whereby multiple [threads](https://en.wikipedia.org/wiki/Thread_\(computing\)) take turns executing tasks. One process can contain multiple threads. Python has a complicated relationship with threading thanks to its [GIL](https://realpython.com/python-gil/), but that’s beyond the scope of this article.


## **1. Asynchronous Programing**
> **`coroutines`** : *A piece of code that performs a task, and that can be passed new input and return output more than once.*
* **Lập trình không đồng bộ** (`Asynchronous Programming`) là một kỹ thuật lập trình cho phép các tác vụ được thực hiện đồng thời mà không cần chờ đợi nhau hoàn thành (a style of concurrency programing) but not paralllelism.
* `Async IO` không phải là `multithreading` cũng không phải `multiprocessing`
  * `Async IO` thiết kế using a `single-threaded` in a `single-process`. Nó sử dụng đa nhiệm vụ hợp tác (`cooperative multitasking`)
  * `Coroutines` là trung tâm của `async IO` có thể lập lịch đồng thời (scheduled concurrently) nhưng thực sự chúng ko xảy ra đồng thời (concurrent)
* **Có 2 tính chất**
  * Các quy trình không đồng bộ có thể "tạm dừng" trong khi chờ kết quả cuối cùng và để các quy trình khác chạy trong thời gian chờ đợi.
  * [Asynchronous code](https://realpython.com/python-async-features/), thông qua cơ chế trên, tạo điều kiện thực thi đồng thời. Nói cách khác, mã không đồng bộ mang lại giao diện của concurrency (A property of systems where several processes execute at the same time).
* `coroutines` có thể là dạng `generator-based` (`async yied`) (outdate) hoặc là 1 `native coroutine` (`async await`) 
```python
import asyncio

@asyncio.coroutine
def py34_coro():
    """Generator-based coroutine, older syntax"""
    yield from stuff()

async def py35_coro():
    """Native coroutine, modern syntax"""
    await stuff()
```
* **Async IO Design Patterns**
  * **Chaining Coroutines**
    * Tính chất của các `coroutine` là chúng có thể thành chuỗi với nhau (vì 1 `coroutine` object là `awaitable` nên các `coroutine` khác có thể đợi nó) nên cho phép chúng ta có chia nhỏ chương trình thành các `coroutine` nhỏ hơn dễ quản lý và tái sử dụng
    ```python
    #!/usr/bin/env python3
    # chained.py

    import asyncio
    import random
    import time

    async def part1(n: int) -> str:
        i = random.randint(0, 10)
        print(f"part1({n}) sleeping for {i} seconds.")
        await asyncio.sleep(i)
        result = f"result{n}-1"
        print(f"Returning part1({n}) == {result}.")
        return result

    async def part2(n: int, arg: str) -> str:
        i = random.randint(0, 10)
        print(f"part2{n, arg} sleeping for {i} seconds.")
        await asyncio.sleep(i)
        result = f"result{n}-2 derived from {arg}"
        print(f"Returning part2{n, arg} == {result}.")
        return result

    async def chain(n: int) -> None:
        start = time.perf_counter()
        p1 = await part1(n)
        p2 = await part2(n, p1)
        end = time.perf_counter() - start
        print(f"-->Chained result{n} => {p2} (took {end:0.2f} seconds).")

    async def main(*args):
        await asyncio.gather(*(chain(n) for n in args))

    if __name__ == "__main__":
        import sys
        random.seed(444)
        args = [1, 2, 3] if len(sys.argv) == 1 else map(int, sys.argv[1:])
        start = time.perf_counter()
        asyncio.run(main(*args))
        end = time.perf_counter() - start
        print(f"Program finished in {end:0.2f} seconds.")
    ```
    ```bash
    $ python3 chained.py 9 6 3
    part1(9) sleeping for 4 seconds.
    part1(6) sleeping for 4 seconds.
    part1(3) sleeping for 0 seconds.
    Returning part1(3) == result3-1.
    part2(3, 'result3-1') sleeping for 4 seconds.
    Returning part1(9) == result9-1.
    part2(9, 'result9-1') sleeping for 7 seconds.
    Returning part1(6) == result6-1.
    part2(6, 'result6-1') sleeping for 4 seconds.
    Returning part2(3, 'result3-1') == result3-2 derived from result3-1.
    -->Chained result3 => result3-2 derived from result3-1 (took 4.00 seconds).
    Returning part2(6, 'result6-1') == result6-2 derived from result6-1.
    -->Chained result6 => result6-2 derived from result6-1 (took 8.01 seconds).
    Returning part2(9, 'result9-1') == result9-2 derived from result9-1.
    -->Chained result9 => result9-2 derived from result9-1 (took 11.01 seconds).
    Program finished in 11.01 seconds.
    ```
  * **Using a Queue**
    * Phía trên trong file `chain.py` thì mỗi task (future) bao gồm tập hợp các `coroutine` chờ đợi lẫn nhau một cách rõ ràng và chuyển qua một đầu vào duy nhất trên mỗi chuỗi
    * 

**EXAMPLE**

**a. code base**
```python
#!/usr/bin/env python3
# countasync.py

import asyncio

async def count():
    print("One")
    await asyncio.sleep(1)
    print("Two")

async def main():
    await asyncio.gather(count(), count(), count())

if __name__ == "__main__":
    import time
    s = time.perf_counter()
    asyncio.run(main())
    elapsed = time.perf_counter() - s
    print(f"{__file__} executed in {elapsed:0.2f} seconds.")
    
# Output
# $ python3 countasync.py
# One
# One
# One
# Two
# Two
# Two
# countasync.py executed in 1.01 seconds.
```
  * **explain**:
    * The order of this output is the heart of async IO. Talking to each of the calls to `count()` is a single event loop, or coordinator. When each task reaches `await asyncio.sleep(1)`, the function yells up to the event loop and gives control back to it, saying, “I’m going to be sleeping for 1 second. Go ahead and let something else meaningful be done in the meantime.”
    * Như kết quả ở trên ta có thể thấy khi gọi hàm `count()` lần 1 sẽ in là `One` rồi hàm `count()` lần 1 sẽ nghỉ và hàm `count()` lần 2 đc gọi và lại in ra One lúc này thì chưa nghỉ xong 1s nên hàm `count()` lần 3 đc gọi và tiếp tục in ra `One` cho đến khi hết 1s chờ hoặc hết hàm gọi thì `count()` lần 1 tiếp tục thực thi và gọi ra Two , cứ tiếp tục như vậy

**b.**

