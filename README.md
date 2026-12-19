# 苏轼行书 · Dongpo Calligraphy (V9.1)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-sushi.wangda.today-8a2e24)](https://sushi.wangda.today)
[![License](https://img.shields.io/badge/License-Arphic%20PL%201999%20%2B%20Bitstream%20Vera-2f5d50)](./LICENSE)
[![Hanzi](https://img.shields.io/badge/Hanzi-9%2C874%20%7C%20GB2312%20L1%20100%25-3a322c)](#字体家族与实测指标)

以北宋苏轼墨迹真迹（台北故宫博物院藏《黄州寒食诗帖》、《前赤壁赋》苏轼亲笔段、《洞庭春色赋》、《中山松醪赋》）为唯一笔法取法基准设计的开源中文书法字体家族。全家族包含 **赤壁行楷** 与 **寒食行书** 双风格共 **5 款字重**（TTF + WOFF2），完整覆盖 **9,874 汉字**（10,086 字形）。

- **在线体验与竖排手卷实测**：[https://sushi.wangda.today](https://sushi.wangda.today)
- **开源仓库**：[https://github.com/gradetwo/sushi](https://github.com/gradetwo/sushi)

![苏轼行书 V9.1 五字重样张](./specimens/Dongpo_V9_Family_Specimen.png)

## 字体家族与实测指标

| 字体文件（TTF / WOFF2） | 中文名 / 定位 | 字重 | 体积（TTF / WOFF2） | 墨覆盖率 | 扁宽比 W/H | 重心 CoG | 24px 最小内白 |
|---|---|---:|---|---:|---:|---:|---|
| `DongpoXingkai-Text` | 赤壁行楷 · 正文阅读版 | 400 | 16.29 MB / 6.76 MB | 0.262 | 1.183 | 0.465 | 2.24px (100%) |
| `DongpoXingkai-Regular` | 赤壁行楷 · 常规 | 400 | 15.99 MB / 6.7 MB | 0.277 | 1.212 | 0.466 | 3.0px (100%) |
| `DongpoXingkai-Bold` | 赤壁行楷 · 粗体 | 700 | 15.45 MB / 6.61 MB | 0.312 | 1.223 | 0.467 | 2.83px (100%) |
| `DongpoXingshu-Regular` | 寒食行书 · 常规 | 400 | 15.74 MB / 6.75 MB | 0.311 | 1.228 | 0.468 | 2.24px (100%) |
| `DongpoXingshu-Bold` | 寒食行书 · 浓韵粗体 | 700 | 15.16 MB / 6.62 MB | 0.342 | 1.231 | 0.468 | 2.24px (100%) |

![寒食诗帖全本 129 字与前赤壁赋真迹段竖排实测](./specimens/Dongpo_V9_Scroll_Masterpiece.png)

## 书法美学与工程特性

- **纯正苏轼笔法基因**：跳过《前赤壁赋》卷首文徵明补书 36 字，完全以苏轼真迹墨迹为基准；还原侧锋尖入、横轻竖重（1:1.8–2.1）、塌肩圆转、短促钝钩、重按平捺、扁宽左低右高体势（W/H 1.18–1.23，重心 0.465–0.468）。
- **20+ 参数化草化部件家族**：支持 `氵、灬、雨、讠、艹、纟、彳、火、宀、口、亻、扌、木、忄、土、王、辶、贝、竹、广` 行书连带草化，配合 14 个行书招牌草法与横画 Z 形使转。
- **极简框字内白提亮 & 逐字灰度自救**：全字库 9,935 个汉字字形构建时逐字做向量覆盖率检测与微孔清理，自动平衡过暗/偏细离群字，24px 距离变换最小内白 100% 达标。
- **完整 OpenType 排版支持**：
  - `GSUB`：`calt`（30 个高频字重字自动轮换 +「年年」长竖结构变体）、`ss01`（帖体变体集）、`vert` / `vrt2`（直排标点）、`tnum`（等宽数字）。
  - `GPOS`：`kern` / `vkrn`（经典词组字组紧排）、`halt` / `palt` / `vhal` / `vpal`（横/直排标点挤压），内建完整 `vhea` / `vmtx` 竖排度量。

## Web 引用示例

```html
<link rel="stylesheet" href="css/dongpo-calligraphy.css">
<style>
  .poem-vertical {
    font-family: "Dongpo Xingshu", serif;
    writing-mode: vertical-rl;
    font-feature-settings: "calt" 1, "vkrn" 1, "vert" 1, "vhal" 1;
  }
  .article-body {
    font-family: "Dongpo Xingkai Text", serif;
    font-feature-settings: "calt" 1, "kern" 1, "palt" 1;
  }
</style>
```

## 开源许可

本仓库采用清晰的双开源许可，无 SIL OFL 1.1 混用：
- **汉字与手绘中文标点**：基于 Make Me a Hanzi 笔画中轴几何，遵循 **Arphic Public License (1999)**。
- **拉丁字母与数字**：取自 DejaVu Serif，遵循 **Bitstream Vera License / Public Domain**。

> **协议一句话**：汉字 Arphic PL 1999，西文 DejaVu Serif（Bitstream Vera 条款）。嵌入 app 免授权，商用亦可，保留 LICENSE 与版权声明即可。改字体再分发，须同协议开放并注明改动。只用不改，你的 app 代码协议不受影响。
