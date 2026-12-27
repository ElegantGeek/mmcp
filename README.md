# mmcp
> 手机 MT 管理器 MCP（mt_* 工具）执行规范 skill：连上就用、用得对、产物落回手机本地

## 功能
- 接入判定与链路探活：initialize 200 才算接通
- 连接配置落盘复用：连上后把 MCP 地址与 token 存入 MMCP 专属配置 ~/.config/mmcp/conn.json（0600），下次直连
- Android 应用/APK 反编译准备：识别到反编译需求 → 先连 MCP 取当前 MCP 操作目录（不硬编码）→ 提取目标安装包放进该目录 → 打开反编译分析
- 文件访问策略与目标确认、能力边界选路（小改走 MCP 打包 / 大改外部编译写回 / 纯文件读写 ZIP 加解密）
- 写前确认、产物回写手机本地、选路避坑与参数分页规则

## 技术栈 / 目录
- 技术栈：Markdown、Agent Skill、MCP (JSON-RPC 2025-03-26)
- 关键目录：`SKILL.md`、`cli/mmcp`

## 构建与运行
```bash
# 安装依赖
把 SKILL.md 放到用户 skill 根 .user_skills/mmcp/SKILL.md

# 构建
无构建步骤（纯 Markdown 单文件 skill）

# 运行
由 Agent 按触发词自动加载；命中后按其流程调用手机 MT 管理器 MCP

# 测试 / 校验
egs-lint SKILL.md（egs-lint / EGS V4.1.1 机械检查硬项全 PASS）
```

## 使用
在对话中让 Agent 用手机 MT 管理器 MCP 操作手机文件或 APK（如“用 MT MCP 看一下这个 APK 的签名”“帮我把这个 smali 改了重新打包”“帮我反编译这个安卓 App”）；跨会话复用时直接读 ~/.config/mmcp/conn.json 连接。反编译 / 逆向 / 改 APK 类请求由 eglink 统一调度接入（E → M），本 skill 触发词不含反编译系列。

## CLI（`cli/mmcp`）

薄 CLI，只做程序化动作（探活 / 工具缓存 / schema 查询 / 搜索），选路、改 APK、写前确认仍归 skill（AI）。
Python 3 单文件、仅标准库；安装：`install -m 755 cli/mmcp ~/.local/bin/mmcp`。

```bash
mmcp probe [--json] [--url URL --token TOKEN]   # initialize 探活；exit 0 ok / 1 无配置 / 2 token 失效 / 3 超时拒连；200 后把地址+token 写入 ~/.config/mmcp/conn.json（0600）
mmcp tools [--refresh] [--json]                 # 拉取/读 tools/list 缓存（~/.config/mmcp/tools-cache.json），只输出工具名
mmcp schema <tool-name> [--json]                # 只输出该工具 JSON schema；找不到 exit 1
mmcp search <keyword> [--json]                  # 在缓存工具名+描述里子串搜索，只输出命中工具名
mmcp call <tool> '<json>'                       # （可选）薄 tools/call，参数原样透传
```

## 版本与发布
- 当前版本：3.7.0
- 产物 / 下载：GitHub Releases：https://github.com/ElegantGeek/mmcp/releases
