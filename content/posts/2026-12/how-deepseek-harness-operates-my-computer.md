---
title: "让 AI 操作我的电脑发了条消息，都发生了什么？"
date: 2026-12-18
draft: false
tags: ["DeepSeek Harness", "Computer Use", "AI Agent", "桌面自动化"]
categories: ["技术"]
keywords: ["DeepSeek Harness", "Computer Use", "CUA", "UI Automation", "桌面自动化"]
description: "让 DeepSeek Harness 用钉钉和 QQ 自动发消息，电脑上究竟发生了什么？本文从这次实测出发，拆解 AI 如何通过 UI Automation 控件树、窗口截图和窗口级输入操作电脑，如何遵循最小打扰原则逐步验证结果，也记录了桌面自动化的能力边界与隐私注意事项。"
summary: "两次桌面自动化的实测复盘：看 DeepSeek Harness 如何观察、定位、执行并验证每一步操作。"
---

事情的起因是 12 月 14 日晚上 DeepSeek 的那篇更新日志：V4.1 Flash 迭代到了 V4.1-Flash-1214，除了一串基准数字，日志还着重提到自动化电脑操作得到强化（和电脑操作关系最密切的 OSWorld 从 74.9 涨到 83.3）。最显眼的一句是“着重强化了模型自主使用电脑执行长程复杂任务的 CUA（Computer Use Agent）能力”。

> 注意：如果使用 DeepSeek Harness（要求升级到 0.3.0-rc2）

我电脑上正好装着 DSH，刚好更新一下试试。这算是有点冒险的事，直接让它操作我的电脑，之前的使用都是在安全权限沙箱内进行的，最多的也就是使用 AI 自动化操作 egolite 浏览器；所以我还是保守一点，简单尝鲜：让它替我打开钉钉，给同事管嵩发一句“嵩哥你真帅！”。后来意犹未尽，又让它用 QQ 给我的好友发了句“打招呼”，并且再把桌面上一个叫“订阅.txt”的文件压成 zip 发送过去。

两次都成功了。但比起结果，我更好奇的是另一件事：它到底是怎么操作我的电脑的？看了什么？点了哪里？有没有背着我干什么？

翻翻对话，一把抓过顷刻炼化。

于是我又花了几轮对话让它把全过程交代清楚，还顺着它给的线索去翻了 DSH 的源码。这篇文章就是整理出来的“审问记录”。

## 意料之外，情理之中：它没有调任何“内部接口”

很多人（包括我）的第一反应是：它是不是调用了钉钉或 QQ 的私有 API？或者在后台偷偷构造了网络请求？

都不是。它做的事情，本质上和一个坐在你电脑前的人一样：**看屏幕 → 找到该操作的地方 → 写文字或者点击按键 → 回看效果**。只不过它的“眼睛”和“手”用的是 Windows 提供的两套接口，而不是摄像头和真实的鼠标。

> 如果是 Mac 系统的小伙伴，就自己去炼化吧

DeepSeek 官方文档对这套能力（Computer Use）的描述是：模型根据窗口中显示的内容决定点击、输入或滚动，**客户端在本机执行操作，再把结果返回给模型**，模型据此决定下一步。

## 它的两只“眼睛”

DSH 观察一个窗口有两条通道，而且是互相印证着用的。

第一条是 **UI Automation 控件树**。这是 Windows 的辅助功能接口，本来是给读屏软件用的（初衷是无障碍）。调用之后，窗口里的按钮、文本框、列表都会以结构化的方式返回：每个控件叫什么、当前值是什么、支持哪些操作（比如 Invoke 相当于点一下，Value 可以直接读写内容）。

> 想到写前端的日子，怀念我的 DOM 树

钉钉的界面在这套接口下几乎是“裸奔”的。它读到了当前会话标题是“xx嵩”，读到了消息输入框是一个内容为空的 Edit 控件，甚至读到了输入框下面那行小字“Enter/Alt+S 发送，Ctrl+Enter 换行”——所以后面用回车键发送，是界面上明确写了的，不是蒙的。

第二条是 **窗口截图**。这个很好理解，就是给指定窗口拍张照，交给视觉模型看。

截图的作用是和控件树互相对照，避免只凭文字信息误判。

为什么要两只眼睛？因为不是每个应用都好好实现了无障碍支持。这个就要说到后面的另一次尝试了……

轮到 QQ 的时候就翻车了：主窗口的控件树读出来只有几个没有任何语义的 “Other” 节点——QQ 主界面基本是自绘的，控件树里什么都看不出来。

> 借用黑神话冯骥的评价：“惨绝人寰”

于是它换了策略：完全靠截图观察，点击时用相对坐标（窗口宽高的千分比）来定位。窗口实际大小是 1920×1008，返回的预览图会缩到 1750×919，坐标由 CUA 负责换算。

> 后面是让 AI 做的会话复盘，文末附加相关技术链接

## 钉钉全过程复盘

整个流程拆开看，其实非常“刻板”，甚至可以说有点强迫症：

