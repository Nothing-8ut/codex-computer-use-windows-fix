# Codex Computer Use Windows 修复记录与排障 Runbook

> 本文记录一次在 **Windows 11 + Microsoft Store 版 Codex Desktop** 环境下修复 **Computer Use 插件不可用** 的完整过程。
> 适合用作：
>
> * GitHub 学习记录；
> * 以后遇到同类问题时的排障文档；
> * 发给 Codex、Claude 或其他本地智能体读取并执行的参考材料。

---

## 1. 基本信息

| 项目                | 信息                              |
| ----------------- | ------------------------------- |
| 记录日期              | 2026-06-15                      |
| 系统环境              | Windows 11                      |
| Codex 类型          | Codex Desktop，Microsoft Store 版 |
| 用户目录              | `C:\Users\Lenovo`               |
| Codex Store 版本    | `26.609.4994.0`                 |
| Computer Use 插件版本 | `26.609.41114`                  |

---

## 2. 问题现象

一开始，Codex Desktop 里的：

```text
设置 > 电脑操控
```

页面能打开，但是页面中央显示：

```text
Computer Use 插件不可用
```

下面的“始终允许的应用”显示：

```text
暂无
```

这说明：

```text
Codex Desktop 本身已经有“电脑操控”这个设置入口，
但对应的 Computer Use 插件没有被正确发现、安装、启用或加载。
```

用户尝试过重启 Codex Desktop。打开之后页面先加载了一下，然后又回到同样状态。

因此，这不是单纯的 UI 卡住，也不是一次启动异常。

后面用户进入 Microsoft Store 查看 Codex 页面，显示：

```text
Codex
OpenAI
已安装版本 26.609.4994.0
上次更新日期 2026/6/13
```

Microsoft Store 页面也显示此应用适用于当前设备。

所以最初可以排除：

```text
系统完全不支持
应用版本过旧到完全不支持
```

---

## 3. 最初怀疑过的方向

一开始重点怀疑过这些原因：

1. Codex Desktop 没有安装 Computer Use 插件。
2. 插件已经安装，但没有在配置里启用。
3. Windows Store 版 Codex 的 bundled marketplace 没有正确暴露。
4. `.env` 里的本地代理配置影响 Codex 插件下载或加载。
5. `js_repl` 没打开，导致 Computer Use 的运行入口不能启动。
6. Windows sandbox 设置不合适。
7. Codex Desktop 主程序、Codex CLI、VS Code 扩展里的 CLI 版本不一致。
8. Microsoft Store 的 `WindowsApps` 目录文件有特殊保护，导致插件复制失败。

后来证明，这次问题不是单点故障，而是多个问题叠加。

真正的修复过程分成三层：

```text
第一层：让 openai-bundled marketplace 可见
第二层：安装并启用 computer-use / browser / chrome 插件
第三层：修复 Computer Use 运行组件的 exports 导出清单
```

---

## 4. 官方前提确认

排查过程中确认过 Codex 官方说明，核心结论是：

1. Windows 上 Codex Desktop 支持 Computer Use。
2. Computer Use 应该在 `Settings > Computer Use` 中安装和配置。
3. Computer Use 会通过本地运行组件控制 Windows 应用。
4. Codex 的本地状态和配置主要放在用户目录下的 `.codex` 中。
5. 如果管理员或配置禁用某些功能，Computer Use 也可能不可用。

因此，当 Microsoft Store 版本已经足够新，并且设置页里已经出现“电脑操控”入口时，重点不是：

```text
有没有这个功能
```

而是：

```text
本机的插件和运行组件是否被正确注册、启用和加载
```

---

## 5. 代理配置排查

检查到：

```text
C:\Users\Lenovo\.codex\.env
```

里面原本有本地代理配置，类似：

```env
HTTP_PROXY="http://127.0.0.1:7897"
HTTPS_PROXY="http://127.0.0.1:7897"
ALL_PROXY="http://127.0.0.1:7897"
NO_PROXY="localhost,127.0.0.1,::1"
```

为了排除代理影响，先备份了 `.env`：

```text
C:\Users\Lenovo\.codex\.env.bak-computer-use-20260615
```

然后把代理行注释掉。

但是重启 Codex 后问题仍然存在。

结论：

```text
代理不是这一次 Computer Use 插件不可用的核心原因。
```

后续建议：

如果本地代理确实运行在 `127.0.0.1:7897`，可以重新启用 `.env` 代理；如果代理软件没开，启用这些变量反而可能导致 Codex 联网失败。

推荐格式：

```env
HTTP_PROXY=http://127.0.0.1:7897
HTTPS_PROXY=http://127.0.0.1:7897
ALL_PROXY=http://127.0.0.1:7897
NO_PROXY=localhost,127.0.0.1,::1

http_proxy=http://127.0.0.1:7897
https_proxy=http://127.0.0.1:7897
all_proxy=http://127.0.0.1:7897
no_proxy=localhost,127.0.0.1,::1
```

---

## 6. 关键经验：问题不一定在 Computer Use 本身

用户之前提供过一份旧修复记录：

```text
D:\Code\Codex_Computer_Use_Windows_修复记录.txt
```

旧记录里最重要的经验是：

```text
Computer Use 插件不可用，不一定是 Computer Use 本身没有，
而是 Codex 没有正确看到 openai-bundled marketplace。
```

