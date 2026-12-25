# 从这里接手自动化看板

[打开看板](https://leeryan9988.github.io/creator-desk-2027/) · [进度](PROGRESS.md) · [开发约定](AGENTS.md) · [路线图](ROADMAP.md) · [数据说明](DATABASE.md) · [变更记录](CHANGELOG.md)

## 给 Muse 或下一位开发者

1. 先读本页和开发约定。核对 main 上的 index.html 与进度文件标注的基线。若有新提交，先看差异。网站只有一个 HTML 文件，包含样式与 JavaScript，无需安装项目依赖。
2. 在独立目录复制或下载代码。若有 Python 3，可在该目录执行 `python -m http.server 8080 --bind 127.0.0.1`。浏览器打开 `http://127.0.0.1:8080/`，任务入口为 `http://127.0.0.1:8080/?muse=1`。本地使用演示数据，云端请求必须模拟。
3. 入口索引如下表。先定位相关函数，选择一个小任务，给出预览及可核对的差异。没有仓库写权限时，交付补丁或新文件即可。不要索取用户密码。

| 功能 | index.html 中的定位词 |
|---|---|
| 侧栏、卡片、账号切换 | render、platformNav、stat、choose、moveCard |
| 内容与任务编辑 | editor、binding、followAccount、instruction |
| 登录、刷新、冲突 | cloudMenu、poll27、syncSave、apply27、restore27、remembered27 |
| 首次使用指引 | guide27、localCount27 |
| 迁移 | checked、planMerge、previewImport |
| Muse 授权与交付 | agentPanel、grant27、worker27 |

## Muse ⇄ Codex 接力

用户会在 Muse 和 Codex 之间来回切换，持续优化本看板。交接不靠聊天记忆，靠仓库本身：

- **唯一真相是 main 最新提交。** zip、旧聊天、各自的记忆都只是参考。`PROGRESS.md` 必须写明网页基线提交号；只要改了 `index.html`，同一次提交里就同步更新基线号和 `CHANGELOG.md`。文档与代码冲突时以代码为准，并顺手修正文档。
- **开工三件事：** 看 main 最新提交号和最近几条提交信息，确认没有自己不知道的新改动，本地副本落后或有未提交改动时先停下来说明、不直接覆盖；读本页、`AGENTS.md`、`PROGRESS.md`、`ROADMAP.md`，涉及数据再读 `DATABASE.md`；一次只领一个小任务，先说清改哪个文件、怎么验收，再动手。
- **收工四件事，缺一不算交接：** 更新 `PROGRESS.md`（新基线提交号、已完成、尚未验证）；更新 `CHANGELOG.md`（一行说清这次改了什么）；规则、数据契约或入口变了，同步更新本页、`AGENTS.md` 或 `DATABASE.md`；汇报改动文件、测试结果（区分模拟测试、数据库测试和真实操作）、未验证项与回退办法。
- **同一时间只让一边改 main，另一边只读审查。** `index.html` 是单文件，两边同时改必冲突；要并行就开独立分支走合并，不强推、不重写历史。main 是 GitHub Pages 发布源，提交即上线。
- 谁改谁先自测，另一边接手时复核差异。不把“接口可用”写成“真实账号已接入”，不把模拟测试写成端到端通过。

切换时用户可把下面这段发给接手的一方，只需填本次任务：

> 请接手我的自动化看板项目「刘聪要在2027赚100万」。仓库：https://github.com/leeryan9988/creator-desk-2027 。先读 HANDOFF.md、AGENTS.md、PROGRESS.md、ROADMAP.md，核对 main 最新提交号与 PROGRESS.md 标注的基线是否一致，不一致先看差异并修正文档。保持原有 UI 风格，坚持免费、免维护，不要擅自删除或覆盖已有内容。一次只做一个小任务；收工时更新 PROGRESS.md（基线号、已完成、未验证）和 CHANGELOG.md，并汇报改动文件、测试结果、未验证项与回退办法。本次任务：<写任务>

## 下一开发任务

定时计划入口为 planForm、scheduleText、planCard。plans 与 tasks 分离，计划保存后需在 Muse 粘贴发送，手动标记不代表运行状态。下一步先验证生产环境 plans 往返及 Muse 回复，再单独设计长期回传。旧版网页会忽略 plans，切换版本前保留备份。

单账号自动领取测试已交付。下一步验证新版「启动任务」能否完成一条真实待审稿。先检查该别名队列，点击后在对应的 Muse 账号粘贴发送，核对任务编号、归属与交付次数。入口按队列领取，不能指定编号，若不匹配应退回。代码入口为 taskDesk、launchTask、worker27。真实登录由用户本人完成。随后再验证旧码撤销及多账号并行。

## 交付前自测

- 在同平台建两个测试账号，各选不同 Muse。切换、排序、刷新、归档恢复后核对归属。换绑不改变历史任务。
- 测试重复点击、重复导入、断网、两台设备版本冲突。检查暂未保存内容是否可备份。
- 模拟两个 Muse 同时领取、交叉提交、过期退回、重复交付。每份成品只能进入所属账号的待审核区一次。
- 检查 390 像素手机和桌面布局。区分模拟测试、数据库测试和真实操作。回退时先说明回退文件及影响，不覆盖用户记录。

开发权限与内容任务权限独立。任务入口仅用于交付内容，不能用来提交源码。
