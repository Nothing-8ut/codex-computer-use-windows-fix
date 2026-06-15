# Codex Computer Use Windows 修复记录

这是我个人在 **Windows 版 Codex Desktop** 上修复 **Computer Use 插件不可用** 问题时整理的记录。

最开始我的 Codex Desktop 中可以看到：

```text
设置 > 电脑操控
```

但是页面提示：

```text
Computer Use 插件不可用
```

后来经过排查发现，这个问题不一定是 Computer Use 插件本身缺失，而可能和 `openai-bundled marketplace`、`config.toml` 配置、`js_repl`、WindowsApps 权限以及运行组件加载有关。

---

## 参考来源

本次修复思路参考了知乎博主 **昔云（神秘代号 Gting3040）** 的文章：

[让智能体自己修：Windows 版 Codex 的 Computer Use 插件不可用，我最后这样解决了](https://zhuanlan.zhihu.com/p/2046532796445992551)

这篇文章给我的关键启发是：

> 不要只手动修改 `config.toml`，也不要只盯着 Computer Use 插件本身。
> 更重要的是先让 Codex 正确识别 `openai-bundled marketplace`。

在这个思路基础上，我结合自己电脑上的实际情况继续排查，最终整理出了本仓库中的修复记录。

---

## 仓库内容

本仓库主要包含三个文件：

* [`README.md`](./README.md)
  当前说明文件，用来简单介绍这个仓库的背景、来源和用途。

* [`Codex_Computer_Use_Windows_个人完整修复记录.md`](./docs/Codex_Computer_Use_Windows_个人完整修复记录.md)
  记录我自己这次完整的排障和修复过程。

* [`Codex_Computer_Use_Windows_参考修复记录.md`](./docs/Codex_Computer_Use_Windows_参考修复记录.md)
  整理参考修复思路，适合以后发给 Codex 或其他本地智能体阅读。

---

## 简单结论

这次问题不是单一故障，而是多个环节叠加导致的。

简单来说，最终有效思路是：

```text
先让 Codex 重新识别 openai-bundled，
再安装并启用 computer-use，
然后检查 js_repl 和运行组件加载问题。
```

具体修复过程和脚本内容见另外两个 Markdown 文件。

---

## 说明

本文只是我的个人修复记录，不是官方教程。

不同版本的 Codex Desktop、Windows 系统、插件版本和用户目录结构可能不同。

执行任何脚本或修改配置前，请先备份相关文件。
