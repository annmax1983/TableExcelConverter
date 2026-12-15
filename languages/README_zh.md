# TableGrab
[English](../README.md) | 中文 | [Español](README_es.md) | [Deutsch](README_de.md) | [日本語](README_ja.md) | [Français](README_fr.md)

一款轻量级浏览器扩展，一键提取网页原生 HTML 表格与 ARIA/div 数据网格，导出为 CSV 或 Excel（XLSX）文件。

> Chrome / Edge / Firefox 内核 · Manifest V3 · 最小权限 · 本地处理

---

## 为什么选择 TableGrab？

从政府网站、统计平台、行业数据页复制表格，结果格式错乱？TableGrab 直接读取表格结构，导出干净的 CSV 或 XLSX 数据——零复制错误，零格式丢失。

| 优势 | 说明 |
|------|------|
| 📊 **自动识别** | 扫描页面所有原生 `<table>` 与 ARIA/div 网格（role=grid/treegrid/table），显示行×列数 |
| 📗 **Excel 导出** | 真实合并单元格、样式/冻结表头、自动列宽，一表一 Sheet |
| 🔗 **合并单元格** | 正确处理 rowspan/colspan，保留表格结构 |
| 🧱 **div 网格** | 读取 MUI DataGrid / AG Grid 等网格，并去除固定列克隆表 |
| 👁️ **导出前预览** | 先查看表格内容，按需取消不需要的列 |
| 📋 **TSV / Markdown 复制** | 直接粘贴到 Excel、Notion、GitHub 或聊天工具 |
| 📦 **批量导出** | 单表/多选/全表一键导出 |
| 🔤 **无乱码** | UTF-8 BOM 编码修复中文乱码 |
| ⚡ **一键操作** | 即时下载，无需刷新页面 |
| 🔒 **隐私安全** | 权限精简，表格数据永不上传 |

---

## 功能特性

### 🆓 免费版

| 功能 | 说明 |
|------|------|
| 📊 **自动检测表格** | 找到所有有效原生表格与 ARIA/div 网格，过滤隐藏/布局表格 |
| 📗 **XLSX 导出** | 多 Sheet 工作簿，真实合并单元格、冻结表头、列宽自适应 |
| 🔗 **合并单元格支持** | 解析 rowspan/colspan，还原正确网格布局 |
| 🧱 **ARIA / div 网格** | 读取 role=grid/treegrid/table 结构（含 MUI、AG Grid），固定列克隆表自动合并 |
| 👁️ **导出前预览** | 滚动预览（最多 50 行），逐列勾选需要导出的列 |
| ☑️ **列选择** | 只导出选中的列，按表格记住列选择 |
| 📋 **复制 TSV / Markdown** | 一键复制，可直接粘贴到 Excel、Notion、GitHub 或聊天工具，遵循去空格设置 |
| ✅ **多选导出** | 勾选多个表格，合并导出 |
| 📦 **全表导出** | 一键导出页面所有表格 |
| 🔤 **UTF-8 BOM** | 默认开启，修复中文/CJK 字符乱码 |
| 🧹 **去空格清理** | 清除单元格内多余换行、空格、HTML 碎片 |
| 💡 **表格高亮** | 鼠标悬停列表，页面对应表格高亮显示 |
| 📁 **智能命名** | 自动生成文件名：网页标题_tables_时间戳.csv / .xlsx |
| 🔒 **每页任意 5 个表格** | 免费版每页可导出任意 5 个表格，每张表都能预览和勾选列 |

### ⭐ Pro 版（许可证）

| 功能 | 说明 |
|------|------|
| 📦 **无限制导出** | 取消每页 5 个表格的限制——导出页面上所有表格 |
| 🔄 **包含全部免费功能** | 以上所有功能，无任何限制 |

---

## 预览

<p align="center">
  <img src="../icons/icon128.png" alt="TableGrab Icon" width="80">
</p>

---

## 支持的浏览器