1. `cua.getCapabilities()`：先确认这台机器的环境——Windows、辅助功能读取和截图可用、桌面没有锁屏。相当于动手之前，先确认“读屏、观察、写入、按键”这几条通道确实是通的。
2. `cua.listApps()`：在运行中的应用列表里找到钉钉（`C:XXXXXX\DingDing\main\current\DingTalk.exe`），然后拿到它唯一的顶层窗口，窗口 ID 132694，1920×1008。后续所有读取和操作都绑定这个明确的窗口，不碰其他应用。
3. 把控件树和截图各读了一遍，确认当前会话确实是管嵩、输入框是空的。
4. `win.setValue(输入框的控件ID, "嵩哥你真帅！")`：注意，这里不是逐字模拟打字，也不是走剪贴板粘贴，而是直接通过控件的 Value 接口把文字写进去。
5. **写完之后没有马上发送**，而是又读了一遍控件树、又截了一次图，确认输入框里确实是那句话、当前会话没跑偏、焦点在输入框上——这时候消息还只是草稿，没有变成聊天气泡。
6. `win.pressKey("Enter")`：发送。
7. 等了 1.2 秒，再次观察：输入框清空并恢复了占位提示，右侧出现一条自己账号发出的蓝色气泡“嵩哥你真帅！”，左侧会话的最近消息预览也更新了，气泡下方显示“未读”。到这一步，它才回报说“已发送，目前显示未读”。

我特意追问了第 5 步和第 7 步存在的意义。回答是：工具返回的“已派发”只代表指令递到了窗口，**不代表业务动作真的完成了**，所以每个关键动作之后都要重新观察。这个“观察 → 定位 → 执行 → 再观察”的循环，是整个流程的骨架。

还有一个前情值得交代：任务里提到“钉钉”时，它先去查了官方插件目录。钉钉连接器是有的，但处于未安装、未启用状态——它没有擅自安装插件，而是直接用我已经登录、正在运行的钉钉桌面程序。我后来专门追问过这个决策依据，结论是没有哪条规范写着“连接器不可用就用桌面程序兜底”，这是它基于“CUA 已经能触达窗口”做的执行判断。这个区分很细，但我觉得值得记录。

## QQ 那次更有意思，因为它失败了一下

QQ 的过程大体类似，但有几个细节值得单独写。

**细节一：它先“登录”了，但没有密码。** 拿到 QQ 应用对象时，弹出来的不是主窗口，而是一个登录窗——账号“禾明”已经记住，“自动登录”已经勾选。它先试着用窗口级点击点了“登录”按钮，工具返回“已派发”，但画面没变化；改用窗口级回车键，登录窗消失，主窗口出现。

> 实际上我的 QQ 账号是登录好的，说明还有进步空间

**细节二：发文件时第一下没点中。** 发文件需要点消息工具栏上的文件夹图标，它第一次点空了——前面说过，QQ 是自绘界面，没有控件可以 Invoke，只能按截图估算坐标，估错了。它的补救办法很朴实：把截图文件用 Pillow 裁出工具栏那一块、放大，看清楚图标的准确位置，再点第二次，中了。这个过程很像人眯着眼睛凑近屏幕找图标。

**细节三：标准对话框是另一个世界。** 文件选择窗口弹出来后，画风突变——那是 Windows 标准的 Common Item Dialog，控件树完整得感人：地址栏、“文件名(N):”输入框、“确认”按钮全都规规整整。于是后面完全不靠坐标盲点：用 `setValue` 把 zip 的完整路径写进文件名框，再对“确认”按钮调用 `invoke()` 触发它的默认动作。

发送前 QQ 还弹了一层确认：“发送给 Flipped，订阅.zip，174.0 B，发送(1)”。这个界面把文件和收件人又摆了一遍，等于多了一次免费的核对。点完发送，截图里出现文件气泡“订阅.zip 174.00 B 已发送”，左侧会话预览同步更新——收工。

至于那个 zip 文件本身，跟窗口操作无关，就是老老实实的 PowerShell：`Compress-Archive` 打包，然后用 `ZipFile.OpenRead` 把包里的文件流读出来算 SHA-256，再和桌面原文件的 `Get-FileHash` 结果比对，两个值完全一致才拿去发。顺带一提，58 字节的 txt 压完变成了 174 字节——zip 的文件头开销比正文还大，压缩了个寂寞，但流程上确实一步没少。

## 发现一些比较有意思的事情

过程中我还发现了一个好玩的事情。它做事有一套很明显的约束：全程优先用后台窗口消息，没有抢过我的鼠标键盘，没有把窗口切到前台，能用控件自身的动作就不用坐标点击。

我追问这些规矩是谁定的，它交代：不是模型自己想守规矩，而是规矩写在系统提示里。顺着这个线索，我摸到了 DSH 源码里的 `packages/computer-use/cua/src/guidance.ts`。文件开头注释写得很直白：“Shared model instructions for native application and window operations”——给模型的共享应用操作指令。里面的 `COMMON_GUIDANCE` 第一句就是 “Use cua to observe and operate native applications”，核心原则是这句：

