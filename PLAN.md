# AngioTool 自动化批量分析方案

## Context

用户有免疫荧光染色的脑组织血管图片（20x 物镜，TIFF 格式，存储在本机），目前使用 AngioTool 手动一张张处理：导入 → 调4个参数 → 分析 → 导出。目标是批量自动化。

关键确认：
- **同一批次所有图片使用同一套参数** → 大幅简化，不需要每张图改参数
- **先试 AngioTool-Batch**（社区版批量工具），不行再实施 GUI 自动化

## Phase A: AngioTool-Batch（首选，无需脚本）

**AngioTool-Batch** (github.com/jbendtsen/AngioTool-Batch) 是社区改写的 AngioTool v2.0，原生支持批量处理：

1. 用户在目标电脑下载 `AngioTool-Batch.jar`
2. 设置一次参数（和分析原版一样的那些参数）
3. 选择图片文件夹
4. 点击 Run → 所有结果自动导出到一个 Excel

**需要用户做的**：用同一批图片分别跑原版 AngioTool 和 AngioTool-Batch，对比输出结果是否一致。如果一致，问题解决，不需要任何自动化脚本。

## Phase B: pyautogui GUI 自动化（如果 Phase A 不行）

由于同一批次参数不变，脚本只需自动化四个操作：**打开图片 → 点 Analyze → 导出 → 关闭**。

参数由用户在 AngioTool 中手动设置一次并 Save Preferences，AngioTool 每次启动自动加载。

### 文件结构

```
angiotool_automation/
├── config.yaml              # 文件夹路径、AngioTool路径、等待时间
├── run.bat                  # 双击运行
├── run_analysis.py          # 主入口
├── calibrate.py             # 校准向导（目标电脑上运行一次）
├── src/
│   ├── controller.py        # 核心循环：打开→等待→分析→导出→关闭
│   ├── calibrator.py        # 交互式校准：截图Analyze按钮等关键元素
│   ├── finder.py            # OpenCV模板匹配
│   ├── actions.py           # pyautogui封装
│   ├── validator.py         # 验证导出文件
│   ├── recovery.py          # 错误重试/恢复
│   └── reporter.py          # batch_summary.csv生成
├── reference_images/        # 校准模板图片 + calibration.json
├── logs/
└── requirements.txt
```

### 单张图片处理流程

```
1. Ctrl+O → 输入图片完整路径 → Enter
2. 等待黄色血管覆盖层出现（检测黄色像素比例）
3. 点击 Analyze 按钮（OpenCV模板匹配定位）
4. 等待分析完成（检测结果窗口出现/固定等待）
5. Ctrl+S → 输入导出路径 → Enter
6. 验证 Excel 文件已生成（大小>0）
7. Ctrl+W 关闭图片
8. 记录到 batch_summary.csv
```

### 为什么简化了

原来需要处理4个参数的 UI 自动化（血管直径多选刻度、强度双滑块、复选框+数值框），现在因为**同批次参数不变**，改为用户手动设置一次 + Save Preferences，脚本不管参数。

### 校准系统（目标电脑运行一次）

交互式向导引导用户点击：
1. AngioTool 窗口标题栏（用于定位窗口）
2. Analyze 按钮（最关键）
3. File 菜单 → Save As 菜单项（备用导出路径）

所有截图保存在 reference_images/，坐标按比例存储（分辨率无关）。

### 关键技术点

| 要素 | 方案 |
|------|------|
| 窗口定位 | `pygetwindow` 按标题查找 AngioTool 窗口 |
| 按钮点击 | OpenCV `matchTemplate` + `TM_CCOEFF_NORMED`，置信度>0.85 |
| 文件选择 | 键盘输入完整路径（比模拟点击文件对话框更可靠） |
| 血管检测确认 | 截取图片显示区域，统计黄色像素比例（覆盖层出现=血管已识别） |
| 分析完成判断 | 检测 Export 按钮是否变为可用 / 等待结果表格出现 / 固定超时 |
| 错误恢复 | 每步3次重试，AngioTool崩溃自动重启，processed_images.txt支持断点续跑 |
| 高DPI适配 | `pyautogui.FAILSAFE=True`，校准阶段记录DPI缩放比 |

### 实施步骤

1. 创建目录结构和 requirements.txt
2. 实现 src/actions.py + src/finder.py（底层操作和模板匹配）
3. 实现 calibrate.py（校准向导）
4. 实现 src/controller.py（主循环状态机）
5. 实现 src/validator.py + recovery.py + reporter.py
6. 创建 run.bat 和 config.yaml 模板
7. 编写 SETUP_GUIDE.md（用户安装说明）

### 依赖

```
pyautogui>=0.9.54
opencv-python>=4.8.0
pyyaml>=6.0
openpyxl>=3.1.0
xlrd>=2.0.0
Pillow>=10.0.0
pygetwindow>=0.0.9
```

目标电脑已有 Python 3.12 + Java（运行 AngioTool 所需）。

## 验证方式

分两阶段：
1. **开发阶段**：在开发机用 Notepad/画图测试 pyautogui + OpenCV 模板匹配的基本功能
2. **目标电脑**：用户安装依赖 → 运行校准向导 → 1-2张测试图片 → 确认结果 → 批量运行
