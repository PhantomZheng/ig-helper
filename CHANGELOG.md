# Changelog

## [1.0.3-mobile-reconstruct] - 2026-12-18

### Added
- 页面优先的媒体提取 — 批量下载优先读取当前页面 DOM，不额外发起网络请求
- 页面内嵌 JSON 提取 — 从 `script[type="application/json"]` 补全轮播中未渲染的子项和视频
- DOM 与页面数据合并 — 页面数据补全资源清单，DOM 提供最高质量地址
- 来源日志 — 控制台输出媒体来源（DOM / page-data / API）和资源数量，便于排查

### Fixed
- 批量下载被 Instagram 拦截 — 减少对内部 API 的依赖，4 路 API 仅作为最后的回退
- 图片下载质量不足 — 解析 `srcset` 宽度描述符，默认选择最大宽度对应的最高质量地址（单张与批量下载均生效）
- 过滤头像、小图标等非帖子媒体，并按 URL 去重

### Changed
- 版本号升级至 `1.0.3-mobile-reconstruct`

## [1.0.2-mobile-reconstruct] - 2026-02-27

### Added
- 批量下载功能 — 弹窗展示帖子中所有媒体资源，支持多选后批量下载
- 多 API 回退机制 — 使用 4 种 GraphQL/REST API 策略获取媒体数据
- 全屏查看器 — 在当前页面打开全屏媒体查看器

### Fixed
- 移动端页面滚动穿透问题 — 使用 `overscroll-behavior: contain` 隔离滚动链
- 媒体资源提取逻辑 — 修复多图帖子中视频/图片的定位问题
- 按钮注入冲突 — 避免重复注入和图片/视频容器识别错误

### Changed
- 按钮容器样式优化 — 增加半透明背景和模糊效果，提升视觉体验
- API 请求头更新 — 适配 Instagram 最新的接口要求

## [1.0.1] - 基于原 IG Helper 的首次重构

### Added
- 移动端布局适配 — 按钮直接注入到 `article` 内
- 单资源下载功能
- 基础样式定义和 SVG 图标

### Changed
- 整体代码结构重构 — 从原版 [IG Helper](https://greasyfork.org/zh-CN/scripts/404535-ig-helper) (by SN-Koarashi) 基础上进行优化
