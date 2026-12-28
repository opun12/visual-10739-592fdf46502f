# 峰谷记录本 / #10739
行情走势·Visual Coding 数据看板·中等

下载完整目录，使用 Chrome 或 Edge 直接打开 index.html。无构建步骤，无需网络、插件、账号、后端或安装依赖。刷新恢复初始状态。
brief.md 是原始委托，input.json 是输入，index.html 是含等值内嵌数据的参考实现，rubric.md 用于验收。更改输入时请将 index.html 中的 data 常量同步替换。
逐日记录最早峰值，比较每个后续价与当时峰值之差占峰值的比例。锁定最深的一次后，从该谷日向后查找首个不低于对应峰值的价格。
desktop.png 和 mobile.png 是两档宽度下的实测参考，来源与授权见 sources.md。
