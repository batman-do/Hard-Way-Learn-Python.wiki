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
* **Một ví dụ điển hình của** `async`
  * `Asyncio` trong Python là một thư viện dùng để viết chương trình sử dụng đồng thời (`concurrency`) thông qua sự đan xen các `coroutine`, thay vì thực hiện tuần tự từng `task` một một cách chặt chẽ. Khi bạn có 2 `task` như bạn mô tả:
    - `Task 1`: Gọi vào database và lấy kết quả.
    - `Task 2`: Làm một công việc riêng biệt.
  - Trong `asyncio`, khi `Task 1` đang chờ kết quả từ `database` (đợi `I/O`), `event loop` sẽ không đứng yên chờ đợi mà sẽ chuyển sang thực hiện task khác, đó là `Task 2`. Nếu `Task 2` cũng bắt đầu thực hiện nhưng chưa hoàn thành, và trong khoảng thời gian `Task 2` đang thực hiện, `Task 1` nhận được kết quả từ database, thì `Task 1` sẽ không ngay lập tức chạy tiếp.mà phải đợi `Task 2` hoàn thành 1 `I/O`
   - `Event loop` sẽ quản lý việc này bằng cách xem xét các `task` có thể chạy (`ready`) và chưa sẵn sàng (`not ready`). `Task` nào "sẵn sàng" sẽ được thực hiện tiếp, trong khi task "chưa sẵn sàng" sẽ chờ. Khi `Task 1` có kết quả và sẵn sàng chạy tiếp, nếu `Task 2` vẫn chưa xong và đang chạy, `event loop` sẽ chờ `Task 2` hoàn thành hoặc đến một điểm nào đó trong `Task 2` nó phải chờ (ví dụ: chờ `I/O`), `event loop` sẽ chuyển sang thực hiện `Task 1`.
   - Điều này giúp cho việc xử lý nhiều công việc cùng một lúc mà không cần phải đợi từng task hoàn thành trước khi chuyển sang task khác, tận dụng tối đa thời gian `CPU` và giảm thời gian chờ đợi, từ đó cải thiện hiệu suất chương trình.
 
> Một điều chú ý rằng `event loop` sẽ chỉ check xem là `task` nào đang `ready` thì sẽ chuyển sang `task` đó thực hiện chứ không dựa theo thứ tự các `task`
* **Note:**
  * Khi bạn add một `callback` vào trong `Task 1`, `callback` này sẽ được lên lịch để thực hiện khi `Task 1` hoàn thành. Tuy nhiên, việc thực hiện `callback` không phải là ngay lập tức mà phụ thuộc vào trạng thái của `event loop` và các `task` khác. Nếu `Task 2` vẫn còn đang thực hiện và không ở trạng thái chờ `I/O` hoặc một hoạt động nào đó mà cho phép `event loop` tạm dừng nó để chạy `Task` khác, thì `event loop` sẽ tiếp tục chờ `Task 2` hoàn thành trước khi chuyển sang chạy `callback` của `Task 1`.
  * `Event loop` luôn cố gắng thực hiện các `task` và `callback` theo cách tối ưu nhất, điều này có nghĩa là nó sẽ không ngắt quãng một `task` đang thực hiện để chạy một `task` khác nếu không cần thiết. Điều này đảm bảo rằng mọi `task` đều có cơ hội được thực hiện một cách công bằng và hiệu quả.
  * Một số các câu lệnh dùng trong `async`
    * `async for`: lặp qua các phần tử trong 1 iterable bất đồng bộ
    * `asyncio.gather()`: giúp bạn chờ đợi nhiều tác vụ bất động bộ hoàn thành cùng lúc
    * `asyncio.Semaphore()`: giúp giới hạn số lượng tác vụ được thực thi đồng thời
    * `asyncio.Queue()`: giúp lưu trữ và truy xuất dữ liệu 1 cách an toàn trong môi trường bất đồng bộ
