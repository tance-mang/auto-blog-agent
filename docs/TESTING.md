# 测试与手动验证

自动化测试通过 `python -m unittest discover -s tests -v` 执行。手动验证单独记录，便于区分仓库代码的测试和外部环境的可行性验证。

## 2026-11-06（Asia/Shanghai） · Codex 桌面端读取 ChatGPT 聊天

| 项目 | 记录 |
| --- | --- |
| 类型 | 手动可行性验证 |
| 环境 | Windows 上已登录的 Codex 桌面端 |
| 被测对象 | 桌面端聊天工具，本次没有运行仓库代码或绑定被测提交 |
| 操作 | 通过 `list_threads` 指定 `source=chatgpt`、`mode=history`，选取一个结果，再用 `read_thread` 读取一轮 |
| 实测结果 | 列表返回 ChatGPT 聊天条目，读取工具返回一轮消息。两个调用均未返回错误 |
| 待验证 | Skill 集成、自动筛选闲聊、合并代码证据、生成草稿和 GitHub Actions 运行 |

公开复盘见[博客文章](https://tance-mang.github.io/2026/11/07/chatgpt-to-codex/)。公开记录只保留验证方法和结果。

## 博客与仓库同步

每次发布与本项目有关的博客，都同步检查项目仓库。已实现的代码和用户可见变化进入对应文件与变更日志，实际跑过的测试和手动验证写入本页。纯设计文章对应的功能仍按规划记录，状态标记为待实现或待验证。完成后分别核对两个仓库的提交。

## 2026-11-15 · 博客站点发布检查

在 Windows 上用博客仓库脚本 `node tools/gen-feeds.mjs` 和 `node tools/check_site.mjs` 检查本次文章发布。两条命令均成功，站点检查覆盖 31 个 HTML 页面、12 篇文章和 10 个项目，RSS 有 12 项，站点地图有 29 个地址。本次文章由编辑脚本提交，验证范围是站点结构与索引。

[博客提交](https://github.com/tance-mang/tance-mang.github.io/commit/4b16ce946ad647c9f9f0480a6c75819ef043dfaf)