旧记录还指出：

1. 不要只手写 `[plugins."computer-use@openai-bundled"] enabled = true`。
2. 不要把 `.codex\.tmp\bundled-marketplaces` 当成稳定目录。
3. `sandbox = "unelevated"` 有帮助，但不是 marketplace 不可见的核心修复。
4. 要先让 Codex 看到 `openai-bundled`，再用 `codex plugin add` 走官方插件安装流程。

这次修复沿用了这个方向，但当前机器又额外遇到了：

```text
WindowsApps 文件加密
codex CLI 不在 PATH
Computer Use 运行组件 exports 不匹配
```

所以过程比旧记录更长。

---

## 7. 确认 Store 包里确实有 bundled 插件

当前 Microsoft Store 版 Codex 安装路径类似：

```text
C:\Program Files\WindowsApps\OpenAI.Codex_26.609.4994.0_x64__2p2nqsd0c76g0
```

其中 bundled marketplace 位于：

```text
C:\Program Files\WindowsApps\OpenAI.Codex_26.609.4994.0_x64__2p2nqsd0c76g0\app\resources\plugins\openai-bundled
```

检查后确认里面存在：

```text
.agents\plugins\marketplace.json
plugins\computer-use\.codex-plugin\plugin.json
plugins\browser\.codex-plugin\plugin.json
plugins\chrome\.codex-plugin\plugin.json
```

Computer Use 插件版本为：

```text
26.609.41114
```

这一步说明：

```text
Codex 包里不是没有 Computer Use 插件。
问题是插件没有被正确注册到用户的 Codex 配置和缓存里。
```

---

## 8. codex 命令不在 PATH 的问题

用户在 PowerShell 里执行最初脚本时遇到：

```text
codex : 无法将“codex”项识别为 cmdlet、函数、脚本文件或可运行程序的名称。
```

报错位置类似：

```powershell
codex plugin marketplace remove openai-bundled
```

这说明当前用户 PowerShell 里没有可直接调用的 `codex` 命令。

后来查到可用的 Codex CLI 位于 VS Code 扩展目录：

```text
C:\Users\Lenovo\.vscode\extensions\openai.chatgpt-26.609.30741-win32-x64\bin\windows-x86_64\codex.exe
```

所以后续脚本不能假设 `codex` 在 PATH 中，而是要自动搜索可运行的 `codex.exe`。

---

## 9. WindowsApps 文件加密问题

按照旧记录思路，尝试把 Store 包里的 bundled marketplace 注册为本地 marketplace。

但是直接从 WindowsApps 目录安装插件时出现错误：

```text
无法加密指定的文件。 (os error 6000)
```

进一步检查后发现：

```text
WindowsApps 里的部分文件带有应用保护或加密属性，
普通复制和插件安装流程可能会被影响。
```

也就是说：

```text
openai-bundled 源目录存在，
但直接把 WindowsApps 目录作为插件安装源仍然可能失败。
```

因此换成更稳的方案：

1. 不用普通 `Copy-Item` 复制。
2. 用 .NET 的 `ReadAllBytes` / `WriteAllBytes` 按字节读取和写出。
3. 把 `openai-bundled` marketplace 复制到普通用户目录下，摆脱 WindowsApps 的保护属性。

最终复制出来的稳定 marketplace 目录是：

```text
C:\Users\Lenovo\Documents\Codex\openai-bundled-decrypted\26.609.4994.0-20260615-120750
```

后续验证输出里可以看到：

```text
openai-bundled  C:\Users\Lenovo\Documents\Codex\openai-bundled-decrypted\26.609.4994.0-20260615-120750
```

---

## 10. 最终有效修复链路

这次完整有效链路是：

```text
复制并注册 openai-bundled marketplace
-> 安装 computer-use / browser / chrome 插件
-> 设置 js_repl = true
-> 设置 sandbox = "unelevated"
-> 修 @oai/sky exports
-> 重启 Codex Desktop
-> 新开对话测试 Computer Use
```

只修其中任何一步都不够。

---

## 11. 三份脚本及作用

本次最终形成了三份脚本。

### 11.1 `repair-codex-computer-use.ps1`

路径：

```text
C:\Users\Lenovo\Documents\Codex\2026-06-15\files-mentioned-by-the-user-codex\outputs\repair-codex-computer-use.ps1
```

解决的问题：

```text
openai-bundled marketplace 不可见
computer-use / browser / chrome 插件没有安装
WindowsApps 目录文件加密导致直接安装失败
codex 命令不在 PATH
```

用户运行命令：

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Users\Lenovo\Documents\Codex\2026-06-15\files-mentioned-by-the-user-codex\outputs\repair-codex-computer-use.ps1" -ForceCloseCodex
```

---

### 11.2 `enable-codex-js-repl.ps1`

路径：

```text
C:\Users\Lenovo\Documents\Codex\2026-06-15\files-mentioned-by-the-user-codex\outputs\enable-codex-js-repl.ps1
```

解决的问题：

```toml
[features]
js_repl = false
```

用户运行命令：

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Users\Lenovo\Documents\Codex\2026-06-15\files-mentioned-by-the-user-codex\outputs\enable-codex-js-repl.ps1" -ForceCloseCodex
```

