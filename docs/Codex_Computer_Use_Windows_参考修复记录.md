如果你也遇到 Windows 版 Codex 里 Computer Use 插件不可用，最省事的做法不是自己一行行照抄命令，而是把下面这份修复记录保存成一个本地文件，例如：

```text
Codex_Computer_Use_Windows_修复记录.txt
```

然后告诉你的本地智能体：

```text
请读取这个文件，先理解问题背景和失败路径，再按“最终成功方案”执行。执行前备份配置文件，执行后验证 codex plugin list、Settings > Computer Use，以及 Computer Use 是否能实际启动。
```

这样做的好处是：这类问题牵涉 WindowsApps、Codex 插件 marketplace、PowerShell 编码、Codex 配置文件和重启验证，人工照着网页一步步操作很容易漏步骤；让智能体读完整记录后操作，反而更稳。

下面是我这次完整修复记录。你可以直接复制给智能体。

---

【修复记录开始】

## 一、问题现象

Windows Microsoft Store 版 Codex Desktop 中，Computer Use 显示不可用。

具体表现：

1. Codex 设置页里能看到 Computer Use 相关页面，但插件不可用。

2. 运行 codex plugin list 时，看不到 computer-use@openai-bundled。

3. 浏览器相关 bundled 插件也可能异常，例如 browser@openai-bundled、chrome@openai-bundled 不完整。

4. 手动在 config.toml 中添加 plugins."computer-use@openai-bundled" enabled = true 不生效。

5. 清理 .codex 里的旧缓存后，Codex 仍然不能稳定发现 bundled marketplace。

测试环境：

```text
Windows 11 Pro

Codex Desktop，Microsoft Store 安装

Codex 包路径类似：

C:\Program Files\WindowsApps\OpenAI.Codex_26.602.4764.0_x64__2p2nqsd0c76g0
```

## 二、一开始的错误判断

最初我以为可能是下面这些原因：

1. 账号权限没有开。

2. Computer Use 还在灰度。

3. Windows 版本不支持。

4. 提示词没有正确写 @Computer。

5. 本地 config.toml 里少了一个 enabled=true。

后来证明，这些都不是核心。

真正的问题是：

Codex 没有正确看到 openai-bundled 这个 marketplace，所以 Computer Use 插件根本没有进入可安装、可启用状态。

## 三、Claude 和我尝试过但失败的路径

### 失败路径 1：清理旧缓存

尝试清理或重命名：

```text
%USERPROFILE%\.codex\plugins\cache\openai-bundled

%USERPROFILE%\.codex\.tmp\bundled-marketplaces\openai-bundled
```

结果：

没有解决。因为问题不是单纯缓存陈旧，而是 Codex 启动时没能正确生成或注册 openai-bundled marketplace。

### 失败路径 2：直接手动复制 bundled marketplace

尝试从：

```text
C:\Program Files\WindowsApps\OpenAI.Codex_...\app\resources\plugins\openai-bundled
```

复制到：

```text
%USERPROFILE%\.codex\.tmp\bundled-marketplaces\openai-bundled
```

甚至尝试用 .NET 的 ReadAllBytes / WriteAllBytes 绕过普通复制失败。

结果：

文件可以复制出来，但 Codex Desktop 启动时会删除或重建 .tmp\bundled-marketplaces，手动放进去的文件不可靠。

### 失败路径 3：只改 sandbox

尝试：

```toml
sandbox = "unelevated"
```

结果：

这个设置有价值，但不是根因修复。它可能解决 Windows sandbox 或 node_repl 启动失败的问题，但如果 openai-bundled marketplace 不可见，Computer Use 插件仍然不可用。

### 失败路径 4：只手动添加插件 enabled 条目

尝试在 config.toml 里添加：

```toml
[plugins."computer-use@openai-bundled"]

enabled = true
```

结果：

不生效。因为 marketplace 不可见时，Codex 会忽略这些插件条目。

### 失败路径 5：尝试非官方 app.asar patch

看过 crazymsn/codex-plugin 这类非官方补丁，思路是修改 app.asar 或绕过 UI 门控。

结果：

对当前 Codex 版本不适配，而且 Microsoft Store 的 WindowsApps 目录受保护，不适合作为常规方案。

## 四、真正成功的思路

关键转折点是：

不要帮 Codex 完成“复制 bundled marketplace”这件事。

因为失败点很可能就在复制流程本身。

正确做法是：

直接把 Microsoft Store 包里的 openai-bundled 目录注册成 Codex 的本地 marketplace，然后让 codex plugin add 走官方插件安装流程。

也就是说，不要复制，不要 patch，不要手写插件条目。

直接注册源头。

## 五、最终成功方案

请用普通用户 PowerShell 执行，不要用管理员模式。

执行前请完全退出 Codex Desktop，并备份配置文件。

【PowerShell 脚本开始】

