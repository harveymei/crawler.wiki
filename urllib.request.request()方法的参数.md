`urllib.request.Request()` 是 Python 标准库 `urllib.request` 模块中的一个类，用于创建 HTTP 请求对象，提供了比 `urlopen()` 更强大的功能，如设置请求方法、自定义请求头等。

## 方法签名：
```python
urllib.request.Request(url, data=None, headers={}, origin_req_host=None, unverifiable=False, method=None)
```

## 参数说明：
1. **`url`**（必需）：  
   - 目标 URL，必须是字符串。
   - 例如：
     ```python
     req = urllib.request.Request("http://example.com")
     ```

2. **`data`**（可选）：  
   - 发送的数据（通常用于 `POST` 请求）。
   - 必须是 `bytes` 类型，如果为 `None`，默认为 `GET` 请求。
   - 例如：
     ```python
     data = bytes("key=value", encoding="utf-8")
     req = urllib.request.Request("http://example.com", data=data)
     ```

3. **`headers`**（可选）：  
   - 传递 HTTP 头部信息，类型为字典 `{}`。
   - 例如：
     ```python
     headers = {"User-Agent": "Mozilla/5.0"}
     req = urllib.request.Request("http://example.com", headers=headers)
     ```

4. **`origin_req_host`**（可选）：  
   - 指定请求的来源主机，通常用于日志记录或特殊 HTTP 代理。

5. **`unverifiable`**（可选）：  
   - 是否为不可验证的请求（默认 `False`）。  
   - `True` 表示请求不会触发用户交互（如 Cookie 认证）。

6. **`method`**（可选）：  
   - 指定 HTTP 方法（`GET`、`POST`、`PUT`、`DELETE` 等）。
   - 例如：
     ```python
     req = urllib.request.Request("http://example.com", method="PUT")
     ```

---

## 使用示例：

### **1. 发送 GET 请求**
```python
import urllib.request

req = urllib.request.Request("http://example.com")
response = urllib.request.urlopen(req)
print(response.read().decode())
```

---

### **2. 发送 POST 请求**
```python
import urllib.request

url = "http://example.com"
data = bytes("username=admin&password=123456", encoding="utf-8")
headers = {"User-Agent": "Mozilla/5.0", "Content-Type": "application/x-www-form-urlencoded"}

req = urllib.request.Request(url, data=data, headers=headers, method="POST")
response = urllib.request.urlopen(req)

print(response.status)
print(response.read().decode())
```

---

### **3. 设置自定义 User-Agent**
```python
import urllib.request

url = "http://example.com"
headers = {"User-Agent": "Mozilla/5.0"}

req = urllib.request.Request(url, headers=headers)
response = urllib.request.urlopen(req)

print(response.read().decode())
```

---

### **4. 发送 DELETE 请求**
```python
import urllib.request

url = "http://example.com/resource/1"
req = urllib.request.Request(url, method="DELETE")
response = urllib.request.urlopen(req)

print(response.status)
print(response.read().decode())
```

---

### **5. 处理 HTTPS 证书问题**
```python
import urllib.request
import ssl

url = "https://example.com"
context = ssl._create_unverified_context()

req = urllib.request.Request(url)
response = urllib.request.urlopen(req, context=context)

print(response.read().decode())
```

---

## 总结：
- `Request()` 用于创建 HTTP 请求对象，可用于 `urlopen()` 发送请求。
- `data` 参数用于 `POST` 请求，必须是 `bytes`。
- `headers` 允许自定义 HTTP 头，如 `User-Agent`、`Referer` 等。
- `method` 允许显式指定 HTTP 方法（`GET`、`POST`、`PUT`、`DELETE` 等）。
- 可用于处理 RESTful API 请求、模拟浏览器访问等高级功能。

如果需要更简洁、易用的 HTTP 请求库，建议使用 `requests` 库。