---

### 11.3 `fix-codex-computer-use-runtime-export.ps1`

路径：

```text
C:\Users\Lenovo\Documents\Codex\2026-06-15\files-mentioned-by-the-user-codex\outputs\fix-codex-computer-use-runtime-export.ps1
```

解决的问题：

```text
@oai/sky package.json exports 缺少 computer_use_client_base.js 的导出。
导致 Computer Use 插件加载时报 package subpath not defined by exports。
```

用户运行命令：

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Users\Lenovo\Documents\Codex\2026-06-15\files-mentioned-by-the-user-codex\outputs\fix-codex-computer-use-runtime-export.ps1" -ForceCloseCodex
```

---

## 12. 主修复脚本执行过程中的中间错误

### 12.1 Codex Desktop 没有完全退出

第一次运行时脚本提示：

```text
Please fully quit Codex Desktop first, then run this script again.
```

并列出了多个进程：

```text
Codex
codex
```

原因是 Codex Desktop 仍在运行。

插件安装和配置修改时，不应该让 Codex Desktop 同时写配置。

后来使用：

```powershell
-ForceCloseCodex
```

让脚本自动关闭 Codex 相关进程。

---

### 12.2 marketplace remove 报错

脚本里原本有：

```powershell
plugin marketplace remove openai-bundled
```

但如果旧 marketplace 不存在，就会报：

```text
marketplace `openai-bundled` is not configured or installed
```

这不是核心问题，但会让脚本提前失败。

后来改成：

```text
不强制 remove
直接 add 新的本地 marketplace
```

---

### 12.3 helper 检查误报

主脚本末尾曾提示：

```text
警告: Computer Use helper was not found under C:\Users\Lenovo\.codex\plugins\cache\openai-bundled
```

后来确认这条警告不一定代表失败。

原因是新版 Computer Use 的 helper 不一定放在插件 cache 目录里，而可能放在运行组件目录，例如：

```text
C:\Users\Lenovo\AppData\Local\OpenAI\Codex\runtimes\cua_node\789504f803e82e2b\bin\node_modules\@oai\sky\bin\windows\codex-computer-use.exe
```

因此这条黄色警告不是核心错误。

---

## 13. 主修复脚本成功后的验证结果

用户运行脚本后，PowerShell 显示：

```text
Added plugin `computer-use` from marketplace `openai-bundled`.
Installed plugin root: C:\Users\Lenovo\.codex\plugins\cache\openai-bundled\computer-use\26.609.41114

Added plugin `browser` from marketplace `openai-bundled`.
Installed plugin root: C:\Users\Lenovo\.codex\plugins\cache\openai-bundled\browser\26.609.41114

