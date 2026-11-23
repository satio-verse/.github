# S.A.T.I.O · 组织档案

这个仓库只做两件事：

1. `profile/README.md` —— 显示在 [github.com/satio-verse](https://github.com/satio-verse) 组织首页上的介绍。改完直接生效，不需要发版。
2. 组织级默认文件（后续会陆续加：Issue 模板、安全策略、贡献指引入口）。

## 想改组织首页

编辑 `profile/README.md`，提 PR 即可。写法就是普通 Markdown + GitHub 允许的少量 HTML（`<div align="center">` 之类），图片用外链（徽章走 shields.io）。

## 和另外两个仓库的分工

| 仓库 | 内容 |
| :--- | :--- |
| `satio-verse` | 代码：外壳、世界层、插件契约、社区服务器 |
| `satio-plugins` | 插件/世界目录，PR 提交 + CI 契约校验 |
| `.github`（本仓） | 组织首页介绍与组织级默认文件 |
