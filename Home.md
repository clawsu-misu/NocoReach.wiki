# NocoReach

NocoReach 是一个基于 NocoBase 3 应用模板的增长运营应用。它把网站、搜索、社区和竞品等数据收进同一套业务表，按项目保存分析规则，再把值得做的动作交给 Agent 执行，并在改动上线后对比搜索与访问数字。

本文依据检出分支 `main`、提交 `7a75d8c` 的源码。该检出的 `origin` 是 `https://github.com/clawsu-misu/NocoReach`。`README.zh-CN.md` 里的 clone 地址写成 `https://github.com/nocobase/nocoreach.git`，与这次检出的 `origin` 不一致。行为描述以源码为准，不把 README 里的数量或计划写成已经实现的事实。

下列页面只记录当前源码里能对上的行为。没有对应实现的章节没有单列。本文没有启动应用，也没有跑测试。

## 阅读

- [[架构]]：进程、目录、插件和 HTTP 入口。
- [[本地运行]]：`package.json` scripts、默认监听地址、生产入口和 Docker 镜像里写明的变量。
- [[数据流]]：从数据源到每日分析、任务、审核和效果对比。
- [[数据与存储]]：业务 collection、快照和密钥存放位置。
- [[配置]]：`config.yml`、环境变量，以及项目内设置。
- [[已知限制]]：源码里写明的边界。

## 范围

应用包名是 `nocoreach`，版本字段是 `1.0.0-beta.85`，许可证是 `Apache-2.0`，要求 Node.js `>=24.0.0`，包管理器字段是 `pnpm@11.7.0`（`package.json`）。模板种类是 `app`，模板包是 `@nocobase/app-template-default`，CLI 的 bin 名是 `nocoreach`，环境变量前缀字段是 `NOCOREACH`（`package.json` 的 `nocobase` 段）。

服务端依赖 `@nocobase/app-server` `5.0.0-beta.1`。业务代码主要在 `server/nocoreach/`，由 `server/providers/nocoreach.ts` 接到 NocoBase 3 的运行时上。客户端页面路由在 `client/nocoreach-routes.ts`。