Added plugin `chrome` from marketplace `openai-bundled`.
Installed plugin root: C:\Users\Lenovo\.codex\plugins\cache\openai-bundled\chrome\26.609.41114
```

验证输出里也能看到：

```text
computer-use@openai-bundled installed, enabled 26.609.41114
browser@openai-bundled       installed, enabled 26.609.41114
chrome@openai-bundled        installed, enabled 26.609.41114
```

这说明第一层修复已经成功：

```text
openai-bundled marketplace 可见
computer-use / browser / chrome 插件已经安装并启用
```

---

## 14. js_repl 仍然是 false 的问题

主修复脚本跑完后，再次检查：

```text
C:\Users\Lenovo\.codex\config.toml
```

发现关键配置仍然是：

```toml
[features]
js_repl = false
```

这可能导致 Computer Use 所需的运行入口不能正常工作。

因此又补了一份小脚本，只负责打开 `js_repl`。

目标配置是：

```toml
[features]
js_repl = true
```

并保留或修正：

```toml
[windows]
sandbox = "unelevated"
```

---

## 15. 设置页恢复后的状态

打开 Codex Desktop 后：

```text
设置 > 电脑操控
```

不再显示：

```text
Computer Use 插件不可用
```

而是出现了：

```text
任意应用
允许 Codex 控制您电脑上的应用
```

并且开关是打开状态。

还出现了：

```text
Google Chrome
浏览器扩展程序未连接
```

这一步说明第二层修复已经成功：

```text
Codex Desktop 已经识别 Computer Use 插件，并且设置 UI 已经可用。
```

需要注意：

```text
Google Chrome 的红点“浏览器扩展程序未连接”
不是 Windows Computer Use 插件加载失败的原因。
```

它只表示 Chrome 浏览器扩展没有连接。

普通 Windows 应用控制不依赖这个 Chrome 扩展。

---

## 16. 实际测试时出现插件加载错误

用户新开对话测试：

```text
帮我打开一个新的记事本并输入测试
```

Codex Desktop 先显示：

```text
连接 Windows 应用
```

然后失败，提示大意是：

```text
连接 Windows 控制时遇到一个插件加载错误。
当前插件版本和它带的运行组件不匹配。
```

Codex 最后用了一个等价的小办法：

```text
创建一个只包含“测试”的文本文件，再用记事本打开。
```

这说明问题已经从：

```text
Computer Use 插件不可用
```

推进到了：

```text
Computer Use 插件可见，但运行组件加载失败
```

---

## 17. 精确错误：package subpath not defined by exports

通过 Computer Use 插件自己的轻量连接测试，得到精确错误：

```text
Package subpath './dist/project/cua/sky_js/src/targets/windows/internal/computer_use_client_base.js' is not defined by "exports" in C:\Users\Lenovo\AppData\Local\OpenAI\Codex\runtimes\cua_node\789504f803e82e2b\bin\node_modules\@oai\sky\package.json
```

这条错误非常关键。

它说明：

1. Computer Use 插件正在导入：

```text
@oai/sky/dist/project/cua/sky_js/src/targets/windows/internal/computer_use_client_base.js
```

2. 这个导入被 Node 的 package exports 机制拦住了。
3. 当前运行组件的 `@oai/sky\package.json` 没有把这个内部路径导出。

换句话说：

```text
插件代码要用这个文件，
但 @oai/sky 的 package.json 没把这个文件开放出来。
```

---

## 18. 内部文件实际存在

检查后确认目标文件确实存在：

```text
C:\Users\Lenovo\AppData\Local\OpenAI\Codex\runtimes\cua_node\789504f803e82e2b\bin\node_modules\@oai\sky\dist\project\cua\sky_js\src\targets\windows\internal\computer_use_client_base.js
```

同时目录里还有：

```text
codex_turn_metadata.js
computer_use_client.js
computer_use_client_base.js
helper_transport.js
```

因此可以排除：

```text
文件缺失
```

真正的问题是：

```text
文件在，但 package.json 的 exports 没开放这个路径。
```

当时看到的 `@oai\sky\package.json` 关键内容是：

```json
{
  "version": "0.4.10",
  "type": "module",
  "main": "dist/project/cua/sky_js/src/index.js",
  "exports": {
    ".": "./dist/project/cua/sky_js/src/index.js"
  }
}
```

这里的 `exports` 只有：

```json
".": "./dist/project/cua/sky_js/src/index.js"
```

缺少：

```json
"./dist/project/cua/sky_js/src/targets/windows/internal/computer_use_client_base.js": "./dist/project/cua/sky_js/src/targets/windows/internal/computer_use_client_base.js"
```

---

## 19. 运行组件 exports 修复

为了解决最后的加载错误，生成了第三份脚本：

```text
fix-codex-computer-use-runtime-export.ps1
```

这个脚本做的事情很小：

1. 关闭 Codex Desktop 和相关运行进程。
2. 找到：

```text
C:\Users\Lenovo\AppData\Local\OpenAI\Codex\runtimes\cua_node
```

3. 在里面搜索：

```text
node_modules\@oai\sky\package.json
```

4. 检查目标文件是否存在：

```text
dist\project\cua\sky_js\src\targets\windows\internal\computer_use_client_base.js
```

5. 备份原始 `package.json`。
6. 给 `exports` 追加缺失路径：

```json
"./dist/project/cua/sky_js/src/targets/windows/internal/computer_use_client_base.js": "./dist/project/cua/sky_js/src/targets/windows/internal/computer_use_client_base.js"
```

7. 再次确保 `config.toml` 里的：

```toml
js_repl = true
```

---

## 20. 最终应该达到的状态

修复完成后，`C:\Users\Lenovo\.codex\config.toml` 应该至少包含：

```toml
[marketplaces.openai-bundled]
source_type = "local"
source = '\\?\C:\Users\Lenovo\Documents\Codex\openai-bundled-decrypted\26.609.4994.0-20260615-120750'

[plugins."computer-use@openai-bundled"]
enabled = true

[plugins."browser@openai-bundled"]
enabled = true

[plugins."chrome@openai-bundled"]
enabled = true

[features]
js_repl = true

