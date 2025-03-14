<html><head></head><body><h2><strong>HTTP 请求头参数及用途</strong></h2>
<p>在 <code>urllib.request.Request()</code> 或 <code>requests</code> 库中，我们可以自定义 HTTP 请求头（Headers），以控制请求行为、模拟浏览器访问、携带认证信息等。</p>
<hr>
<h2><strong>1. 常见 HTTP 请求头参数</strong></h2>
<h3><strong>（1）通用请求头</strong></h3>

Header | 说明 | 示例
-- | -- | --
User-Agent | 识别客户端（浏览器、爬虫等） | "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
Accept | 指定客户端可接收的内容类型 | "text/html,application/xhtml+xml"
Accept-Encoding | 指定支持的压缩格式 | "gzip, deflate"
Accept-Language | 指定语言偏好 | "en-US,en;q=0.9"
Connection | 连接方式（keep-alive 或 close） | "keep-alive"
Referer | 来源 URL，防止 CSRF | "https://google.com"
Host | 目标服务器域名 | "example.com"
Origin | 请求的来源（跨域请求） | "https://mywebsite.com"
DNT | "Do Not Track" 隐私请求 | "1"


<hr>
<h2><strong>2. 设置请求头的用途</strong></h2>
<h3><strong>（1）模拟浏览器访问</strong></h3>
<p>有些网站会拒绝非浏览器访问，此时需要设置 <code>User-Agent</code>：</p>
<pre><code class="language-python">import urllib.request

headers = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"}
req = urllib.request.Request("http://example.com", headers=headers)
response = urllib.request.urlopen(req)

print(response.read().decode())
</code></pre>
<hr>
<h3><strong>（2）发送 JSON 数据</strong></h3>
<pre><code class="language-python">import urllib.request
import json

url = "http://example.com/api"
data = json.dumps({"username": "admin", "password": "123456"}).encode("utf-8")

headers = {
    "User-Agent": "Mozilla/5.0",
    "Content-Type": "application/json"
}

req = urllib.request.Request(url, data=data, headers=headers, method="POST")
response = urllib.request.urlopen(req)

print(response.read().decode())
</code></pre>
<hr>
<h3><strong>（3）携带身份认证信息</strong></h3>
<pre><code class="language-python">headers = {"Authorization": "Bearer your_token_here"}
req = urllib.request.Request("http://example.com/api", headers=headers)
response = urllib.request.urlopen(req)
</code></pre>
<hr>
<h3><strong>（4）防止 CSRF</strong></h3>
<p>在某些网站请求时，需要带 <code>Referer</code> 或 <code>X-CSRF-Token</code>：</p>
<pre><code class="language-python">headers = {
    "Referer": "https://example.com/login",
    "X-CSRF-Token": "token-123"
}
</code></pre>
<hr>
<h3><strong>（5）防止爬虫被封</strong></h3>
<p>使用 <code>User-Agent</code> 和 <code>Referer</code> 伪装：</p>
<pre><code class="language-python">headers = {
    "User-Agent": "Mozilla/5.0",
    "Referer": "https://google.com"
}
</code></pre>
<hr>
<h2><strong>总结</strong></h2>
<ol>
<li><code>User-Agent</code> 伪装客户端，防止被拒绝访问。</li>
<li><code>Authorization</code> 携带身份认证信息（Token / Basic Auth）。</li>
<li><code>Content-Type</code> 设定请求体格式，通常为 <code>application/json</code> 或 <code>x-www-form-urlencoded</code>。</li>
<li><code>Referer</code> 防止 CSRF 攻击，部分 API 需要正确的 <code>Referer</code>。</li>
<li><code>Cookie</code> 维持会话，如模拟登录状态。</li>
<li><code>Cache-Control</code> 影响缓存策略，如 <code>"no-cache"</code> 强制刷新。</li>
</ol>
<p>这样设置请求头可以有效提升 HTTP 请求的稳定性和可控性！ 🚀</p></body></html>