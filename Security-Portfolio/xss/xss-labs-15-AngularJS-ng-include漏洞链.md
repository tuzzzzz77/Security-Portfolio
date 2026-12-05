# xss-labs-15 AngularJS ng-include 漏洞链 漏洞复现报告

## 1. 漏洞概述

| 项目 | 说明 |
| --- | --- |
| 漏洞类型 | DOM-based XSS —— AngularJS `ng-include` 包含外部资源 |
| 风险等级 | 高危（可串联其他 XSS 漏洞） |
| 影响范围 | 使用 AngularJS 且未对 `ng-include` 路径做白名单的应用 |

## 2. 环境说明

- **靶机**：Windows 10 + phpStudy（Apache 2.4 + PHP 5.2.17）
- **攻击机**：本机（Burp Suite）
- **辅助工具**：xss-labs 其他关卡（如 Level 1）

## 3. 漏洞原理分析

Level 15 的页面引入了 AngularJS 库，并通过 `ng-include` 指令动态加载外部 HTML 片段。

`ng-include` 的值由用户参数 `src` 控制，且未做任何过滤。攻击者可以指定 `src` 指向 xss-labs 中另一个存在 XSS 漏洞的页面（如 Level 1），并在该页面的参数中注入恶意代码。当 `ng-include` 加载该页面时，恶意代码被渲染并执行，形成漏洞链。

## 4. 复现步骤

### 4.1 确定可利用的源

- 已知 Level 1 无过滤，可以直接输出 `<script>alert(1)</script>`
- 构造 URL：

```text
level1.php?name=<script>alert(1)</script>
```

- 单独访问 Level 1 确认弹窗

### 4.2 构造 ng-include 路径

在 Level 15 页面中，`ng-include` 的值需要是一个相对路径或绝对路径。由于 xss-labs 各关卡在同一目录下，可以使用相对路径：

```text
?src='level1.php?name=<img src=1 onerror=alert(1)>'
```

> **注意**：这里用 `<img onerror>` 代替 `<script>`，因为某些浏览器可能会在 `ng-include` 加载时过滤 script 标签，但 img onerror 更稳定。

### 4.3 发送请求

访问：

```text
http://127.0.0.1:84/xss-labs/level15.php?src='level1.php?name=<img src=1 onerror=alert(1)>'
```

页面加载后，`ng-include` 将 Level 1 的内容嵌入，其中包含 `<img src=1 onerror=alert(1)>`，由于图片加载失败，`onerror` 触发，弹出 1。

### 4.4 验证原理

查看页面元素，可以看到：

```html
<div class="well" ng-include="'level1.php?name=<img src=1 onerror=alert(1)>'">
```

AngularJS 将其转换为 `<span class="ng-scope">` 并包含目标页面内容。

## 5. 风险分析

- 这种漏洞链技术可以绕过单个页面的过滤，利用其他可信页面的 XSS 达到攻击目的
- 攻击者可以构造更复杂的 payload，如窃取当前页面的 Cookie 或执行任意操作

## 6. 修复建议

- 对 `ng-include` 的路径进行白名单校验，只允许特定的安全页面
- 禁用 AngularJS 的 `ng-include` 指令，改用服务端包含或安全的客户端组件
- 对包含的页面输出进行严格的 XSS 防护，从源头消除 XSS
- 使用 CSP 策略限制页面只能加载同源资源

## 7. 参考资料

- xss-labs 源码（`level15.php`、`level1.php`）
- AngularJS 官方文档：ngInclude
- OWASP DOM Based XSS Prevention Cheat Sheet
