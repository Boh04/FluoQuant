<p align="center"><img src="assets/logo.png" width="72" alt="FluoQuant"></p>
<h1 align="center">FluoQuant</h1>
<p align="center">对荧光标记的细胞核进行计数，逐核复核分类，并从结果表定位到原图。</p>
<table align="center">
<tr>
<th align="center">Windows 预览版</th>
<th align="center"><a href="#软件界面">查看示例</a></th>
</tr>
<tr>
<td align="center">2.0 Preview 01 · Windows x64<br>内部测试中 · 暂未开放下载</td>
<td align="center">模拟荧光图像<br>细胞核分割与标记物复核</td>
</tr>
</table>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="https://github.com/Boh04/FluoQuant/releases">版本发布</a> ·
  <a href="NOTICE.md">组件说明</a> ·
  <a href="https://github.com/Boh04/FluoQuant/issues">问题反馈</a>
</p>

[主要功能](#主要功能) · [软件界面](#软件界面) · [如何读结果](#如何读结果) · [文件格式](#文件格式) · [引用示例](#引用示例)

**第一次使用？** 先看[示例界面](#软件界面)。选中表格中的一行，在图像中找到对应的细胞核。对照各通道同一位置的信号，再决定是否修改分类。

> [!IMPORTANT]
> **解读实验结果前**，请先在自己的图像上对照人工计数，核实分割和分类结果。示例阈值仅用于演示。

## 主要功能

- **分割细胞核。** 绘制互不重叠的感兴趣区域（ROI），在核通道上运行分水岭分割。
- **复核双标记分类。** 查看同一核区域内两种标记物各自的原始荧光强度均值，在图像和结果表之间双向定位待复核对象。
- **追溯计数结果。** 按区域、图像和动物汇总计数，同时保留对象坐标、复核记录和每张图像的分析参数。

## 软件界面

![合成荧光图的对象复核界面](assets/review.png)

点击表格中的行可定位细胞核，点击图像里的对象可查看各通道的原始均值。截图使用内置合成数据。

## 快速上手

**Windows x64 便携预览版**

便携包发布后，从 Releases 下载 Windows x64 ZIP。完整解压至可写目录，双击 **Start.cmd**。已包含运行环境，程序未签名，Windows 实机验证待完成。

### 首次分析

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

**合并计数时要扣除重复的双阳性核。** A+ 和 B+ 都包含 AB+。例如，A+ 有 30 个核，B+ 有 20 个核，其中 8 个核为双阳性，那么至少一种标记物阳性的核共有 30 + 20 − 8 = 42 个。

关闭标记后，该列的零值没有测量意义。动物汇总按组别和动物编号累加，缺少编号的图像不计入。请确认视野无重复。当前版本不执行组间统计检验。

## 文件格式

| 输入图像 | 要求 |
| --- | --- |
| TIFF、OME-TIFF | 单平面，8 位或 16 位无符号整数，轴顺序须受支持 |
| PNG、JPEG | 常规图像 |
| Z 轴堆栈、时间序列、显微镜专有格式 | 先将所需平面导出为支持的格式 |

预览版使用分水岭分割，暂不支持 AI 分割。Linux 环境下仅用模拟图像做过检查。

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

配套组图工具 [FluoPanel](https://github.com/Boh04/FluoPanel) 可用于排版荧光图像并导出可编辑的 PowerPoint 组图。

## 许可与反馈

FluoQuant 为闭源软件，公开仓库用于提供文档和收集反馈。第三方组件遵循各自的许可，详见[组件说明](NOTICE.md)。

请在 [Issues](https://github.com/Boh04/FluoQuant/issues) 中注明软件版本、Windows 版本、输入格式和复现步骤。

运行 **Check.cmd** 可生成 Check.log。反馈前请隐去个人路径，优先用模拟图复现。项目文件包含图像和样本信息，请勿直接上传未公开数据。