* **Async IO Design Patterns**
  * **Chaining Coroutines**
    * Tính chất của các `coroutine` là chúng có thể thành chuỗi với nhau (vì 1 `coroutine` object là `awaitable` nên các `coroutine` khác có thể đợi nó) và kết quả của `coroutine` này có thể được sử dụng là đầu vào cho `coroutine` tiếp theo nên cho phép chúng ta có chia nhỏ chương trình thành các `coroutine` nhỏ hơn dễ quản lý và tái sử dụng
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
    * Hai `coroutine` `part1` và `part2` được sử dụng để tạo ra 1 chuỗi xử lý, `part1` thực hiện 1 phần công việc và trả kết quả, sau đó `part2` nhận kết quả từ `part1` và tiếp tục thực hiện công việc tiếp theo và cuối cùng là 1 `coroutine` `chain` sẽ chờ đợi cả `part1` và `part2` hoàn thành trước khi báo kết quả cuối cùng với thời gian thực hiện
  * **Using a Queue**
    * Trong lập trình bất đồng bộ `async`, `queue` đước ử dụng như 1 cách để điều phối các công việc giữa `producer` và `consumer` mà không yêu cầu chúng biết lẫn nhau hoặc có mỗi quan hệ trực tiếp.
    * Các `producer` sẽ tạo ra các `item` và đặt chúng vào `queue`. Họ có thể làm việc này một cách không đồng bộ, tức là các `item` được thêm vào `queue` tại các thời điểm ngẫu nhiên không theo một trật tự cố định nào. Điều này tạo điều kiện cho việc sản xuất có thể diễn ra một cách linh hoạt và không bị chặn đứng bởi các tác vụ khác.
    * Các `consumer` sẽ lấy các `item` từ `queue` khi chúng xuất hiện và xử lý chúng. Việc lấy `item` ra khỏi `queue` và xử lý cũng diễn ra một cách không đồng bộ, nghĩa là `consumer` không cần chờ đợi một tín hiệu cụ thể nào khác để bắt đầu xử lý.
    * `queue` trong trường hợp này đóng vai trò như một kênh truyền thông, làm nhiệm vụ chuyển đổi dữ liệu từ các `producer` tới các `consumer`. Điều này giúp cải thiện hiệu suất xử lý bởi vì các `item` có thể được xử lý ngay lập tức khi chúng sẵn có trong hàng đợi, thay vì phải chờ đợi tất cả các item được sản xuất xong.
    ```python
    #!/usr/bin/env python3
    # asyncq.py

    import asyncio
    import itertools as it
    import os
    import random
    import time

    async def makeitem(size: int = 5) -> str:
        return os.urandom(size).hex()

    async def randsleep(caller=None) -> None:
        i = random.randint(0, 10)
        if caller:
            print(f"{caller} sleeping for {i} seconds.")
        await asyncio.sleep(i)

    async def produce(name: int, q: asyncio.Queue) -> None:
        n = random.randint(0, 10)
        for _ in it.repeat(None, n):  # Synchronous loop for each single producer
            await randsleep(caller=f"Producer {name}")
            i = await makeitem()
            t = time.perf_counter()
            await q.put((i, t))
            print(f"Producer {name} added <{i}> to queue.")

    async def consume(name: int, q: asyncio.Queue) -> None:
        while True:
            await randsleep(caller=f"Consumer {name}")
            i, t = await q.get()
            now = time.perf_counter()
            print(f"Consumer {name} got element <{i}>"
                  f" in {now-t:0.5f} seconds.")
            q.task_done()

    async def main(nprod: int, ncon: int):
        q = asyncio.Queue()
        producers = [asyncio.create_task(produce(n, q)) for n in range(nprod)]
        consumers = [asyncio.create_task(consume(n, q)) for n in range(ncon)]
        await asyncio.gather(*producers)
        await q.join()  # Implicitly awaits consumers, too
        for c in consumers:
            c.cancel()

    if __name__ == "__main__":
        import argparse
        random.seed(444)
        parser = argparse.ArgumentParser()
        parser.add_argument("-p", "--nprod", type=int, default=5)
        parser.add_argument("-c", "--ncon", type=int, default=10)
        ns = parser.parse_args()
        start = time.perf_counter()
        asyncio.run(main(**ns.__dict__))
        elapsed = time.perf_counter() - start
        print(f"Program completed in {elapsed:0.5f} seconds.")
    ```
    ```bash
    $ python3 asyncq.py -p 2 -c 5
    Producer 0 sleeping for 3 seconds.
    Producer 1 sleeping for 3 seconds.
    Consumer 0 sleeping for 4 seconds.
    Consumer 1 sleeping for 3 seconds.
    Consumer 2 sleeping for 3 seconds.
    Consumer 3 sleeping for 5 seconds.
    Consumer 4 sleeping for 4 seconds.
    Producer 0 added <377b1e8f82> to queue.
    Producer 0 sleeping for 5 seconds.
    Producer 1 added <413b8802f8> to queue.
    Consumer 1 got element <377b1e8f82> in 0.00013 seconds.
    Consumer 1 sleeping for 3 seconds.
    Consumer 2 got element <413b8802f8> in 0.00009 seconds.
    Consumer 2 sleeping for 4 seconds.
    Producer 0 added <06c055b3ab> to queue.
    Producer 0 sleeping for 1 seconds.
    Consumer 0 got element <06c055b3ab> in 0.00021 seconds.
    Consumer 0 sleeping for 4 seconds.
    Producer 0 added <17a8613276> to queue.
    Consumer 4 got element <17a8613276> in 0.00022 seconds.
    Consumer 4 sleeping for 5 seconds.
    Program completed in 9.00954 seconds.
    ```
    * các hàm `makeitem` và `randomsleep` được tạo ra để mô phỏng việc sản xuất các `item` ngẫu nhiên và việc nghỉ ngơi ngẫu nhiên của `producer` và `consumer`. Mỗi `producer` có thể thêm từ 1 đến 5 `item` là một tuple gồm 1 string ngẫu nhiên và timestamp
    * điểm khó khăn trong thiết kế này là càn có 1 cơ chế để thông báo cho các `consumer` rằng quá trình sản xuất đã kết thúc, nếu không chúng sẽ chờ đợi 1 cách vô tận với `await q.get()`. Để giải quyết vấn đề này `q.join()` được sử dụng để đợi cho đến khi tất cả các `item` trong `queue` đã được xử lý xong, sau đó hủy bỏ các tác vụ `consumer` để chúng không tiếp tục chờ đợi thêm `item` nào nữa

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
    * Vì `async IO` chạy trên 1 thread 1 process nên trong 1 thời điểm chỉ có 1 task được thực hiện -> Như kết quả ở trên ta có thể thấy khi gọi hàm `count()` lần 1 sẽ in là `One` khi gặp `async.sleep(1)` hàm `count()` lần 1 sẽ nghỉ (nếu không gặp thì nó sẽ phải thực hiện hết hàm đó rồi mới đến lượt hàm `count()` lần 2 được gọi vì nó vào trước) và hàm `count()` lần 2 đc gọi và lại in ra `One` cứ tiếp tục như vậy.