[windows]
sandbox = "unelevated"
```

插件缓存应该存在：

```text
C:\Users\Lenovo\.codex\plugins\cache\openai-bundled\computer-use\26.609.41114
```

运行组件应该存在：

```text
C:\Users\Lenovo\AppData\Local\OpenAI\Codex\runtimes\cua_node\789504f803e82e2b
```

`@oai\sky\package.json` 的 exports 应该包含：

```json
{
  ".": "./dist/project/cua/sky_js/src/index.js",
  "./dist/project/cua/sky_js/src/targets/windows/internal/computer_use_client_base.js": "./dist/project/cua/sky_js/src/targets/windows/internal/computer_use_client_base.js"
}
```

Codex Desktop 设置页应该显示：

```text
电脑操控
任意应用
允许 Codex 控制您电脑上的应用
```

而不是：

```text
Computer Use 插件不可用
```

---

## 21. 验证方法

### 21.1 检查 marketplace

```powershell
codex plugin marketplace list
```

应该能看到类似：

```text
openai-bundled  C:\Users\Lenovo\Documents\Codex\openai-bundled-decrypted\26.609.4994.0-20260615-120750
```

如果 `codex` 不在 PATH 中，需要使用实际的 `codex.exe` 路径。

---

### 21.2 检查插件列表

```powershell
codex plugin list
```

应该看到类似：

```text
computer-use@openai-bundled installed, enabled 26.609.41114
browser@openai-bundled       installed, enabled 26.609.41114
chrome@openai-bundled        installed, enabled 26.609.41114
```

---

### 21.3 检查设置页

打开 Codex Desktop：

```text
Settings > Computer Use
```

或者中文界面：

```text
设置 > 电脑操控
```

应该看到：

```text
任意应用
允许 Codex 控制您电脑上的应用
```

而不是：

```text
Computer Use 插件不可用
```

---

### 21.4 实际测试

新开一个 Codex 对话，测试：

```text
帮我打开一个新的记事本并输入测试
```

最终判断标准不是设置页出现，而是实际能完成类似：

```text
打开记事本并输入测试
```

这样的 Windows 应用操作。

---

## 22. Chrome 红点不是核心问题

设置页里 `Google Chrome` 下面显示：

```text
浏览器扩展程序未连接
```

容易让人误以为 Computer Use 还坏着。

但这两件事不是同一个问题：

```text
Computer Use = 控制 Windows 应用
Chrome 扩展连接 = 让 Codex 和 Chrome 浏览器扩展联动
```

普通的 Windows 应用控制，比如打开记事本、输入文字，不依赖 Chrome 扩展连接。

所以这次最后的报错不是 Chrome 红点造成的，而是：

```text
@oai/sky 运行组件导出清单不匹配
```

---

## 23. 这次踩过的坑

### 坑 1：只看设置页不够

设置页从：

```text
插件不可用
```

变成：

```text
任意应用
```

只能说明 UI 层已经修好。

还必须实际测试：

```text
帮我打开一个新的记事本并输入测试
```

如果这一步报插件加载错误，就说明还没完全修完。

---

### 坑 2：codex 命令不一定在 PATH

PowerShell 里直接运行：

```powershell
codex plugin list
```

可能失败。

所以脚本要自动找：

```text
C:\Users\Lenovo\.vscode\extensions\openai.chatgpt-...\bin\windows-x86_64\codex.exe
```

---

### 坑 3：不设置 CODEX_HOME 可能写错用户目录

如果 CLI 在特殊环境中运行，可能写到类似：

```text
C:\Users\CodexSandboxOffline\.codex
```

而不是：

```text
C:\Users\Lenovo\.codex
```

所以脚本必须设置：

```powershell
$env:CODEX_HOME = "$env:USERPROFILE\.codex"
```

---

### 坑 4：WindowsApps 里的文件有保护属性

普通复制或直接安装可能遇到：

```text
无法加密指定的文件。 (os error 6000)
```

稳定做法是：

```text
按字节复制到普通目录
再从普通目录注册 marketplace
```

---

### 坑 5：helper 不在插件 cache 里不一定是错

脚本最初查找：

```text
C:\Users\Lenovo\.codex\plugins\cache\openai-bundled
```

没有找到 `codex-computer-use.exe`，报了黄色警告。

后来确认真正 helper 更可能在：

```text
C:\Users\Lenovo\AppData\Local\OpenAI\Codex\runtimes\cua_node\...\bin\node_modules\@oai\sky\bin\windows\codex-computer-use.exe
```

所以这条警告不是判断成功失败的关键。

---

### 坑 6：js_repl 必须真的是 true

插件安装成功后，如果还有：

```toml
js_repl = false
```

Computer Use 仍然可能不能工作。

---

### 坑 7：插件和运行组件还可能 exports 不匹配

即使插件 UI 出现了，仍然可能报：

```text
Package subpath ... is not defined by "exports"
```

这时需要修：

```text
@oai\sky\package.json
```

里的 `exports`。

---

## 24. Store 自动更新后再次失效怎么办

Microsoft Store 更新 Codex 后，可能出现：

1. Store 包路径变了。
2. `openai-bundled-decrypted` 指向旧版本。
3. 插件缓存版本变了。
4. `cua_node` 运行组件 hash 变了。
5. `@oai/sky` 的 `package.json` 被更新覆盖。

如果以后又失效，建议按这个顺序排查。

### 24.1 先看设置页状态

打开：

```text
设置 > 电脑操控
```

判断是：

```text
Computer Use 插件不可用
```

还是：

```text
任意应用
```

---

### 24.2 如果显示“插件不可用”

优先重跑：

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Users\Lenovo\Documents\Codex\2026-06-15\files-mentioned-by-the-user-codex\outputs\repair-codex-computer-use.ps1" -ForceCloseCodex
```

---

### 24.3 如果设置页正常，但实际使用时报插件加载错误

重跑：

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Users\Lenovo\Documents\Codex\2026-06-15\files-mentioned-by-the-user-codex\outputs\fix-codex-computer-use-runtime-export.ps1" -ForceCloseCodex
```

---

### 24.4 如果看到 js_repl = false

重跑：

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Users\Lenovo\Documents\Codex\2026-06-15\files-mentioned-by-the-user-codex\outputs\enable-codex-js-repl.ps1" -ForceCloseCodex
```

---

### 24.5 每次修复后都要重新测试

每次跑完脚本后：

1. 重新打开 Codex Desktop；
2. 新开一个对话；
3. 测试：

```text
帮我打开一个新的记事本并输入测试
```

---

## 25. 给本地智能体的执行提示

如果把这篇文档发给 Codex、Claude 或其他本地智能体，建议这样说：

