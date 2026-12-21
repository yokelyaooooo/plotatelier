<div align="center">

# plotatelier

**为 *Nature* / *Science* / *Cell* 级别论文打造的多面板矢量配图工坊。**

灵感来自 *Figma Pro* 与 *Apple Keynote*：在浏览器中粘贴实验 CSV 数据，自由编排 `a / b / c / d` 多面板顶刊尺寸画板（`89mm` 单栏 / `183mm` 双栏），一键预览色盲模拟，导出可编辑 **矢量 SVG**、**300-DPI PNG** 与 **LaTeX `\begin{figure}`** 代码片段。

[![CI](https://github.com/yokelyaooooo/plotatelier/actions/workflows/ci.yml/badge.svg)](https://github.com/yokelyaooooo/plotatelier/actions/workflows/ci.yml)
[![Live Demo](https://img.shields.io/badge/在线体验-GitHub%20Pages-0f766e.svg)](https://yokelyaooooo.github.io/plotatelier/)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e.svg)](./LICENSE)

**[🚀 立即在线体验](https://yokelyaooooo.github.io/plotatelier/)** · [English](./README.md) · **简体中文**

</div>

---

<div align="center">
  <img src="./assets/hero-studio.png" alt="plotatelier 多面板科研配图工坊" width="100%" />
</div>

<br />

## 动图演示

<div align="center">
  <img src="./assets/demo.gif" alt="plotatelier 切换顶刊配色、布局与色盲模拟演示" width="100%" />
</div>

---

## 核心特性

- **6 类纯矢量科研图表**：分组柱状图（SD/SEM/95% CI 误差棒 + 抖动散点 + 显著性括号）、箱线图（IQR 须与离群值）、散点线性回归（95% 置信带 + `R²` / `p`）、皮尔逊相关热力矩阵、多模型 ROC 曲线（梯形 AUC）、带阴影置信带的训练/剂量曲线。
- **期刊规范与无障碍配色**：内置 *Nature* / *Science* / *Cell* / *NeurIPS* 规范与 *NPG* / *Okabe-Ito* / *Viridis* / *Lancet* 色板，支持真实毫米宽度与 **红/绿色盲实时模拟**。
- **一键导出**：纯矢量 `.svg`、**300-DPI** 高清 `.png` 与 LaTeX `\begin{figure}` 代码。
- **零构建、零后端、数据绝不出本地**。

## 更多截图

<table>
  <tr>
    <td width="50%"><img src="./assets/figure-export.png" alt="导出矢量图预览" width="100%" /></td>
    <td width="50%"><img src="./assets/colorblind-dark.png" alt="深色模式与色盲模拟" width="100%" /></td>
  </tr>
</table>

## 本地运行与测试

```bash
git clone https://github.com/yokelyaooooo/plotatelier.git
cd plotatelier
python -m http.server 8080
npm test
```

## 开源协议

[MIT](./LICENSE) © 2026 [yokelyaooooo](https://github.com/yokelyaooooo)
