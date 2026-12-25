# RigLab · 3D 装机实验室

在 Windows 上自由搭配硬件，旋转、放大和拆解整机。进入接线实验室后，从安装 CPU、涂硅脂开始，接好每一根线，最后按下机箱电源键。

**[下载 Windows x64 免安装版](https://github.com/ShawnCNE/RigLab/releases/download/v5.1.0/RigLab-5.1.0-win-x64.exe)**　·　[查看版本说明](https://github.com/ShawnCNE/RigLab/releases/tag/v5.1.0)

<p align="center">
  <img src="./previews/tk2.webp" width="32%" alt="乔思伯 TK-2 海景房">
  <img src="./previews/ch270.webp" width="32%" alt="九州风神 CH270 立式装机">
  <img src="./previews/aorus.webp" width="32%" alt="技嘉 AORUS MASTER 显卡">
</p>

## 快速上手

1. 点击顶部机箱名称，从 12 款机箱中选择一款。左侧选中零部件，右侧查看规格或更换型号。
2. 拖动旋转视角，滚轮缩放，右键拖动平移。用「全部拆解」查看内部布局，用「复位」装回整机。
3. 在「接线实验室」切换到「手动装机」，逐件拖入硬件。放大接口查看标识、针数和方向，完成接线后按机箱电源键。

## 5.1 更新

- 按安装图调整九州风神 CH270 的电源托架、显卡和侧置冷排，并修正多款 ITX 机箱的装配间隙。
- 新增猫头鹰 NH-L9a-AM5、ID-COOLING IS-47-XT、利民 AXP90-X53 FULL、九州风神 AK400、利民 Phantom Spirit 120 SE 和猫头鹰 NH-U12S redux。可按下压、单塔、双塔筛选。
- 补充主板散热装甲、显卡侧边及技嘉 AORUS 扇叶灯效，支持切换灯光配色。

## 运行与校验

下载发布页中的 `RigLab-5.1.0-win-x64.exe`，双击运行。程序使用 Microsoft Edge WebView2 运行时，3D 视图需要 WebGL 支持。请使用发布页的 EXE，GitHub 自动生成的源码压缩包不包含可执行文件。

在下载目录打开 PowerShell，运行以下命令校验文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\RigLab-5.1.0-win-x64.exe
```

v5.1.0 的 SHA-256 为 `09292AB0CF21EA4B208FEE4EC77F65BD2367B4382CD5FBC92DBFA5E36E65C37A`。

## 使用说明

本项目为独立制作的装机教学模拟。硬件模型、接线、灯光和兼容性检查经过简化，实际装机请以对应型号的厂商手册为准。品牌及商标归各自权利人所有。
