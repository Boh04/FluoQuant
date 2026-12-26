<p align="center"><img src="assets/logo.png" width="76" alt="FluoQuant"></p>
<h1 align="center">FluoQuant</h1>
<p align="center">面向神经科学研究的荧光图像定量分析软件<br>2.0 Preview 01 · Windows x64 · 测试版</p>

[English](README.md) · [版本发布](https://github.com/Boh04/FluoQuant/releases) · [问题反馈](https://github.com/Boh04/FluoQuant/issues)

## 主要功能

- 绘制多个 ROI，分割细胞核并按双标记分类。
- 在图像和数据表之间双向定位，逐个复核疑似对象。
- 按区域、图像和动物汇总计数，保留复核记录。

## 软件界面

![合成荧光图的对象复核界面](assets/review.png)

点击表格中的行可定位细胞核，点击图像里的对象可查看各通道的原始均值。截图使用内置合成数据。

**闭源预览版。** 公开仓库用于发布文档和收集反馈。Windows 程序仍在内部测试，暂未开放下载。

## 快速上手

便携包发布后，从 Releases 下载 Windows x64 ZIP。完整解压至可写目录，双击 **Start.cmd**。已包含运行环境，程序未签名，Windows 实机验证待完成。

1. **Prepare**　使用示例区域，或导入自己的单平面图像并绘制互不重叠的 ROI。独立灰度图需提前配准且尺寸和位深相同。核实通道顺序和像素尺寸。
2. **Analyze**　指定核通道，可选标记 A 和 B。示例中 C1 用于核分割，C2 和 C3 分别对应 A 和 B。运行分水岭分割前请按实际数据调整阈值。
3. **Review**　按 N 定位下一个疑似对象。检查通道局部图，修改类别后点应用，再按 A 计入或 X 排除。Ctrl+Z 和 Ctrl+Y 可撤销、重做当前图像的对象修改。
4. **Export**　移出示例图，完成所有图像的分析和待复核项再导出。中途可按 Ctrl+S 保存项目。

## 如何读结果

每个自动对象对应一个核分割区域。阳性判定采用核区域内原始像素均值。显示白点仅改变观感。人工补录点缺少分割轮廓，面积和均值留空。

| 文件 | 内容 |
| --- | --- |
| Cells.csv | 单对象坐标、分类、强度和复核状态，保留排除记录 |
| ROI.csv、Summary.csv | 区域、图像、组内动物计数 |
| Review.csv、Pipeline.json | 操作记录和各图像参数 |
| 标记 PNG、Project.flqproj | 带轮廓的图像和含原始像素的可恢复项目 |

A+ 和 B+ 都包含 AB+。关闭标记后，该列的零值没有测量意义。动物汇总按组别和动物编号累加，缺少编号的图像不计入。请确认视野无重复。当前版本不执行组间统计检验。

## 文件格式

支持轴序明确的二维 8/16 位无符号 TIFF、OME-TIFF 和常规 PNG、JPEG。Z/T 堆栈及厂商专有格式请先导出单平面。暂未接入 AI 分割。云端仅使用合成图验证，请先用人工计数核对真实样本。

## 引用示例

Tianhao Wang. *FluoQuant*（2.0 Preview 01）[计算机软件]。[GitHub](https://github.com/Boh04/FluoQuant)

论文方法部分可参考以下写法，请注明实际使用的版本。

> 使用 FluoQuant 2.0 Preview 01（Tianhao Wang，https://github.com/Boh04/FluoQuant ）分割细胞核、复核标记物阳性判定并按感兴趣区域汇总计数。

## 致谢

同系列的 [FluoPanel](https://github.com/Boh04/FluoPanel) 为 FluoQuant 的多通道对照和同一区域联动查看提供了设计参考。

FluoQuant 的设计与开发从以下科学成像项目中获得了灵感。

- [napari](https://napari.org/) — 多维图像显示、图层管理与交互式标注
- [ZN Viewer](https://github.com/shenxicao/zn-viewer) — 显微图像工作流程、定量分析与可复现的结果报告
- [Fiji](https://fiji.sc/) — 图像处理与 ROI 管理
- [CellProfiler](https://cellprofiler.org/) — 模块化图像分析流程与批量处理
- [QuPath](https://qupath.github.io/) — 细胞对象管理、分类与测量
- [Cellpose](https://www.cellpose.org/) — 基于深度学习的细胞分割设计

衷心感谢这些项目的开发者和贡献者为科学成像社区所做的工作。FluoQuant 是独立项目，与上述项目没有隶属关系，也未获得其官方背书。

## 署名

**Boh** · 创建与维护  
**ChatGPT (OpenAI)** · AI 辅助开发

## 许可与反馈

FluoQuant 为闭源软件。第三方组件遵循各自的许可，详见[组件说明](NOTICE.md)。

运行 **Check.cmd** 可生成 Check.log。反馈前请隐去个人路径，优先用模拟图复现。项目文件包含图像和样本信息，请勿直接上传未公开数据。