> **Use the least disruptive action that can complete the task. Start in the background.**

用能达到目标、打扰最小的方式，并且从后台开始。这份指引把操作的打扰程度分了四级：

1. 系统级输入（真的动鼠标键盘，可能打断正在用电脑的你）；
2. 把窗口激活到前台（抢走焦点）；
3. 后台恢复最小化的窗口（改变桌面布局，但不抢焦点）；
4. 纯后台操作（什么都不打扰）。

> 最开始源于调用 official-plugins 时，发现有钉钉连接器，但是我没有安装。DSH 第一时间选择尝试其他办法，而不是弹窗问我是否要更新。

原则是能用第 4 级就不用第 3 级，能用 `invoke` 就不用坐标点击。我这次钉钉操作基本全程在第 4 级：文字是通过控件的 Value 接口写入的，回车是通过 Windows 的窗口消息机制（PostMessage）直接发给钉钉窗口的，我的鼠标指针从头到尾没动过。事实上在 QQ 那次，它试过一次系统级输入（SendInput 那条路），被 `FOREGROUND_REQUIRED` 拒绝了——也就此作罢，没有绕过去硬来。

这段指引的注入路径也挺清晰：`dsh-cua` 包定义通用规范 → `dsh-cua-windows` 拼上 Windows 专属说明 → 注册成名为 `computer-use:dsh-cua` 的提示片段 → 插进 Agent 的系统提示。另外提一句，这些文件在本地是打包进 Electron 的 app.asar 归档里的，我一开始照着路径在资源管理器里找，自然是找不到——得用支持 asar 的读取方式，或者直接去 GitHub 仓库看源码。

## 一些不算完美、但值得知道的点

- **截图是整个窗口。** 它确认钉钉会话时截的图，把左侧其他会话的预览也拍进去了；QQ 那张同理，其他联系人和群聊的预览都在画面里。操作上它没碰那些会话，但如果你对隐私敏感，这一点要心里有数。
- **“已发送”只是客户端的状态。** 钉钉显示“未读”只能说明对方没读；QQ 显示“已发送”也不能证明对方下载了文件。它能验证的是界面上的状态，不是屏幕对面那个人。
- **窗口级模拟输入有边界。** Windows 上这种基于 PostMessage 的后台输入对 UWP 应用不管用，对 WPF/WinUI 这类框架的指针消息也有限制；Chromium 系的应用基本没问题。
- **它依赖界面上的文字做判断，也会一丝不苟地犯错。** “发给谁”这个判断完全依赖当前窗口标题。如果你会话开错了人，它大概会非常认真负责地把消息发给错的人。所以让它代发消息之前，最好自己先确认当前会话没开错。

## 写在最后

起因是更新日志，折腾完上述的流程，我大概知道了那句“强化 CUA 能力”落到地面上具体是什么样子。——读屏、截图、写入、按键、再验证，点错了就放大图片再看一次。但这些笨办法组合起来，再套上一套明确的“最小打扰”约束，就变成了一个相当可靠的桌面自动化回路：观察 → 定位 → 执行 → 验证，循环到任务完成为止。

对我来说，真正有意思的反而不是“它能发消息”，而是事后它能把每一步都交代得清清楚楚——单这一点，就比很多人类实习生强了。

## 总结

AI 简直——惨绝人寰。

## 参考链接

- [DeepSeek API 文档：Change Log（2026-12-14，V4.1-Flash-1214）](https://api-docs.deepseek.com/zh-cn/updates/)
- [DeepSeek 官方新闻：V4.1 Flash 进阶更新——自主执行，一步到位](https://api-docs.deepseek.com/zh-cn/news/news261214/)
- [DeepSeek 官方文档：自动电脑操作（Computer Use）](https://api-docs.deepseek.com/zh-cn/guides/computer_use/)
- [DSH 源码：packages/computer-use/cua/src/guidance.ts（CUA 操作规范原文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/computer-use/cua/src/guidance.ts)
- [Microsoft Learn：UI Automation Overview](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-uiautomationoverview)
- [Microsoft Learn：UI Automation Control Patterns Overview](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-controlpatternsoverview)
- [Microsoft Learn：PostMessage 函数](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-postmessagew)
- [Microsoft Learn：SendInput 函数](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput)
- [Microsoft Learn：Common Item Dialog（文件选择对话框）](https://learn.microsoft.com/en-us/windows/win32/shell/common-file-dialog)
- [Microsoft Learn：Compress-Archive](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.archive/compress-archive?view=powershell-7.4)
- [Microsoft Learn：ZipFile.OpenRead](https://learn.microsoft.com/en-us/dotnet/api/system.io.compression.zipfile.openread?view=net-9.0)
- [Microsoft Learn：Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-7.4)
- [Microsoft Learn：SHA256 Class](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.sha256?view=net-9.0)
- [Pillow 文档：Image 模块](https://pillow.readthedocs.io/en/stable/reference/Image.html)
