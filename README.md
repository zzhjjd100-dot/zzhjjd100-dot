# 我是黄仁勋真爱粉

做同人网页小游戏和精简 MCP 插件。

## 游戏

### 黄仁勋 vs 美国国会议员 · 国会听证会格斗

美漫风 1v1 同人网页小游戏：三局两胜、每回合 60 秒，拳 / 踢 / 防 / 跳 / 必杀，键盘和手机触控都能玩。

**在线试玩：** https://zzhjjd100-dot.github.io/little-fun/  
**仓库：** https://github.com/zzhjjd100-dot/little-fun

![对打截图](https://raw.githubusercontent.com/zzhjjd100-dot/little-fun/main/games/congress-fight/screenshots/02-fight-hit.jpg)

同人恶搞 · 非官方 · 纯属虚构 · 非商业

## MCP 插件

合集：[mcp-plugins](https://github.com/zzhjjd100-dot/mcp-plugins)（全部只用 Python 标准库、零第三方依赖）

- [agent-memory-lite](https://github.com/zzhjjd100-dot/mcp-plugins/tree/main/agent-memory-lite) — 极简时间化长期记忆 MCP 服务：本地 SQLite，过期 / 替代 / 软删除，中文友好词法召回。
- [spanpaw-lite](https://github.com/zzhjjd100-dot/mcp-plugins/tree/main/spanpaw-lite) — 只读本地文件 MCP 服务：路径围栏、分段读取、搜索与结构概要，支持 text / docx / xlsx / pptx / zip。
- [signal-brief-lite](https://github.com/zzhjjd100-dot/mcp-plugins/tree/main/signal-brief-lite) — 个人信息早报 MCP 服务：抓取 RSS 2.0 / Atom，去重入库并生成 Markdown 早报。
- [plancraft-lite](https://github.com/zzhjjd100-dot/mcp-plugins/tree/main/plancraft-lite) — 本地任务与排期 MCP 服务：项目、任务依赖 DAG、就绪任务、启发式 Markdown 排期。
- [caldav-lite](https://github.com/zzhjjd100-dot/mcp-plugins/tree/main/caldav-lite) — 只读 CalDAV / 本地 ICS 日历与任务 MCP 服务：事件查询（简单 RRULE 展开）与 VTODO。
- [garmin-lite](https://github.com/zzhjjd100-dot/mcp-plugins/tree/main/garmin-lite) — 只读本地 Garmin 健康数据 MCP 服务：睡眠、HRV、静息心率、步数、活动查询与汇总。
