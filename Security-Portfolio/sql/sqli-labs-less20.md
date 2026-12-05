# 漏洞复现报告：SQLi-Labs Less-20 – Cookie 注入（明文，报错/UNION 双通道）

## 1. 漏洞概述

- **漏洞类型**：SQL 注入 – Cookie 明文参数注入
- **风险等级**：高危
- **影响范围**：把 `$_COOKIE['uname']` 直接拼入 `SELECT ... FROM users WHERE username='$coookie'` 的应用

## 2. 环境说明

- **靶机**：Docker + `acgpiano/sqli-labs`
- **攻击机**：本机 + Burp Suite 或浏览器 Cookie 编辑器
- **前置条件**：先用 `admin/admin` 登录，服务端下发 `Cookie: uname=admin`

## 3. 漏洞原理分析

Less-20 登录后，刷新页面时后端用 Cookie 里的 `uname` 反查用户：