| 浏览器 | 状态 |
|--------|------|
| Google Chrome | ✅ 完全支持 |
| Microsoft Edge | ✅ 完全支持 |
| Mozilla Firefox | ✅ 完全支持 |

> **Firefox 说明：** 其余功能与 Chrome / Edge 一致。

---

## 安装

| 商店 | 链接 |
|---|---|
| Chrome 应用商店 | [在 Chrome 中安装](https://chromewebstore.google.com/detail/mekelpcokmdjgoiikpedhojmjappfeji) |
| Microsoft Edge 加载项 | [在 Edge 中安装](https://microsoftedge.microsoft.com/addons/detail/lhoelnklgfdihllglpjkpbinfkejceah) |
| Firefox 附加组件（AMO） | [安装 Firefox 版](https://addons.mozilla.org/firefox/addon/tablegrab-table-to-excel/) |

> 请只通过上方官方商店安装，避免使用第三方下载站。

---

## 使用方法

1. 访问任何含表格或 ARIA/div 数据网格的网页
2. 点击 **TableGrab** 图标
3. 表格自动识别，显示行×列信息
4. 悬停高亮，勾选要导出的表格；点**预览**可查看内容并选择列
5. 点击**导出全部**或**导出选中**，或使用**复制 TSV / Markdown**
6. CSV 或 XLSX 文件自动下载

---

## 已知限制

- div 网格需暴露 ARIA 角色（`grid`/`treegrid`/`table` 及行/单元格角色），如 MUI DataGrid、AG Grid；Canvas 渲染或没有可访问行/单元格结构的 div 网格无法读取
- 分页或虚拟滚动的表格只能导出当前 DOM 中已渲染的行和列
- 跨域 iframe 表格无法访问（浏览器安全限制）
- 复杂动态加密表格可能无法解析
- 超过 32,767 字符的单元格会截断，以符合 Excel 单元格上限

---

## 定价

免费版每页可导出任意 5 个表格（每张表都能预览、勾选列）。单工具授权可解除导出上限，全套件覆盖所有 VKT 扩展的 Pro 功能。

授权方案与价格详见 [VKT 定价](https://www.annmax1983.com/pricing.html)。

## 隐私

- ✅ 表格数据与页面内容永不上传——解析与 CSV/XLSX 导出均在本地完成
- ✅ 无分析、无追踪
- ✅ 权限：`activeTab` + `scripting` + `downloads` + `storage`，外加官方许可证服务器的站点访问权
- ✅ `storage` 仅用于许可证和设置，不存储浏览数据
- 🔑 Pro 版许可证的激活/校验仅连接官方许可证服务器（api.annmax1983.com），不传输任何表格数据

---

## 版权声明

本扩展仅读取网页上已加载的表格结构并转换为 CSV 或 XLSX 格式供本地下载。所有表格数据和网页内容版权归原始网站所有。用户不得将导出的数据用于商业转载、未授权再分发或其他侵权行为。因不当使用产生的一切法律责任由用户自行承担。

---

## 源码说明

> ⚠️ **本仓库仅用于项目展示，不发布完整源码。** 这里只有扩展的使用说明、更新日志与支持信息。

> 📥 **请前往官方浏览器商店下载安装：** Chrome Web Store · Microsoft Edge Add-ons · Firefox 附加组件（AMO）。本仓库不提供离线安装包，也不向终端用户分发源码包。

---

## 许可证

Copyright © 2026 TableGrab. All rights reserved.

本软件为闭源专有软件。未经作者书面授权，严禁反编译、逆向工程、破解、修改、重新打包、再分发或转售本软件（含全部或部分）。

---

## ❤️ 支持作者

**[👉 Ko-fi — 请作者喝杯咖啡](https://ko-fi.com/annmax?ref=tablegrab)**

---

## 链接

- **官方网站:** https://annmax1983.com/
- **本插件:** https://annmax1983.com/extensions/tablegrab
- **隐私政策:** https://annmax1983.com/privacy
- **联系:** support@annmax1983.com
