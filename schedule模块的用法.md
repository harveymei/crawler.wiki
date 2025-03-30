`schedule` 模块是一个 Python 库，用于在指定时间间隔内运行任务。它提供了一个简单的 API，用于设置定时任务，适合用于处理周期性任务，例如定时运行脚本或处理周期性任务。

### 安装

如果还没有安装 `schedule` 模块，可以通过以下命令安装：

```bash
pip install schedule
```

### 基本用法

`Schedule` 模块主要有两个核心功能：
1. **定义任务**：通过 `schedule.every()` 来定义任务的间隔时间。
2. **运行任务**：使用 `schedule.run_pending()` 来检查并运行已经安排的任务。

### 常见功能：

#### 1. **每隔一定时间执行任务**
```python
import schedule
import time

def job():
    print("任务正在运行...")

# 每隔1秒执行一次job函数
schedule.every(1).seconds.do(job)

while True:
    schedule.run_pending()  # 执行所有待运行的任务
    time.sleep(1)  # 每1秒钟检查一次
```

#### 2. **每隔指定时间执行任务**
- 可以使用 `seconds`、`minutes`、`hours` 等来指定任务的时间间隔。
```python
# 每隔10分钟执行一次
schedule.every(10).minutes.do(job)

# 每小时执行一次
schedule.every().hour.do(job)

# 每天的特定时间执行
schedule.every().day.at("10:30").do(job)  # 每天10:30执行
```

#### 3. **指定工作日执行任务**
```python
# 每周一、三、五执行任务
schedule.every().monday.do(job)
schedule.every().wednesday.do(job)
schedule.every().friday.do(job)
```

#### 4. **取消任务**
你可以通过返回的任务对象来取消已经安排的任务：
```python
# 定义一个任务
job1 = schedule.every(1).seconds.do(job)

# 取消该任务
schedule.cancel_job(job1)
```

#### 5. **定时任务执行一次**
可以通过 `once()` 来创建只执行一次的任务：
```python
schedule.every(5).seconds.do(job).once()
```

### 示例：定时发送天气信息

假设我们希望每小时获取天气信息并发送到企业微信，可以像这样使用 `schedule` 模块：

```python
import schedule
import time
import requests

def fetch_weather():
    response = requests.get("https://weather.example.com")
    print("天气信息：", response.json())

# 每小时执行一次获取天气的任务
schedule.every(1).hour.do(fetch_weather)

while True:
    schedule.run_pending()  # 执行所有待运行的任务
    time.sleep(1)  # 每1秒钟检查一次
```

### 总结
- `schedule` 模块是非常简单且易用的定时任务调度工具，适合用来安排定时任务。
- 常见的用法包括：按小时、分钟、天、周等时间间隔执行任务，以及按特定的时间点执行任务。
- `schedule` 通过轮询 `schedule.run_pending()` 来检查是否有任务到达执行时间，因此你需要在一个循环中调用它。

`Schedule` 模块非常适用于简单的任务调度，但它不适用于高性能的生产环境。如果需要更复杂的定时任务管理，可能需要使用像 `APScheduler` 这样的高级任务调度器。