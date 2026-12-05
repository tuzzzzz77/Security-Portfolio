# Upload-Labs 漏洞复现笔记

> 文件上传漏洞的系统化复现与方法论沉淀 —— 从前端校验到条件竞争的完整绕过链

本项目记录了我在 Upload-Labs 靶场中精选的 **6 个代表性关卡** 的漏洞复现过程。与逐关罗列 payload 的流水账不同，这里只收录**具备不同绕过思路的场景**，每篇报告聚焦一类绕过手法：前端校验、黑名单遗漏、系统特性利用、替换逻辑缺陷、图片马 + 文件包含、条件竞争。通过这些报告，你可以看到文件上传漏洞从「最简单的 JS 绕过」到「最难利用的条件竞争」的完整演进路径。

---

## ⚠️ 免责声明

本项目所有内容**仅用于安全技术学习与授权测试环境**。文中涉及的 payload、脚本与利用思路，禁止用于任何未经授权的真实系统。因滥用造成的后果由使用者自行承担。

靶场环境均为本地 Docker 或 phpStudy 搭建，不涉及任何线上资产。

---

## 📖 报告索引

| # | 关卡 | 绕过手法 | 核心技术点 | 状态 |
|---|------|---------|-----------|------|
| 01 | [Pass-01](./upload-Labs-01-前端校验绕过.md) | 前端 JS 校验绕过 | Burp 改包 / 禁用 JS、后端无校验 | ✅ |
| 02 | [Pass-04](./upload-Labs-04-htaccess注入.md) | 黑名单遗漏 `.htaccess` | Apache 配置注入、`SetHandler` 解析任意后缀 | ✅ |
| 03 | [Pass-07](./upload-Labs-07-空格绕过.md) | 黑名单未 trim 空格 | Windows 自动去除末尾空格、文件名伪装 | ✅ |
| 04 | [Pass-11](./upload-Labs-11-双写绕过.md) | 黑名单替换逻辑缺陷 | `str_ireplace` 单次替换、`pphphp` 双写绕过 | ✅ |
| 05 | [Pass-14](./upload-Labs-14-图片马文件包含.md) | 图片马 + 文件包含 | `getimagesize()` 仅校验文件头、`copy` 合并图片与木马 | ✅ |
| 06 | [Pass-18](./upload-Labs-18-条件竞争.md) | 条件竞争 | 先保存后删除的时间窗、多线程并发访问 | ✅ |

> **为什么选这六关？**
> 它们覆盖了文件上传绕过的主要类别：
> - **前端限制** → Pass-01
> - **黑名单遗漏** → Pass-04（`.htaccess`）、Pass-07（空格）、Pass-11（双写）
> - **白名单绕过** → Pass-14（图片马）
> - **逻辑缺陷** → Pass-18（条件竞争）

---

## 🗺️ 知识点覆盖

### 绕过手法分类

| 绕过类别 | 原理 | 代表关卡 |
|---------|------|---------|
| 前端校验绕过 | 禁用 JS 或改包，直接上传恶意文件 | Pass-01 |
| 黑名单遗漏 | 黑名单未包含 `.htaccess`、空格、双写变形等 | Pass-04 / 07 / 11 |
| 文件头伪造 | 在图片尾部附加 PHP 代码，绕过 `getimagesize()` | Pass-14 |
| 条件竞争 | 在删除前访问文件，使其驻留或生成新文件 | Pass-18 |

### 关键技巧总结

- **`.htaccess` 注入**：上传包含 `SetHandler application/x-httpd-php` 的 `.htaccess`，使任意后缀文件被当作 PHP 解析
- **Windows 文件名特性**：文件名末尾的空格 / 点号在保存时被自动去除，可用于绕过黑名单
- **双写绕过**：`str_ireplace('php', '', 'shell.pphphp')` 一次替换后剩下 `shell.php`
- **图片马制作**：`copy /b image.jpg + shell.php output.jpg` 合并文件，保留图片头
- **条件竞争脚本**：多线程持续上传与访问，利用时间差生成永久 Webshell

