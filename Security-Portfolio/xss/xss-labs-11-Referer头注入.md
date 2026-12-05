# xss-labs-11 HTTP Referer 头注入 漏洞复现报告

## 1. 漏洞概述

| 项目 | 说明 |
| --- | --- |
| 漏洞类型 | 反射型 XSS —— HTTP 头注入（Referer） |
| 风险等级 | 高危 |
| 影响范围 | 直接将 HTTP 请求头字段拼入 HTML 且未过滤的场景 |

## 2. 环境说明

- **靶机**：Windows 10 + phpStudy（Apache 2.4 + PHP 5.2.17）
- **攻击机**：本机（Burp Suite）
- **辅助工具**：Burp Suite Community Edition

## 3. 漏洞原理分析

Level 11 的页面中有四个隐藏的 `<input>`，其中 `t_ref` 的 value 取自 `$_SERVER['HTTP_REFERER']`。

后端对 GET/POST 参数做了转义，但对 HTTP 请求头没有任何过滤。攻击者可以通过修改 Referer 头，注入 `"type="text"onmouseover="alert(1)`，将隐藏框变为可见并绑定事件。

## 4. 复现步骤

### 4.1 构造恶意 Referer

在 Burp Suite 中拦截对 `level11.php` 的请求，修改 Referer 头为：

```http
Referer: "type="text"onmouseover="alert(1)
```

### 4.2 发送请求

- 放行请求，页面正常加载
- 将鼠标移动到页面上新出现的输入框（原本隐藏的 `t_ref` 框现在可见），触发 `onmouseover`，弹出 1

### 4.3 验证原理

查看页面源码，找到 `<input name="t_ref" value="">` 后面紧跟着 `type="text" onmouseover="alert(1)"`，说明注入成功。

## 5. 风险分析

- HTTP 请求头（Referer、User-Agent、Cookie）经常被忽视，是 XSS 的隐蔽入口
- 攻击者可以通过社工或第三方站点控制 Referer，诱导用户触发

## 6. 修复建议

- 对所有输出到 HTML 的数据，无论来源（GET、POST、Cookie、Header），一律进行上下文编码
- 使用 `htmlspecialchars($str, ENT_QUOTES)` 对 Referer 值进行转义
- 考虑设置 `Referrer-Policy` 头减少 Referer 泄露风险

## 7. 参考资料

- xss-labs 源码（`level11.php`）
- OWASP XSS Prevention Cheat Sheet（Rule #3.1）