**b.**


## **2. Multithreading**
* Vì `GIL` nên multithreading không thực sự tăng hiệu suất tính toán cho các tác vụ tính toán nặng vì `GIL` ngăn chặn việc thực hiện đồng thời thực sự của các `threads` trên nhiều lõi `CPU`
* `multithreading` khác biệt so với `async` ở việc các tác vụ được chạy độc lập trên mỗi `thread` nên bất kỳ tác vụ nào cũng có thể được chạy tại 1 thời điểm.
* Một số lưu ý:
  1. Sử dụng cho các tác vụ `I/O-bound`: `Multithreading` phù hợp với các chương trình `I/O-bound` mà trong đó thời gian chủ yếu được dành cho việc chờ đợi `I/O`. Ví dụ nhập/xuất file, gửi/nhận dữ liệu qua mạng.
  2. Tránh sử dụng cho các tác vụ `CPU-bound`: Vì `GIL` ngăn chặn việc thực hiện đồng thời các `threads` trên nhiều lõi `CPU`, `multithreading` không hiệu quả cho các công việc tính toán nặng.
  3. Sử dụng `Locks`, `Semaphores`, `Conditions` để quản lý trạng thái chia sẻ và tránh race condition: Để đảm bảo dữ liệu chia sẻ giữa các `threads` được quản lý một cách an toàn, hãy sử dụng các cơ chế đồng bộ hóa.
  4. Cân nhắc việc sử dụng `Queue` để quản lý các công việc: Để quản lý các nhiệm vụ cho các `threads` trong một ứng dụng `multithreaded`, bạn có thể sử dụng mô-đun `queue` để tạo hàng đợi nhiệm vụ và giúp quản lý công việc một cách hiệu quả.
  5. Tận dụng `ThreadPoolExecuto`r để quản lý `pool` của `threads`: Đây là cách tiện ích để tạo và quản lý một `pool threads`, giúp bạn không phải tạo và quản lý số lượng lớn `threads` một cách thủ công.

