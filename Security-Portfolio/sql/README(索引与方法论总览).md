# SQLi-Labs 漏洞复现笔记

> SQL 注入的系统化复现与方法论沉淀 —— 从「闭合判断」到「注入位置迁移」的完整图谱

本项目记录了我在 SQLi-Labs 靶场前 22 关中的实战复现过程。与逐关罗列 payload 的通关流水账不同，这里只收录**具备代表性的注入场景**，每篇报告聚焦一个技术要点：注入点的位置差异、闭合方式的判定、无回显条件下的数据外带手段，以及对应的修复方案。

---

## ⚠️ 免责声明

本项目所有内容**仅用于安全技术学习与授权测试环境**。文中涉及的 payload、脚本与利用思路，禁止用于任何未经授权的真实系统。因滥用造成的后果由使用者自行承担。

靶场环境均为本地 Docker 容器，不涉及任何线上资产。

---

## 📖 报告索引

| # | 关卡 | 注入位置 | 注入类型 | 核心技术点 | 状态 |
|---|------|---------|---------|-----------|------|
| 01 | [Less-07](./less07-outfile.md) | GET `id` | UNION + 文件写入 | `'))` 闭合、`INTO OUTFILE` 落地 Webshell、`secure_file_priv` 前提 | ✅ |
| 02 | [Less-17](./less17-update.md) | POST `passwd` | 报错注入（UPDATE） | UPDATE 语句无回显、子查询别名绕过「不能查询同表」限制 | ✅ |
| 03 | [Less-18](./less18-user-agent.md) | HTTP `User-Agent` | 报错注入（INSERT） | 请求头注入、`EXTRACTVALUE` 32 字符截断与分片 | ✅ |
| 04 | [Less-20](./less20-cookie.md) | Cookie `uname` | UNION / 报错双通道 | Cookie 明文注入、客户端可控输入的认知误区 | ✅ |
| 05 | [Less-21](./less21-cookie-base64.md) | Cookie `uname` | UNION / 报错（Base64） | 编码混淆绕过、`base64_decode` 后拼接的伪防护 | ✅ |
| 06 | Less-01/05/08/09 | GET `id` | 决策树综述 | 闭合 → 反馈 → 注入类型的三步判定 | 🚧 计划中 |

> **为什么选这五关？**
> 它们恰好覆盖了「注入点位置」的三个层级：**URL 参数 → 表单字段 → HTTP 请求头 / Cookie**。
> 真实攻防中，攻击面往往就藏在这些被开发者忽略的角落，而不是显眼的搜索框。

---

## 🗺️ 知识点覆盖

### 闭合方式判定
| 闭合形态 | 典型关卡 | 判断依据 |
|---------|---------|---------|
| `'` | Less-17 / 18 / 20 | 单引号报错 |
| `'))` | Less-07 | 逐层加括号试探 |
| `')` | Less-21 | 括号 + 引号组合 |

### 反馈类型与数据外带
| 反馈类型 | 适用条件 | 代表关卡 |
|---------|---------|---------|
| UNION 联合查询 | 有回显位 | Less-07 / 20 / 21 |
| 报错注入（EXTRACTVALUE） | 有错误回显、无回显位 | Less-17 / 18 / 20 / 21 |
| 文件写入（INTO OUTFILE） | FILE 权限 + 目录可写 | Less-07 |

### 关键绕过技巧
- **子查询别名**：`UPDATE` / `DELETE` 中查询同表会报 `You can't specify target table`，需包一层 `(SELECT * FROM users) x`
- **32 字符截断**：`EXTRACTVALUE` 单次最多返回 32 字符，长数据用 `SUBSTR(str, start, len)` 分片
- **编码伪防护**：Base64 / Hex / URL 编码只是传输层变换，解码后仍需参数化查询
- **请求头注入**：UA、Referer、X-Forwarded-For、Cookie 都是可控输入，与 GET/POST 同等危险

---

## 🛠️ 环境搭建

### 靶场启动

``` 拉取镜像（国内网络建议走加速源）
docker pull acgpiano/sqli-lab
```

``` 启动容器，映射到 8080
docker run -dt --name sqli-lab -p 8080:80 acgpiano/sqli-labs:latest
```

> 💡 **镜像拉取失败怎么办？**
> 直连 Docker Hub 在国内经常超时，可尝试前缀加速：
> ```bash
> docker pull docker.1ms.run/acgpiano/sqli-labs
> # 或
> docker pull docker.xuanyuan.me/acgpiano/sqli-labs
> ```
> 注意 `docker.m.daocloud.io` 对部分第三方镜像有白名单限制，可能返回 403。

### 初始化数据库

浏览器访问 `http://127.0.0.1:8080/`，**必须先点击页面顶部的 `Setup/reset Database for labs`**，等待提示成功后，各关卡才能正常读写数据。跳过这一步会出现「表不存在」「查询无结果」等问题。

### 环境信息

| 组件 | 版本 |
|------|------|
| 靶场镜像 | `acgpiano/sqli-labs:latest` |
| Web 服务 | Apache 2.4 + PHP 5.x |
| 数据库 | MySQL 5.7 |
| 测试工具 | 浏览器 / Burp Suite / HackBar |

### 清理环境

```
docker stop sqli-lab && docker rm sqli-lab
```

---

## 📂 目录结构

sqli-labs/
├── README.md # 本文件：索引与方法论总览
├── less07-outfile.md # UNION 注入 + INTO OUTFILE 写文件
├── less17-update.md # UPDATE 语句报错注入
├── less18-user-agent.md # User-Agent 头注入
├── less20-cookie.md # Cookie 明文注入
├── less21-cookie-base64.md # Cookie Base64 编码注入

---

## 📝 每篇报告的结构

为保证可读性与一致性，所有报告遵循统一模板：

1. **漏洞概述** —— 类型、风险等级、影响范围
2. **环境说明** —— 靶机、攻击机、辅助工具
3. **漏洞原理分析** —— 后端 SQL 拼接方式、闭合判定依据
4. **复现步骤** —— payload 构造 → 发送请求 → 验证原理
5. **风险分析** —— 实际危害与可能的升级路径
6. **修复建议** —— 参数化查询、权限收敛、配置加固
8. **参考资料** —— 官方文档与延伸阅读

---

## 🔍 阅读建议

- **想了解注入点如何迁移**：按 07 → 17 → 18 → 20 → 21 的顺序读，能看到攻击面从 URL 一路走到 Cookie
- **想学报错注入**：重点看 Less-17 和 Less-18，前者讲子查询别名，后者讲分片提取
- **想学编码绕过**：直接看 Less-21，配合 Less-20 对比理解「明文 vs 编码」
- **关注防御侧**：每篇第 6 节的修复建议汇总起来，就是一份 SQL 注入防护清单

---

## 📌 后续计划

- [ ] 补充 Less-01/05/08/09 决策树综述（UNION → 报错 → 布尔 → 时间）
- [x] 编写 Python 布尔盲注自动化脚本，放入 `tools/`
- [x] 补充 MySQL / PostgreSQL / MSSQL 注入语法差异对比
- [ ] 增加 WAF 绕过视角（注释分割、大小写混淆、内联注释）

---

## 📚 参考资料

- [SQLi-Labs 官方仓库](https://github.com/Audi-1/sqli-labs)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [PortSwigger Web Security Academy: SQL Injection](https://portswigger.net/web-security/sql-injection)
- [MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/)

---

## 📄 License

本作品集采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh) 协议，转载请注明出处，禁止商业使用。