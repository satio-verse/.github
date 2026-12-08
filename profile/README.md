<div align="center">

# S.A.T.I.O

**跟现实接轨的虚拟世界，加住在里面的 AI 角色。已有：桌面客户端与插件目录；在做：共用文件格式与测试世界。**

3D 房间是她的家，终端是她的嘴，插件是她的本事。

<br>

[![在线目录](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E7%9B%AE%E5%BD%95-satio--verse.gitgraduate.com-c92a3d?style=flat-square&labelColor=1b1c22)](https://satio-verse.gitgraduate.com)
[![Release](https://img.shields.io/github/v/release/satio-verse/satio-verse?style=flat-square&label=release&labelColor=1b1c22&color=c92a3d)](https://github.com/satio-verse/satio-verse/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-c92a3d?style=flat-square&labelColor=1b1c22)](https://github.com/satio-verse/satio-verse/blob/main/LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-c92a3d?style=flat-square&labelColor=1b1c22)](https://github.com/satio-verse/satio-verse)
[![Last commit](https://img.shields.io/github/last-commit/satio-verse/satio-verse?style=flat-square&label=%E6%9C%80%E8%BF%91%E6%8F%90%E4%BA%A4&labelColor=1b1c22&color=6b7280)](https://github.com/satio-verse/satio-verse/commits/main)

</div>

---

## 这是什么

目前已有的部分是 S.A.T.I.O 桌面客户端，它是「她」的物理外壳与监视器：一个全屏 3D 房间 + 一条终端，角色的人格、声音、记忆跑在你自己机器上，不经过任何服务器。

- **桌面主窗口** —— 黄昏客厅 + 底部胶囊对话 + 游戏化 HUD（认知流 / 记忆星图 / 能力阵列 / 数据大盘）
- **能力层** —— 插件与「世界」（体素街区、2D 广场、聊天、游戏）通过 `wmworld.json` 契约接入，装之前先出报告
- **本机优先** —— LLM、TTS、语音识别都在本机跑；没有模型时自动退化为 mock，照样能开
- **可自己扩展** —— 布置器改房间，插件改本事，世界改她能去哪

## 两个仓库

| 仓库 | 它是什么 | 技术 |
| :--- | :--- | :--- |
| [**satio-verse**](https://github.com/satio-verse/satio-verse) | 主干：桌面外壳、世界层（schema / 账本 / 体素）、插件宿主与市场契约、社区服务器 | Python · TypeScript · three.js |
| [**satio-plugins**](https://github.com/satio-verse/satio-plugins) | 官方插件与世界的目录：PR 提交，CI 做契约校验，合入即进在线目录 | Python · JSON 契约 |

## 三分钟跑起来

```bash
git clone https://github.com/satio-verse/satio-verse.git
cd satio-verse

python -m venv .venv && . .venv/Scripts/activate   # Windows
pip install -r requirements.txt

python -m wm.services up
# 打开 http://127.0.0.1:8790/pet/satio.html
```

没有模型也能开：把 `config/local.json` 里的引擎切成 `mock`。

## 在线目录

社区服务器公开一个只读索引，客户端在「市场 → 添加源」里填它的地址即可：

- 目录页 —— <https://satio-verse.gitgraduate.com>
- 机器可读索引 —— <https://satio-verse.gitgraduate.com/index.json>
- 健康检查 —— <https://satio-verse.gitgraduate.com/health>

## 边界

这个组织**只开源外壳、契约与世界层**。角色的人格文档、声音模型、VRM、记忆库、聊天日志不在这里——它们属于各自的本机实例。

插件默认停用、默认最小权限；世界接口在安装前会被 `install_gate` 分类和校验，动作名冲突、过度权限、缺契约都会在装之前被指出来。

<div align="center">
<sub>Apache-2.0（代码）· CC BY-NC 4.0（文档）· 2026 S.A.T.I.O Verse</sub>
</div>
