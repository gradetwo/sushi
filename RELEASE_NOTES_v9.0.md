# Changelog

## v9.0.0 (2026-12-18)
- 扩充全字库至 **9,874 汉字**（10,086 字形，GB2312 一级字库 100% 覆盖 + 300 Big5 常用与古籍补字）。
- 完整发布 5 款生产字重（TTF + WOFF2）：`DongpoXingkai-Text` (400)、`DongpoXingkai-Regular` (400)、`DongpoXingkai-Bold` (700)、`DongpoXingshu-Regular` (400)、`DongpoXingshu-Bold` (700)。
- 极简框字（目/日/自/白/口/田/四/回/月/物等）内白提亮（内部横画 0.72× + 字腔外扩 1.07×）。
- 扩展至 20+ 参数化草化部件家族，新增 `亻/扌/木/忄/土/王/辶/贝/竹/广` 行书连带重写。
- 接入逐字向量灰度自救机制（>0.43 自动 0.83× 减细、<0.14 自动 1.16× 补厚），全库 0 空字形，24px 内白 100% 达标。
- 补全完整 OpenType 特性表（`calt`, `ss01`, `kern`, `vkrn`, `vert`, `vrt2`, `halt`, `vhal`, `palt`, `vpal`, `tnum`）及 `vhea`/`vmtx` 竖排度量。
