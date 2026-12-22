# 睡眠时间范围图 / Sleep range chart

把 Excel / CSV 睡眠记录画成每晚一根的“入睡—苏醒”时间条。
A single-file web tool that turns a sleep log into a nightly time-range chart.

## 用法 / Usage
用浏览器打开 `index.html`，选择文件（可先试 `sample.csv`，内容是虚构数据）。
需要联网加载 SheetJS。数据只在浏览器本地处理。

## 数据格式 / Format
| 日期（起-止） | 第一段 | 第二段 | 时长 |
|---|---|---|---|
| 1.1——1.2 | 23:20——8:30 | N/A | 9h10m |

## 功能 / Features
- 分段睡眠双色显示，支持跨午夜
- 按季度 / 按月筛选，平均时长
- 纵轴自适应或 24 小时
- 时长核对，导出 PNG

时间按钟表时间计算，不处理夏令时切换。

## Credits
Made by dywthabt. Code written with help from Claude (Anthropic).
