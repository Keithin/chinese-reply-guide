# 参考项目及原许可

本项目重新撰写了中文表达指令和示例。以下链接指向编写时核对的版本，便于区分各项目的思路和实际提供的工具。

| 参考项目 | 借鉴的做法 | 原项目另有的内容 |
| --- | --- | --- |
| [chinese-natural-reply](https://github.com/molang163/chinese-natural-reply/tree/ce7d6c6a3cd28f33aea2f1f68be84a6ae45696fd) | 以多轮对话为主，先回答当下的问题，省略无关报备，只在需要时说明限制 | 可选脚本默认在全局 AGENTS.md 中追加、更新或移除自己标记的规则，另有聊天段落及插件。原规则还涉及何时停下和追问次数。 |
| [clear-writing](https://github.com/SgtBaixiao/clear-writing/tree/08d554241d1b2847758a08ba2cd993938518b16b) | 根据谁来读、读后要做什么来选择信息顺序和文体 | 独立技能、文体参考和字面检查脚本，支持按条件报告格式问题。 |
| [write-like-human](https://github.com/Nicander93/write-like-human/tree/1fdbafb81b4701345a7f1b487e0bc4d14781f2b9) | 补足省略的动作和条件，保留准确的书面语，遇到反例先看上下文 | 有反馈修订说明。仓库内的 AGENTS.md 要求一般终端命令加上 `rtk` 前缀，调试时例外。这是该仓库的约定，不会随写作规则自动写进用户的全局指令。 |
| [anti-defensive-writing-zh](https://github.com/Devilyuu/anti-defensive-writing-zh/tree/1b0e2025cb42186767db903231db536be1e32405) | 删掉无用的自我辩解，保留影响判断的限定、承诺和真实语气 | 有文体参考、候选问题扫描和改稿前后数字等信息的比对脚本。 |

这里只借鉴表达方法。项目中没有上述安装脚本、插件、命令约定或自动检查程序。

## 上游许可声明

下列版权声明和共同的许可条款仅说明上游材料的许可。

```text
MIT License

Copyright (c) 2026 molang163
Copyright (c) 2026 SgtBaixiao
Copyright (c) 2026 write-like-human-zh contributors
Copyright (c) 2026 Devilyuu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