```text
请读取这份 Markdown 文档。

先理解问题背景和失败路径，再按“最终有效修复链路”执行。

执行前必须：
1. 完全退出 Codex Desktop；
2. 备份 C:\Users\Lenovo\.codex\config.toml；
3. 确认当前 Codex Store 包版本；
4. 自动寻找可用的 codex.exe；
5. 设置 CODEX_HOME 为 C:\Users\Lenovo\.codex。

执行时注意：
1. 不要假设 codex 命令在 PATH 中；
2. 不要直接从 WindowsApps 普通复制插件目录；
3. 优先按字节复制 openai-bundled 到普通用户目录；
4. 不要把 .codex\.tmp 当成稳定目录；
5. 修改 config.toml 时使用 UTF-8；
6. 修改任何 package.json 前必须备份；
7. 每一步执行后输出验证结果。

执行后请验证：
1. codex plugin marketplace list；
2. codex plugin list；
3. Settings > Computer Use；
4. 新开对话测试“打开记事本并输入测试”。
```

---

## 26. 本次最终结论

这次问题不是单一故障，而是三个故障叠在一起。

### 第一层故障

```text
Codex Desktop 没有正确暴露 openai-bundled marketplace。
```

导致：

```text
Computer Use 插件不可用。
```

修复方式：

```text
把 Store 包里的 openai-bundled 按字节复制到普通目录，
再注册成本地 marketplace，
并安装 computer-use / browser / chrome 插件。
```

---

### 第二层故障

```text
config.toml 里 js_repl 仍然是 false。
```

导致：

```text
插件虽然安装了，但运行入口没有真正打开。
```

修复方式：

```text
把 js_repl 改成 true。
```

---

### 第三层故障

```text
@oai/sky 的 package.json exports 缺少 Computer Use 插件需要的内部入口。
```

导致：

```text
设置页已经正常，但实际连接 Windows 控制时报插件加载错误。
```

修复方式：

```text
给 @oai/sky\package.json 的 exports 追加 computer_use_client_base.js 的导出。
```

---

## 27. 一句话总结

这次 Computer Use 修复的本质是：

```text
先让 Codex 重新看到 openai-bundled，
再安装并启用 computer-use，
再打开 js_repl，
最后补齐 @oai/sky 运行组件缺失的 exports。
```

完整有效链路是：

```text
注册 marketplace
-> 安装 computer-use/browser/chrome
-> js_repl = true
-> sandbox = "unelevated"
-> 修 @oai/sky exports
-> 重启 Codex Desktop
-> 新开对话测试
```

测试通过的标准不是设置页出现，而是实际能完成类似：

```text
打开记事本并输入测试
```

这样的 Windows 应用操作。

---

# 附录 A：repair-codex-computer-use.ps1

