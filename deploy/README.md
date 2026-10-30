# 服务器部署

正式入口为 <https://shouyulove.cn/flyinghands/>，在以手予爱主站首页与作品集的「核心创意」中展示，设计者为王宁静。

| 项目 | 位置 |
| --- | --- |
| 主机 | `shouyulove-aliyun` → `101.37.209.227` |
| 代码 | `/opt/flyinghands/releases/<版本>/web` |
| 当前代码 | `/opt/flyinghands/current` |
| 独立运行时 | `/opt/flyinghands/node/bin/node`（24.22.0） |
| 服务 | `flyinghands.service` |
| 监听 | `127.0.0.1:8766` |
| 数据库 | `/var/lib/flyinghands/materials.sqlite` |
| Nginx | `/etc/nginx/snippets/flyinghands.conf` |
| 首发备份 | `/var/backups/flyinghands/20261020-first-release/` |

Nginx 去除 `/flyinghands/` 前缀后转发给 Node.js。网页资源、模板下载和 API 使用相对路径，同时兼容本地根路径。保留原项目的公开共建功能；数据由独立系统用户持有，与代码发布目录分开。

## 更新

先运行 `npm --prefix web test`，检查电脑和手机页面、分类搜索、抽题、导出及素材维护。提交推送部署 fork 后，只打包 `web/server.mjs`、`web/package.json`、`web/lib/*.mjs` 和 `web/public/*`。运行包不包含原始课件、Markdown、测试数据库或 Git。

在 `/opt/flyinghands/releases/` 创建新版本，逐文件验证上传哈希。在私有备份目录使用 SQLite backup API 备份运行数据库，不能直接复制正在写入的 SQLite 主文件。原数据库路径保持不变，切换 `current` 后仅重启 `flyinghands.service`。

检查本机 `/api/health`、正式 `/flyinghands/` 和 `/flyinghands/api/materials`，确认原有素材仍在。若失败，将 `current` 切回旧版本并重启本服务；不要用历史数据库覆盖上线后的用户修改。

上游题库变化不会自动应用到已有数据库。题库同步必须对照完整上游题库、最后实际同步的题库基线和当前线上记录，不能只比较最近两次代码提交。基线保存在 `/var/lib/flyinghands/upstream-library-baseline.json`，含上游题库与对应线上记录；代码部署成功不代表题库已同步。

新增项先去重预览；上游改写或删除的旧条目，只有确认线上记录相对基线未被成员修改时才同步。线上独立新增、编辑、经典标记及主动删除结果均保留，有冲突时保留线上版本并记录差异。先在数据库备份副本验证合并及失败回滚，再以事务应用差异，不覆盖数据库文件或重新初始化。发布后验证上游题库覆盖情况，并按 ID 逐字段核验需保留的线上记录，最后更新题库基线。

更改 Nginx 时，持 `/run/lock/nginx-deploy.lock` 完成备份、修改、`nginx -t`、平滑重载及失败回退。普通代码更新无需改动或重载 Nginx。

## 2026-10-30 上游更新

同步上游 `f89ffeb`，初始化题库为 170 条。首次发布只补入“七步洗手法”，遗漏了此前仅部署代码而未同步的整批题库调整。同日已按首发题库基线与完整上游题库补齐：新增 21 条、改写 2 条、移除上游已删除且线上未修改的 10 条旧题。正式站现为上游 170 条加站内独立新增 1 条，共 171 条；站内新增内容及经典标记保留。

此次数据更新在事务内完成，未更换数据库文件。备份、差异计划、合并副本及回滚测试位于服务器私有目录 `/var/backups/flyinghands/20261030-full-library-f89ffeb/`；题库基线已保存，后续以该基线判断数据同步范围。

## 删除验证

2026-10-22 同步上游 `45af477`，用户确认启用姓名和管理密码验证。服务通过 `ADMIN_AUTH_FILE=/var/lib/flyinghands/admin.json` 读取独立配置；未配置时删除返回 503，其他操作正常。密码文件不纳入 Git 或静态目录。线上现有素材保留，不重新导入上游种子题库。

## 图标

沿用原项目的手掌与纸飞机意象，使用主站现有灰绿描边、米色手掌、灰蓝飞机、豆沙折面和浅绿袖口。可编辑母版在 `web/public/favicon.svg`，主站副本在 `project-logos/20261020-flyinghands/`。使用圆角描边，已检查透明背景和手机尺寸。
