# AngioTool 自动化批量分析项目

## 背景

免疫荧光脑组织血管图片（20x 物镜，TIFF 格式），需要使用 AngioTool 软件进行血管网络形态计量学分析。
当前手动流程：导入图片 → 调整参数 → 分析 → 导出 Excel → 重复下一张。

**目标**：批量自动化整个流程。

## 项目状态（2026-05-31）

### 已探索

- **AngioTool 原版**：Java GUI 应用，NCI 开发，无 API、无批量模式、无命令行接口
- **AngioTool-Batch (AngioTool 2.0)**：社区改版，GitHub: jbendtsen/AngioTool-Batch，最新 release r9 (2024-07)，拥有原生批量处理功能。尚未在目标电脑上测试
- **GUI 自动化方案**：pyautogui + OpenCV 模板匹配，已设计详细方案见 PLAN.md

### 关键决策点

1. 同一批次图片使用同一套分析参数 → 大幅简化自动化
2. 优先测试 AngioTool-Batch，若输出与原版一致则无需脚本
3. 若 AngioTool-Batch 不可用，实施 pyautogui GUI 自动化

### 待解决

- AngioTool-Batch 是否有 "Distance in pixel → Distance in mm" 的校准功能？
- 用户需要在目标电脑上测试 AngioTool-Batch

## 下一步

1. 在目标电脑下载运行 AngioTool2.jar，验证功能和输出一致性
2. 若无像素→毫米校准功能，评估后期换算 vs 回退到 pyautogui 方案
3. 确定方案后实施

## 方案文件

- [PLAN.md](PLAN.md) — 完整技术方案（双层级：AngioTool-Batch 优先，pyautogui 备选）

## 相关技能/工具

- Fiji/ImageJ 已安装于目标电脑（S:\Fiji.app），含 Bio-Formats 插件
- 备选血管分析工具：Angiogenesis Analyzer (ImageJ 插件)、VESNA (3D 分析)、REAVER