```powershell
param(
  [switch]$ForceCloseCodex
)

$ErrorActionPreference = "Stop"

$codexHome = Join-Path $env:USERPROFILE ".codex"
$env:CODEX_HOME = $codexHome
$cfg = Join-Path $codexHome "config.toml"

if (!(Test-Path -LiteralPath $cfg)) {
  throw "Codex config not found: $cfg"
}

$running = Get-Process -ErrorAction SilentlyContinue |
  Where-Object { $_.ProcessName -match '^(Codex|codex)$' }
if ($running) {
  if (!$ForceCloseCodex) {
    Write-Host "Please fully quit Codex Desktop first, then run this script again."
    Write-Host "Or rerun this script with -ForceCloseCodex to close Codex automatically."
    $running | Select-Object ProcessName, Id, Path | Format-Table -AutoSize
    exit 2
  }

  Write-Host "Closing Codex Desktop processes..."
  $running | Stop-Process -Force
  Start-Sleep -Seconds 3
}

$backup = "$cfg.before-openai-bundled-register-$(Get-Date -Format yyyyMMdd-HHmmss)"
Copy-Item -LiteralPath $cfg -Destination $backup
Write-Host "Backed up config to: $backup"

$pkg = Get-AppxPackage OpenAI.Codex | Sort-Object Version -Descending | Select-Object -First 1
if ($pkg) {
  $packageRoot = $pkg.InstallLocation
} else {
  $cmd = Get-Command codex -ErrorAction Stop
  $packageRoot = Split-Path -Parent (Split-Path -Parent $cmd.Source)
}

$codexCandidates = @()
$pathCodex = Get-Command codex -ErrorAction SilentlyContinue
if ($pathCodex) {
  $codexCandidates += $pathCodex.Source
}
$aliasCodex = Join-Path $env:LOCALAPPDATA "Microsoft\WindowsApps\codex.exe"
if (Test-Path -LiteralPath $aliasCodex) {
  $codexCandidates += $aliasCodex
}
$vscodeCodex = Get-ChildItem -LiteralPath (Join-Path $env:USERPROFILE ".vscode\extensions") -Recurse -Filter "codex.exe" -ErrorAction SilentlyContinue |
  Where-Object { $_.FullName -match 'openai\.chatgpt-' } |
  Sort-Object LastWriteTime -Descending |
  Select-Object -First 1
if ($vscodeCodex) {
  $codexCandidates += $vscodeCodex.FullName
}
$storeCodex = Join-Path $packageRoot "app\resources\codex.exe"
if (Test-Path -LiteralPath $storeCodex) {
  $codexCandidates += $storeCodex
}

$codexExe = $null
foreach ($candidate in ($codexCandidates | Select-Object -Unique)) {
  try {
    $help = & $candidate plugin --help 2>$null
    if ($LASTEXITCODE -eq 0 -or $help) {
      $codexExe = $candidate
      break
    }
  } catch {
  }
}
if (!$codexExe) {
  throw "Could not find a runnable codex.exe. Install/open the Codex VS Code extension or enable the Codex app execution alias, then retry."
}
Write-Host "Using Codex CLI: $codexExe"

$bundled = Join-Path $packageRoot "app\resources\plugins\openai-bundled"
if (!(Test-Path -LiteralPath (Join-Path $bundled ".agents\plugins\marketplace.json"))) {
  throw "openai-bundled marketplace.json not found: $bundled"
}

$versionLabel = if ($pkg) { [string]$pkg.Version } else { Split-Path -Leaf $packageRoot }
$stableRoot = Join-Path $env:USERPROFILE "Documents\Codex\openai-bundled-decrypted"
$stable = Join-Path $stableRoot "$versionLabel-$(Get-Date -Format yyyyMMdd-HHmmss)"
New-Item -ItemType Directory -Force -Path $stable | Out-Null

Write-Host "Copying bundled marketplace without WindowsApps encryption..."
$sourceRoot = [System.IO.Path]::GetFullPath($bundled)
$files = Get-ChildItem -LiteralPath $sourceRoot -Recurse -File -Force
foreach ($file in $files) {
  $relative = $file.FullName.Substring($sourceRoot.Length).TrimStart('\')
  $target = Join-Path $stable $relative
  $targetDir = Split-Path -Parent $target
  if (!(Test-Path -LiteralPath $targetDir)) {
    New-Item -ItemType Directory -Force -Path $targetDir | Out-Null
  }
  [byte[]]$bytes = [System.IO.File]::ReadAllBytes($file.FullName)
  [System.IO.File]::WriteAllBytes($target, $bytes)
}

if (!(Test-Path -LiteralPath (Join-Path $stable ".agents\plugins\marketplace.json"))) {
  throw "Stable marketplace copy is incomplete: $stable"
}
if (!(Test-Path -LiteralPath (Join-Path $stable "plugins\computer-use\.codex-plugin\plugin.json"))) {
  throw "Stable computer-use plugin copy is incomplete: $stable"
}

Write-Host "Registering openai-bundled marketplace from: $stable"
& $codexExe plugin marketplace add $stable

Write-Host "Installing bundled plugins..."
& $codexExe plugin add computer-use@openai-bundled
& $codexExe plugin add browser@openai-bundled
& $codexExe plugin add chrome@openai-bundled

$utf8NoBom = New-Object System.Text.UTF8Encoding($false)
$text = [System.IO.File]::ReadAllText($cfg, $utf8NoBom)
if ($text -match '(?m)^js_repl\s*=') {
  $text = [regex]::Replace($text, '(?m)^js_repl\s*=\s*(true|false)\s*$', 'js_repl = true')
} elseif ($text -match '(?m)^\[features\]\s*$') {
  $text = $text -replace '(?m)^\[features\]\s*$', "[features]`r`njs_repl = true"
} else {
  $text += "`r`n[features]`r`njs_repl = true`r`n"
}
$text = $text -replace '(?m)^sandbox\s*=\s*"elevated"\s*$', 'sandbox = "unelevated"'
[System.IO.File]::WriteAllText($cfg, $text, $utf8NoBom)

Write-Host ""
Write-Host "Verification:"
& $codexExe plugin marketplace list
& $codexExe plugin list | Select-String -Pattern 'openai-bundled|computer-use|browser|chrome'

$helper = Get-ChildItem -LiteralPath (Join-Path $codexHome "plugins\cache\openai-bundled") -Recurse -Filter "codex-computer-use.exe" -ErrorAction SilentlyContinue |
  Select-Object -First 1
if ($helper) {
  Write-Host "Computer Use helper found: $($helper.FullName)"
} else {
  Write-Warning "Computer Use helper was not found under $codexHome\plugins\cache\openai-bundled"
}

Write-Host ""
Write-Host "Done. Reopen Codex Desktop, then check Settings > Computer Use."
```

---

# 附录 B：enable-codex-js-repl.ps1

```powershell
param(
  [switch]$ForceCloseCodex
)

$ErrorActionPreference = "Stop"

$codexHome = Join-Path $env:USERPROFILE ".codex"
$cfg = Join-Path $codexHome "config.toml"

if (!(Test-Path -LiteralPath $cfg)) {
  throw "Codex config not found: $cfg"
}

$running = Get-Process -ErrorAction SilentlyContinue |
  Where-Object { $_.ProcessName -match '^(Codex|codex)$' }
if ($running) {
  if (!$ForceCloseCodex) {
    Write-Host "Please fully quit Codex Desktop first, then run this script again."
    Write-Host "Or rerun this script with -ForceCloseCodex to close Codex automatically."
    $running | Select-Object ProcessName, Id, Path | Format-Table -AutoSize
    exit 2
  }

  Write-Host "Closing Codex Desktop processes..."
  $running | Stop-Process -Force
  Start-Sleep -Seconds 3
}

$backup = "$cfg.before-enable-js-repl-$(Get-Date -Format yyyyMMdd-HHmmss)"
Copy-Item -LiteralPath $cfg -Destination $backup
Write-Host "Backed up config to: $backup"

$utf8NoBom = New-Object System.Text.UTF8Encoding($false)
$text = [System.IO.File]::ReadAllText($cfg, $utf8NoBom)

if ($text -match '(?m)^js_repl\s*=') {
  $text = [regex]::Replace($text, '(?m)^js_repl\s*=\s*(true|false)\s*$', 'js_repl = true')
} elseif ($text -match '(?m)^\[features\]\s*$') {
  $text = [regex]::Replace($text, '(?m)^\[features\]\s*$', "[features]`r`njs_repl = true", 1)
} else {
  $text += "`r`n[features]`r`njs_repl = true`r`n"
}

$text = [regex]::Replace($text, '(?m)^sandbox\s*=\s*"elevated"\s*$', 'sandbox = "unelevated"')

[System.IO.File]::WriteAllText($cfg, $text, $utf8NoBom)

Write-Host ""
Write-Host "Done. js_repl is now enabled. Reopen Codex Desktop and check Settings > Computer Use."
```

