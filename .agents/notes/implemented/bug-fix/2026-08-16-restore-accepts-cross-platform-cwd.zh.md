# Agent Note: 恢复的 session header 接受任一平台格式的绝对 cwd

Status: implemented

[English](2026-08-16-restore-accepts-cross-platform-cwd.md) | 中文

## 问题

`validateSessionHeader` 此前要求 header 的 `cwd` 必须通过 `node:path` 按平台选择的 `isAbsolute` 校验。该函数根据*正在校验的*进程的 `process.platform` 解析为 `path.win32.isAbsolute` 或 `path.posix.isAbsolute`,而不是根据*写入该 header 时*所在的平台。`validateRestoredSessionHeader` 在每次加载已持久化的 session 时都会执行同一检查,于是一个在 Windows 上创建、`cwd` 存为 `"C:\\Users\\bob\\project"` 的 session,一旦 `$DSH_HOME` 被 POSIX 主机读取(同步的家目录、WSL 读取 Windows 创建的存储、容器挂载 Windows 卷)就会以"session header cwd must be an absolute path"报错而无法恢复。反方向恰好能正常工作:`win32.isAbsolute('/foo')` 同样接受以 `/` 开头的 POSIX 路径。

## 决策

`validateSessionHeader` 对 `cwd` 的检查改为:只要 `path.posix.isAbsolute` 或 `path.win32.isAbsolute` 任一认为其是绝对路径即可通过,而不再使用单一的、按平台选择的 `isAbsolute`。恢复持久化数据时校验的是"在某个受支持的平台上是绝对路径",而不是"在当前这个平台上是绝对路径";`cwd` 只在创建时按创建主机自身的约定写入一次,之后从不被当作需要解析的路径使用,因此在这里接受另一平台的形式不会削弱该字段之后任何用途的保证。

## 考虑过的替代方案

**保留按平台选择的 `isAbsolute`,改为在读取时归一化 `cwd`。** 把 Windows 形式的 `cwd` 改写成可与 POSIX 比较的形式(或反之)需要猜测一个并不存在的盘符到挂载点的映射;header 里的 `cwd` 是诊断性元数据,不是加载器会解析的路径,因此没有可归一化的目标。

**只在创建时按 `process.platform` 校验,恢复时完全跳过该检查。** 会失去"恢复的 header 里 cwd 是一个合理的绝对路径"这一保证,不仅是跨平台的情况,也包括真实的数据损坏(比如被截断或 JSON 损坏的 `cwd`)。

## 后果

在 Windows 和 POSIX 主机之间迁移或共享的 session 存储,无论 session 由哪个主机创建都能正常恢复。唯一保留下来的限制和之前一致:一个在两种平台约定下都不是绝对路径的 `cwd`(或相对路径)仍会被拒绝——这正是该检查本来的目的。
