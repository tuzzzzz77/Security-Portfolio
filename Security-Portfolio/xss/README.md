# XSS-Labs 漏洞复现笔记

> 跨站脚本攻击（XSS）的系统化复现与方法论沉淀 —— 从闭合属性到编码绕过再到漏洞链的完整攻击面探索

本项目收录了我在 XSS-Labs 靶场中精选的 **5 个代表性关卡** 的漏洞复现报告。与逐关罗列 payload 的流水账不同，这里只收录**具备不同绕过思路的场景**，每篇报告聚焦一类绕过手法：单引号闭合事件注入、黑名单双写绕过、HTML 实体编码绕过、HTTP 头注入、AngularJS 漏洞链。通过这些报告，你可以看到 XSS 从「最基础的反射型」到「DOM 型 + 第三方库利用」的完整演进路径。

---

## ⚠️ 免责声明

本项目所有内容**仅用于安全技术学习与授权测试环境**。文中涉及的 payload、脚本与利用思路，禁止用于任何未经授权的真实系统。因滥用造成的后果由使用者自行承担。

靶场环境均为本地 phpStudy 搭建，不涉及任何线上资产。

---

## 📖 报告索引

| # | 关卡 | 绕过手法 | 核心技术点 | 状态 |
|---|------|---------|-----------|------|
| 01 | [Level 3](./xss-labs-3-单引号闭合与事件注入.md) | 单引号闭合 + 事件注入 | `htmlspecialchars` 默认不转义单引号、`autofocus` 自动触发 | ✅ |
| 02 | [Level 7](./xss-labs-7-双写绕过.md) | 黑名单双写绕过 | `str_replace` 单次替换缺陷、`scrscriptipt` 嵌套构造 | ✅ |
| 03 | [Level 8](./xss-labs-8-HTML实体编码绕过.md) | HTML 实体编码绕过 | `href` 属性自动解码、`javascript:` 伪协议实体编码 | ✅ |
| 04 | [Level 11](./xss-labs-11-Referer头注入.md) | HTTP Referer 头注入 | 请求头未被过滤、隐藏 input 注入事件属性 | ✅ |
| 05 | [Level 15](./xss-labs-15-AngularJS-ng-include漏洞链.md) | AngularJS `ng-include` 漏洞链 | 第三方库指令控制、跨页面 XSS 串联 | ✅ |

> **为什么选这五关？**
> 它们覆盖了 XSS 的主要绕过类别：
> - **输出上下文绕过** → Level 3（属性值单引号闭合）
> - **输入过滤绕过** → Level 7（双写）、Level 8（实体编码）
> - **攻击面扩展** → Level 11（HTTP 头）、Level 15（第三方库）

---

## 🗺️ 知识点覆盖

### 绕过手法分类

| 绕过类别 | 原理 | 代表关卡 |
|---------|------|---------|
| 属性值闭合 | 利用未转义的单引号闭合属性，注入事件处理器 | Level 3 |
| 黑名单替换缺陷 | 单次替换不递归，关键字内部嵌套自身 | Level 7 |
| HTML 实体编码 | 浏览器解码后再执行，绕过字符串匹配 | Level 8 |
| HTTP 请求头注入 | 开发者只过滤 GET/POST，忽略 Header | Level 11 |
| 第三方库指令利用 | `ng-include` 加载外部页面，串联其他 XSS | Level 15 |

### 关键技巧总结

- **单引号闭合**：`htmlspecialchars($str)` 默认只转义双引号，单引号可被利用
- **双写绕过**：`str_replace('script','', 'scrscriptipt')` → `script`
- **实体编码**：`javascript:alert(1)` 整体编码后，`href` 自动解码执行
- **请求头注入**：Referer / User-Agent / Cookie 均可作为注入点
- **漏洞链**：利用 `ng-include` 包含另一个存在 XSS 的页面，形成复合攻击

---

## 🛠️ 环境搭建

### 靶场部署

XSS-Labs 靶场使用 phpStudy 搭建（Apache + PHP 5.x）：

1. 下载 XSS-Labs 源码

```
git clone https://github.com/do0dl3/xss-labs.git
```

2. 将源码放入 phpStudy 的 WWW 目录（例如 D:/phpstudy/WWW/xss-labs）
3. 启动 phpStudy 的 Apache + MySQL
4. 浏览器访问

```
http://127.0.0.1:84/xss-labs/level3.php # 端口根据 phpStudy 配置调整
```

> 💡 如果使用 Docker，也可以自行打包镜像，但 phpStudy 在 Windows 下更方便调试源码。

### 环境信息

| 组件 | 版本 |
|------|------|
| 靶场版本 | XSS-Labs (Latest) |
| Web 服务 | Apache 2.4 + PHP 5.2.17 |
| 操作系统 | Windows 10 |
| 测试工具 | 浏览器开发者工具 / Burp Suite |

---

## 📂 目录结构

```
xss-labs/
├── README.md # 本文件
├── xss-labs-3-单引号闭合与事件注入.md
├── xss-labs-7-双写绕过.md
├── xss-labs-8-HTML实体编码绕过.md
├── xss-labs-11-Referer头注入.md
├── xss-labs-15-AngularJS-ng-include漏洞链.md
```

---

## 📝 每篇报告的结构

所有报告遵循统一模板，方便快速查阅：

1. **漏洞概述** —— 类型、风险等级、影响范围
2. **环境说明** —— 靶机、攻击机、辅助工具
3. **漏洞原理分析** —— 后端代码逻辑、绕过依据
4. **复现步骤** —— 构造 Payload → 发送请求 → 验证原理
5. **风险分析** —— 实际危害与可能的升级路径
6. **修复建议** —— 编码转义、白名单校验、CSP 策略等
7. **参考资料** —— 源码位置、官方文档、延伸阅读

---

## 🔍 阅读建议

- **想了解 XSS 绕过的基础套路**：按 Level 3 → Level 7 → Level 8 的顺序读，覆盖属性闭合、黑名单绕过、编码绕过三大经典手法
- **想了解攻击面扩展**：看 Level 11（HTTP 头注入）和 Level 15（第三方库漏洞链），这两关展示了 XSS 不止于 URL 参数
- **关注防御侧**：每篇第 6 节的修复建议汇总起来，就是一份 XSS 防护清单

---

## 📌 后续计划

- [ ] 补充 Level 4（`<>` 被编码时的 `onclick` 事件绕过）
- [ ] 补充 Level 10（隐藏参数注入）
- [x] 编写 XSS 自动化检测脚本（Python + Selenium）
- [ ] 增加 CSP 绕过案例分析

---

## 📚 参考资料

- [XSS-Labs 官方仓库](https://github.com/do0dl3/xss-labs)
- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP XSS Filter Evasion Cheat Sheet](https://owasp.org/www-community/xss-filter-evasion-cheatsheet)
- [PHP `htmlspecialchars()` 函数文档](https://www.php.net/manual/en/function.htmlspecialchars.php)
- [AngularJS ng-include 文档](https://docs.angularjs.org/api/ng/directive/ngInclude)

---

## 📄 License

本作品集采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh) 协议，转载请注明出处，禁止商业使用。