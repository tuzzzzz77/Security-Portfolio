# xss-labs-7 双写绕过 漏洞复现报告

## 1. 漏洞概述

| 项目 | 说明 |
| --- | --- |
| 漏洞类型 | 反射型 XSS —— 黑名单替换逻辑缺陷（双写绕过） |
| 风险等级 | 高危 |
| 影响范围 | 使用 `str_replace` 单次替换关键字的过滤机制 |

## 2. 环境说明

- **靶机**：Windows 10 + phpStudy（Apache 2.4 + PHP 5.2.17）
- **攻击机**：本机（浏览器）
- **辅助工具**：开发者工具（查看源码）

## 3. 漏洞原理分析

Level 7 后端先对输入做 `strtolower()` 转小写，然后用 `str_replace` 将 `script`、`on`、`href` 等关键字替换为空字符串。

但替换只进行一次，不递归。因此，攻击者可以在关键字中嵌套自身，如 `scrscriptipt`，中间的 `script` 被删除后，剩下 `script` 重新拼成合法标签。

## 4. 复现步骤

### 4.1 构建 Payload

```html
"><scrscriptipt>alert(1)</scrscriptipt>//
```

### 4.2 发送请求

```text
http://127.0.0.1:84/xss-labs/level7.php?keyword="><scrscriptipt>alert(1)</scrscriptipt>//
```

页面弹出 1。

### 4.3 验证原理

查看源码，发现 `<input value="">` 后面跟了 `<script>alert(1)</script>`，说明 `scrscriptipt` 中的 `script` 被删除后剩下了 `script`，标签闭合成功。

## 5. 原理分析

- 双写绕过是一种经典的绕过方式，尤其适用于单次替换的黑名单
- 攻击者可以轻松构造出各种变体，如 `oonclicknclick`、`hhrefref` 等

## 6. 修复建议

- 使用递归替换或循环替换直到不再变化
- 改用白名单校验，只允许字母数字等安全字符
- 对输出进行上下文编码，而非依赖输入过滤

## 7. 参考资料

- xss-labs 源码（`level7.php`）
- PHP `str_replace()` 函数行为说明
