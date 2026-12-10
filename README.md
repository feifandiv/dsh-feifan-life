# 非凡人生 · DSH 个人版 0.3.0

[![npm](https://img.shields.io/npm/v/@fanfan4589/dsh-feifan-life)](https://www.npmjs.com/package/@fanfan4589/dsh-feifan-life) [![license](https://img.shields.io/npm/l/@fanfan4589/dsh-feifan-life)](./LICENSE)


迁移基准是 `/Users/feifan/FEIFAN/.obsidian/plugins/command-center` 中正在使用的个人版。对应源码为 `/Users/feifan/FEIFAN/01-项目/07obsidian/非凡人生插件`，安装版 main.js 与该源码目录的 build/main.js 已核对一致。

保留总览、任务、规划、财务、清单、习惯、灵感、复盘八个模块，以及湖畔森林／雾山暮色／雪山星空背景、搜索、弹窗、导入导出和任务镜像功能。源文件比对结果见 `_docs/source-parity.json`：52 个原版源码文件中的 45 个逐字节一致，原 CSS 快照保留，DSH 的样式覆盖集中在 `shim/port.css`。

> **定位｜克制的小功能补丁。** 只做这一件事，不改 DSH 主体：不替换内置槽位与布局、不改内核行为、不碰其他插件的数据。升级 DSH 一般无需跟着改；关掉或卸载即回到官方状态。

## 0.2.3 下拉控件修复

- 清理旧模块的伪元素箭头，下拉按钮只保留一个 SVG 箭头，按钮两侧留白统一。
- 展开菜单根据最长选项和触发按钮宽度计算，最小 144px；选项保持完整单行。超出屏幕宽度的极长选项可在菜单内部横向滚动。
- 清单筛选和排序按钮自适应内容宽度，避免默认排序文字被省略。
- 实际打开任务、财务、输入清单、物资清单的 29 个筛选／表单下拉控件，在 1372px 浅色、1024px 深色、390px 深色共检查 87 次；验证文字完整、单箭头、屏幕边界、搜索、键盘和关闭清理。

## 0.2.2 侧栏入口

「非凡人生」使用 DSH 原生 `sidebar.panellist` 功能导航，排在自动化任务之后、更多之前。按钮、高亮和折叠图标由 DSH 渲染；底部旧入口已移除。客户端刷新即可生效。

## 0.2.1 界面调整

- 使用 DSH 原生 `main` 面板，侧边栏展开、收起、调宽均由宿主管理，插件不再覆盖整个窗口。
- 删除插件内的天气、月历、本月概览左列，停止天气请求与定时刷新；背景图与正文从主面板左侧开始。
- 直接引用 `dsh-skins` 所使用的 `--dsw-*` 颜色和圆角变量，卡片、按钮、输入框、菜单和弹窗跟随 DSH 当前皮肤。Paper／Ink 以及浅色／深色即时同步。
- 外观由 DSH 设置 → 通用中的「皮肤」「外观」统一控制；原数据中的独立主题偏好保留但不再决定 DSH 外观。

## 位置与数据

- 插件：`/Users/feifan/FEIFAN/08-系统/08DSH插件/dsh-feifan-life`
- 数据根目录：`/Users/feifan/FEIFAN/08-系统/09非凡人生数据`
- 主数据：`data.json`
- 备份：`backups/daily`、`backups/before-write`，异常文件保存在备份目录的 `故障文件` 子目录。
- 复盘：`05-复盘迭代/03人生复盘`，路径相对于新的数据根目录。
- 任务 Markdown 镜像：`02-任务看板`，路径相对于新的数据根目录。

主数据沿用首次复制的完整 JSON；另外复制了 314 个现有 Markdown 文件（复盘与任务镜像）。迁移清单见 `_docs/markdown-migration.json`。DSH 的读写、备份与后续镜像同步都在新数据根目录中进行；Obsidian 的原数据保持独立，两个应用不会自动互相同步。

## 打开

插件已登记到 DSH desktop profile，以 `link:` 指向本目录。完全退出并重新打开 DSH 后，在左侧栏上方「自动化任务」下方点击「非凡人生」。右下角的关闭按钮回到 DSH；刷新按钮先完成排队保存，再重新读取本地数据。

修改 `index.js`、`host/` 或原生窗口程序后，完整退出并重开 DSH，确保后台模块缓存也更新；禁用再启用可能只重建插件上下文。首次安装或修改 `cordis.patch.yml` 后同样重启 DSH；只有客户端修改时重新加载 DSH 页面即可。

## 构建与验收

在插件目录执行：

```sh
npm ci
npm run typecheck
npm test
npm run build
npm run test:browser
```

浏览器验收使用本机 Google Chrome，在系统临时目录中复制正式数据后操作，完成即删除测试副本。测试不向正式数据新增验收任务或账目。截图与结果在 `_docs/qa/`。

已覆盖：原生主面板与侧栏交互、四种皮肤／明暗组合及弹窗主题、八模块加载、任务表单与优先级选择、Esc 关闭及焦点恢复、镜像连续同步、保存后完整刷新恢复、主文件损坏后的备份恢复、浅色／深色以及 1024／390 宽度的页面与弹窗。浏览器测试结果不等同于 DSH 本体截图；实际宿主接入状态另记在 `_docs/验收报告.md`。

## 移植差异

1. `models/root.ts`：存储常量指向 DSH 数据目录，由宿主接口映射实际磁盘路径。
2. `store.ts`：取消向 Obsidian 兼容副本写入；读取失败不会被误判为空库。
3. `views/dashboard.ts`：背景直接内嵌原图，复盘使用异步文件接口，打开目录通过宿主执行；保留原页面结构。
4. `kanban/sync.ts`：同名任务或已有手写笔记发生文件名冲突时，以任务 ID 区分文件，防止覆盖，并支持再次同步。

5. `views/base.ts`：去掉内部左列和独立主题选择，保留八个业务页签。
6. `design-system/theme.ts`：页面与弹窗的明暗模式跟随 DSH。

7. `design-system/select.ts`：菜单尺寸按内容、触发按钮和屏幕边界计算。

`shim/` 提供 Obsidian DOM、弹窗、菜单、工作区、主题和文件 API 的 DSH 适配。宿主接口使用 DSH 的登录鉴权；写入路由使用支持 POST 的 handler，不使用只能处理 GET/HEAD 的 resource 路由。

## 协作记录

2026-11-09，用户确认已暂停 DSH 及相关子任务，由 Codex 接手实现。修改前完整快照保存在同级 `_docs/codex-feifan-life-audit-20261109/before-codex-20261109-010945.tar.gz`。后续如恢复两个代理同时开发，先约定各自文件范围。