```powershell
$ErrorActionPreference = "Stop"



$cfg = "$env:USERPROFILE\.codex\config.toml"

Copy-Item -LiteralPath $cfg -Destination "$cfg.before-openai-bundled-register-$(Get-Date -Format yyyyMMdd-HHmmss)"



$pkg = Get-AppxPackage OpenAI.Codex | Sort-Object Version -Descending | Select-Object -First 1

if (!$pkg) { throw "OpenAI.Codex package not found" }



$bundled = Join-Path $pkg.InstallLocation "app\resources\plugins\openai-bundled"

if (!(Test-Path (Join-Path $bundled ".agents\plugins\marketplace.json"))) {

throw "openai-bundled marketplace.json not found: $bundled"

}



codex plugin marketplace add $bundled

codex plugin add computer-use@openai-bundled

codex plugin add browser@openai-bundled

codex plugin add chrome@openai-bundled



$text = Get-Content -LiteralPath $cfg -Encoding UTF8 -Raw

if ($text -match '(?m)^js_repl\s*=') {

$text = $text -replace '(?m)^js_repl\s*=\s*false\s*$', 'js_repl = true'

} else {

$text = $text -replace '(?m)^\[features\]\s*$', "[features]`r`njs_repl = true"

}



$text = $text -replace '(?m)^sandbox\s*=\s*"elevated"\s*$', 'sandbox = "unelevated"'

Set-Content -LiteralPath $cfg -Encoding UTF8 -Value $text



codex plugin marketplace list

codex plugin list | Select-String -Pattern 'openai-bundled|computer-use|browser|chrome'
```

【PowerShell 脚本结束】

执行后，完全退出并重新打开 Codex Desktop。

## 六、成功后的验证结果

成功后，codex plugin list 应该能看到类似结果：

```text
computer-use@openai-bundled installed, enabled

browser@openai-bundled installed, enabled

chrome@openai-bundled installed, enabled
```

还可以检查这个文件是否存在：

```text
%USERPROFILE%\.codex\plugins\cache\openai-bundled\computer-use\<version>\node_modules\@oai\sky\bin\windows\codex-computer-use.exe
```

最后在 Codex Desktop 里检查：

```text
Settings > Computer Use
```

如果页面不再显示插件不可用，再开一个新线程测试 Computer Use。

## 七、为什么这个方案有效

这次问题的关键不是 Computer Use 插件不存在。

Microsoft Store 包里其实有 openai-bundled marketplace，也有 computer-use 条目。

失败点在于：

Codex Desktop 启动时会尝试把 WindowsApps 目录里的 bundled marketplace staging 到用户目录：

```text
C:\Program Files\WindowsApps\OpenAI.Codex_...\app\resources\plugins\openai-bundled
```

复制到：

```text
%USERPROFILE%\.codex\.tmp\bundled-marketplaces
```

但 WindowsApps 目录有特殊权限和加密保护，普通复制流程可能失败。复制失败后，Codex 就看不到 openai-bundled marketplace，于是 Browser、Chrome、Computer Use 这些 bundled 插件都不可用。

最终成功方案绕开了这个失败点：

不是复制 WindowsApps 里的文件；

而是把 WindowsApps 里的 openai-bundled 目录直接注册为 marketplace source；

再让 Codex CLI 从这个 source 安装插件到用户缓存。

这就是为什么手动复制失败，但 codex plugin marketplace add 成功。

## 八、给智能体执行时的注意事项

1. 执行前必须备份：

```text
%USERPROFILE%\.codex\config.toml
```

2. 不要直接整文件重写 config.toml，尤其是在中文 Windows 上。

Windows PowerShell 5.1 很容易把 UTF-8 中文路径写坏。建议智能体使用明确的 UTF-8 读写，或者使用精确 patch。

3. 不要把 .tmp 当成稳定目录。

.codex.tmp\bundled-marketplaces 可能被 Codex Desktop 启动时重建，不适合作为手动维护目标。

4. Store 更新后可能要重跑。

Microsoft Store 更新 Codex 后，OpenAI.Codex_版本号 这段路径会变。如果以后 Computer Use 又失效，重新执行脚本，让 marketplace 指向新的安装目录。

5. sandbox = "unelevated" 不是万能修复。

它对 Windows sandbox / node_repl 启动类错误可能有帮助，但 Computer Use 插件不可见的核心修复是：

```text
codex plugin marketplace add $bundled

codex plugin add computer-use@openai-bundled
```

## 九、最终结论

这次问题不是 Computer Use 本身坏了，也不是 Codex 包里没有插件，而是 Windows Store 版 Codex 没有正确暴露 openai-bundled marketplace。

最终有效路径：

1. 找到 Store 包内的 openai-bundled marketplace。

2. 用 codex plugin marketplace add 注册它。

3. 用 codex plugin add computer-use@openai-bundled 安装 Computer Use。

4. 确保 js_repl = true。

5. 必要时保留 sandbox = "unelevated"。

6. 重启 Codex Desktop。

7. 验证 Settings > Computer Use 和实际 @Computer 使用。

【修复记录结束】

这份记录最适合的用法，不是你自己对着网页慢慢敲。

更推荐的做法是：

把它保存为本地 txt 或 md 文件，让你的 Codex、Claude 或其他本地智能体读取；让它先检查你的 Codex 安装路径、config.toml、plugin list 和 marketplace list，再决定是否执行。

因为这类本地环境问题，真正难的不是那几行命令，而是判断“应该绕过哪条失败路径”。

这次最重要的经验就是：

不要执着于修复 Codex Desktop 自动复制 marketplace 的失败流程。

换个方向，直接注册 marketplace source，问题就绕过去了。