---

## 🛠️ 环境搭建

### 靶场部署

Upload-Labs 靶场可使用 phpStudy 或 Docker 部署。推荐 Docker 方式（避免污染宿主机环境）：

``` 拉取镜像（如使用 c0ny1/upload-labs）
docker pull c0ny1/upload-labs:latest
```

``` 启动容器，映射到 83 端口
docker run -dt --name upload-labs -p 83:80 c0ny1/upload-labs:latest
```

> 💡 如果使用 phpStudy 手动部署，将 Upload-Labs 源码放入 `WWW` 目录，确保 Apache 开启了 `mod_rewrite` 和 `AllowOverride`（Pass-04 需要）。

### 环境信息

| 组件 | 版本 |
|------|------|
| 靶场版本 | Upload-Labs (Latest) |
| Web 服务 | Apache 2.4 + PHP 5.x / 7.x |
| 操作系统 | Linux (Docker) / Windows (phpStudy) |
| 测试工具 | Burp Suite / 蚁剑 / Python 3 |

### 清理环境

```
docker stop upload-labs && docker rm upload-labs
```

---

## 📂 目录结构

```
upload-labs/
├── README.md # 本文件
├── upload-Labs-01-前端校验绕过.md
├── upload-Labs-04-htaccess注入.md
├── upload-Labs-07-空格绕过.md
├── upload-Labs-11-双写绕过.md
├── upload-Labs-14-图片马文件包含.md
├── upload-Labs-18-条件竞争.md
```

---

## 📝 每篇报告的结构

所有报告遵循统一模板，方便快速查阅：

1. **漏洞概述** —— 类型、风险等级、影响范围
2. **环境说明** —— 靶机、攻击机、辅助工具
3. **漏洞原理分析** —— 后端代码逻辑、绕过依据
4. **复现步骤** —— 构造 Payload → 上传操作 → 验证 Webshell
5. **风险分析** —— 实际危害与可能的升级路径
6. **修复建议** —— 白名单校验、文件重命名、权限控制等
7. **参考资料** —— 源码位置、官方文档、延伸阅读

---

## 🔍 阅读建议

- **想了解文件上传绕过的发展脉络**：按 01 → 04 → 07 → 11 → 14 → 18 的顺序读，可以看到绕过手法从「最简单的前端限制」逐步升级到「需要多线程脚本的条件竞争」
- **想学习黑名单绕过的常见手法**：重点看 Pass-04（遗漏 `.htaccess`）、Pass-07（空格）、Pass-11（双写），三者代表了黑名单最常见的三类缺陷
- **想了解白名单如何绕过**：看 Pass-14，理解文件头校验的局限性
- **想挑战高难度利用**：看 Pass-18，学习条件竞争的利用思路与脚本编写
- **关注防御侧**：每篇第 6 节的修复建议汇总起来，就是一份文件上传安全防护清单

---

## 📌 后续计划

- [ ] 补充 Pass-02（MIME 校验绕过）、Pass-03（黑名单遗漏特殊后缀）
- [x] 编写自动化上传测试脚本（Python），一键检测各类绕过
- [ ] 增加 Nginx 环境下 `.user.ini` 绕过案例
- [x] 补充图片马的多种制作方式（exiftool、十六进制编辑器）

---

## 📚 参考资料

- [Upload-Labs 官方仓库](https://github.com/c0ny1/upload-labs)
- [OWASP File Upload Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [Apache mod_rewrite 与 .htaccess 文档](https://httpd.apache.org/docs/current/howto/htaccess.html)
- [PHP `getimagesize()` 函数文档](https://www.php.net/manual/en/function.getimagesize.php)
- [GTFOBins: Linux 提权利用](https://gtfobins.github.io/)

---

## 📄 License

本作品集采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh) 协议，转载请注明出处，禁止商业使用。