---

# 附录 C：fix-codex-computer-use-runtime-export.ps1

```powershell
param(
  [switch]$ForceCloseCodex
)

$ErrorActionPreference = "Stop"

$running = Get-Process -ErrorAction SilentlyContinue |
  Where-Object { $_.ProcessName -match '^(Codex|codex|node_repl)$' }
if ($running) {
  if (!$ForceCloseCodex) {
    Write-Host "Please fully quit Codex Desktop first, then run this script again."
    Write-Host "Or rerun this script with -ForceCloseCodex to close Codex automatically."
    $running | Select-Object ProcessName, Id, Path | Format-Table -AutoSize
    exit 2
  }

  Write-Host "Closing Codex Desktop processes..."
  $running | Stop-Process -Force
  Start-Sleep -Seconds 3
}

$runtimeRoot = Join-Path $env:LOCALAPPDATA "OpenAI\Codex\runtimes\cua_node"
if (!(Test-Path -LiteralPath $runtimeRoot)) {
  throw "Codex Computer Use runtime root not found: $runtimeRoot"
}

$subpath = "./dist/project/cua/sky_js/src/targets/windows/internal/computer_use_client_base.js"
$packageJsons = Get-ChildItem -LiteralPath $runtimeRoot -Recurse -Filter "package.json" -ErrorAction SilentlyContinue |
  Where-Object { $_.FullName -like "*\node_modules\@oai\sky\package.json" }

if (!$packageJsons) {
  throw "Could not find @oai/sky package.json under: $runtimeRoot"
}

foreach ($packageJson in $packageJsons) {
  $skyRoot = Split-Path -Parent $packageJson.FullName
  $targetFile = Join-Path $skyRoot ($subpath.TrimStart("./") -replace "/", "\")
  if (!(Test-Path -LiteralPath $targetFile)) {
    Write-Warning "Skipping $($packageJson.FullName): target file missing."
    continue
  }

  $backup = "$($packageJson.FullName).before-computer-use-export-$(Get-Date -Format yyyyMMdd-HHmmss)"
  Copy-Item -LiteralPath $packageJson.FullName -Destination $backup
  Write-Host "Backed up: $backup"

  $jsonText = [System.IO.File]::ReadAllText($packageJson.FullName)
  $json = $jsonText | ConvertFrom-Json

  if ($null -eq $json.exports) {
    $json | Add-Member -MemberType NoteProperty -Name "exports" -Value ([pscustomobject]@{})
  }

  $existingNames = @($json.exports.PSObject.Properties.Name)
  if ($existingNames -notcontains $subpath) {
    $json.exports | Add-Member -MemberType NoteProperty -Name $subpath -Value $subpath
    Write-Host "Added missing export to: $($packageJson.FullName)"
  } else {
    Write-Host "Export already present: $($packageJson.FullName)"
  }

  $updated = $json | ConvertTo-Json -Depth 64
  $utf8NoBom = New-Object System.Text.UTF8Encoding($false)
  [System.IO.File]::WriteAllText($packageJson.FullName, $updated + [Environment]::NewLine, $utf8NoBom)
}

$cfg = Join-Path $env:USERPROFILE ".codex\config.toml"
if (Test-Path -LiteralPath $cfg) {
  $cfgBackup = "$cfg.before-runtime-export-fix-$(Get-Date -Format yyyyMMdd-HHmmss)"
  Copy-Item -LiteralPath $cfg -Destination $cfgBackup
  Write-Host "Backed up config: $cfgBackup"

  $utf8NoBom = New-Object System.Text.UTF8Encoding($false)
  $text = [System.IO.File]::ReadAllText($cfg, $utf8NoBom)
  if ($text -match '(?m)^js_repl\s*=') {
    $text = [regex]::Replace($text, '(?m)^js_repl\s*=\s*(true|false)\s*$', 'js_repl = true')
  } elseif ($text -match '(?m)^\[features\]\s*$') {
    $text = [regex]::Replace($text, '(?m)^\[features\]\s*$', "[features]`r`njs_repl = true", 1)
  } else {
    $text += "`r`n[features]`r`njs_repl = true`r`n"
  }
  [System.IO.File]::WriteAllText($cfg, $text, $utf8NoBom)
}

Write-Host ""
Write-Host "Done. Reopen Codex Desktop, start a new chat, and test Computer Use again."
```
