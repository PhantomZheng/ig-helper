# IG 小助手 (重构版)

[![Greasy Fork](https://img.shields.io/badge/Greasy%20Fork-IG%20小助手-brightgreen)](https://greasyfork.org/zh-CN/scripts/566062-ig-helper-mobile-reconstruct)
[![Version](https://img.shields.io/badge/版本-1.0.3--mobile--reconstruct-blue)](https://github.com/PhantomZheng/ig-helper/releases)
[![License](https://img.shields.io/badge/许可证-GPLv3-green)](LICENSE)

> **一个 Tampermonkey 油猴脚本**，增强 Instagram 移动端网页的浏览体验，提供便捷的媒体资源下载功能。
>
> 基于 [IG Helper](https://greasyfork.org/zh-CN/scripts/404535-ig-helper)（作者 SN-Koarashi）进行优化重构。本版本优先适配了**移动端**并**兼容桌面版**网页。

## ✨ 功能特性

### 1️⃣ 单资源下载
- 一键下载当前显示的图片或视频
- 自动解析页面中最高可用分辨率

### 2️⃣ 批量下载
- 弹窗展示帖子中所有媒体资源（图片和视频）
- 支持逐个选择或一键下载全部
- 下载前可预览缩略图

### 3️⃣ 全屏查看
- 在无干扰的全屏遮罩层中查看图片/视频
- 支持单图和多图帖子

### 4️⃣ 页面优先提取与智能 API 回退
- 优先直接从当前页面 DOM 读取媒体资源，不额外发起网络请求
- 图片默认取 `srcset` 中最大宽度对应的最高质量地址
- 读取页面内嵌 JSON，补全轮播中未渲染的子项和视频
- 仅当页面数据不可用时，才回退到 GraphQL / REST API 策略

## 📦 安装方法

### 前置条件
- 安装油猴脚本管理器：[Tampermonkey](https://www.tampermonkey.net/)（推荐）或 [Violentmonkey](https://violentmonkey.github.io/)

### 从 Greasy Fork 安装（推荐）
👉 [点击安装](https://greasyfork.org/zh-CN/scripts/566062-ig-helper-mobile-reconstruct)

### 从 GitHub Raw 安装
👉 [从 GitHub 直接安装](https://raw.githubusercontent.com/PhantomZheng/ig-helper/main/src/ig-helper.user.js)

## 🚀 使用方法

1. 在手机浏览器或桌面浏览器中打开 [Instagram](https://www.instagram.com)
2. 进入任意帖子（照片、轮播或 Reels）
3. 鼠标悬停/点击媒体区域 — 你会看到一个浮动工具栏，包含 3 个按钮：

| 按钮 | 图标 | 功能 |
|--------|------|------|
| 下载当前 | ⬇️ | 下载当前显示的媒体 |
| 批量下载 | 📑 | 打开批量下载弹窗 |
| 全屏查看 | 🔍 | 打开全屏查看器 |

## 📝 更新日志

### 2026/12/18 — v1.0.3

- 批量下载改为「DOM 优先」：从当前页面读取媒体资源，DOM 不完整时读取页面内嵌 JSON，最后才回退到 Media API，避免批量请求触发 Instagram 风控。
- 图片默认使用 `srcset` 中最大宽度对应的地址，单张下载与批量下载均按最高质量获取。
- 自动补全轮播中未渲染的子项，以及 DOM 中为 `blob:` 地址的视频。
- 合并页面数据与 DOM 结果时，保留 DOM 中的最高分辨率图片地址。
- 过滤头像、小图标等非帖子媒体，并按 URL 去重。

### 2026/02/27 — v1.0.2

- 实现批量下载功能。
- 穿透当前 IG 官方拦截，批量操作按钮新增显示。
- 优化批量操作按钮的功能。

完整记录见 [CHANGELOG.md](CHANGELOG.md)。

## ⚠️ 免责声明

- 本脚本会从当前页面读取媒体，并可能在页面数据不可用时回退到 Instagram 的内部 API。**请自行承担使用风险。**
- 大量使用此脚本，尤其是批量下载或回退到内部 API 时，**可能触发 Instagram 的自动化机器人检测**，从而导致账号警告、被注销甚至被封禁。
- 本项目仅供**学习研究使用**。请尊重 Instagram 的服务条款。

## 🤝 贡献指南

欢迎提交 Pull Request！

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'feat: add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 提交 Pull Request

### 开发说明
- 所有代码开发和测试均基于 **Chrome 浏览器 + Tampermonkey 扩展**
- 由于 Instagram 前端框架迭代和个人差异，每个人呈现的页面布局和节点名称可能会有所不同。因此，所有的开发和测试都是基于我所看到的页面，这可能会导致少数人的脚本无法运行，请见谅。

## 📄 许可证

本项目采用 **GNU General Public License v3.0** 开源许可证 — 详见 [LICENSE](LICENSE) 文件。

## 🙏 致谢

- 原版 [IG Helper](https://greasyfork.org/zh-CN/scripts/404535-ig-helper) 作者 **SN-Koarashi (5026)**
- jQuery（通过 CDN）提供 DOM 操作支持
- Tampermonkey API 提供油猴脚本能力支持