> **`Race condition`** *xảy ra trong một hệ thống đa luồng hoặc đa tiến trình, khi hai hay nhiều luồng/tiến trình truy cập và thay đổi dữ liệu chung một cách song song mà không có đủ cơ chế đồng bộ hóa. Nếu thứ tự thực hiện của các luồng/tiến trình không được kiểm soát một cách chặt chẽ, kết quả cuối cùng có thể không đoán trước được và phụ thuộc vào thời gian chính xác mà các luồng truy cập tài nguyên chung.*
> 
> *Ví dụ, hãy tưởng tượng một biến đếm chung được sử dụng bởi hai luồng. Nếu mỗi luồng tăng biến đếm lên một, bạn mong đợi rằng sau hai lần tăng, giá trị của biến sẽ tăng lên hai. Tuy nhiên, nếu cả hai luồng cùng đọc giá trị hiện tại của biến đếm, cùng tăng nó lên một và sau đó cùng ghi giá trị mới trở lại, giá trị của biến đếm chỉ tăng lên một thay vì hai. Điều này xảy ra bởi vì mỗi luồng không biết rằng luồng kia cũng đang thay đổi biến đếm cùng một lúc.*
> 
> *Để giải quyết race condition, các cơ chế đồng bộ hóa như `locks (khóa)`, `semaphores (semaphore)`, hoặc `transactional memory` có thể được sử dụng để đảm bảo rằng chỉ một luồng/tiến trình tại một thời điểm có thể truy cập biến chung. Mục đích là để đồng bộ hóa quá trình truy cập tài nguyên chung để đảm bảo kết quả chính xác và toàn vẹn của dữ liệu.*

* Dưới đây là một ví dụ thực tế sử dụng `multithreading` trong `Python` với việc kết hợp sử dụng `semaphore`, `locks` và `queue` để quản lý việc tải xuống hình ảnh từ nhiều URL và lưu trữ chúng vào một thư mục:

```python
import threading
import urllib.request
from queue import Queue
import os

# Khởi tạo Lock để đảm bảo việc ghi file không bị race condition
write_lock = threading.Lock()

# Semaphore giới hạn số thread có thể tải xuống cùng một lúc
max_concurrent_downloads = 5
download_semaphore = threading.Semaphore(max_concurrent_downloads)

# Queue để quản lý danh sách các URL cần tải xuống
download_queue = Queue()

def download_image(url):
    # Khối này sẽ đợi cho tới khi semaphore cho phép tiếp tục
    with download_semaphore:
        print(f"Bắt đầu tải xuống {url}")
        # Giả sử bạn cần thực hiện một số xử lý để tìm ra tên file từ URL
        file_name = url.split("/")[-1]
        data = urllib.request.urlopen(url).read()
        
        # Đảm bảo chỉ có một thread có thể ghi file tại một thời điểm
        with write_lock:
            with open(os.path.join("downloaded_images", file_name), 'wb') as file:
                file.write(data)
                print(f"Đã lưu {file_name}")

def downloader_thread():
    while True:
        # Lấy URL từ queue
        url = download_queue.get()
        try:
            download_image(url)
        finally:
            # Thông báo task này đã hoàn thành
            download_queue.task_done()

# Khởi tạo và bắt đầu threads
for i in range(max_concurrent_downloads):
    t = threading.Thread(target=downloader_thread)
    # Đánh dấu là daemon thread để chương trình có thể thoát khi chỉ còn daemon threads
    t.daemon = True
    t.start()

# Đưa các URL vào queue
url_list = ["http://example.com/image1.jpg", "http://example.com/image2.jpg", "..."]
for url in url_list:
    download_queue.put(url)

# Đợi cho tới khi tất cả các tasks trong queue hoàn thành
download_queue.join()
print("Tất cả các hình ảnh đã được tải xuống và lưu.")
```
Trong ví dụ trên:
- `Semaphore` được sử dụng để hạn chế số lượng các `thread` tải xuống cùng một lúc, nhằm tránh quá tải server hoặc hạn chế băng thông.
- `Lock` được sử dụng để đảm bảo rằng các `thread` sẽ không ghi đè lên nhau khi lưu hình ảnh vào ổ cứng.
- `Queue` được sử dụng để giữ các URL cần tải xuống và để đồng bộ hóa việc phân phối các URL tới các `thread` downloader một cách có trật tự.

## **3. Multiprocessing**
