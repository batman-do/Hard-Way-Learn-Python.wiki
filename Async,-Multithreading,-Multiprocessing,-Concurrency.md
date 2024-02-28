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


