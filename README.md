# mmcp
> 手机 MT 管理器 MCP（mt_* 工具）执行规范 skill：连上就用、用得对、产物落回手机本地

## 功能
- 接入判定与链路探活：initialize 200 才算接通
- 连接配置落盘复用：连上后把 MCP 地址与 token 存入 MMCP 专属配置 ~/.config/mmcp/conn.json（0600），下次直连
- 文件访问策略与目标确认、能力边界选路（小改走 MCP 打包 / 大改外部编译写回 / 纯文件读写 ZIP 加解密）
- 写前确认、产物回写手机本地、选路避坑与参数分页规则

## 技术栈 / 目录
- 技术栈：Markdown、Agent Skill、MCP (JSON-RPC 2025-03-26)
- 关键目录：SKILL.md

## 构建与运行
```bash
# 安装依赖
把 SKILL.md 放到用户 skill 根 .user_skills/mmcp/SKILL.md

# 构建
无构建步骤（纯 Markdown 单文件 skill）

# 运行
由 Agent 按触发词自动加载；命中后按其流程调用手机 MT 管理器 MCP

# 测试 / 校验
egs-lint SKILL.md（EGS V3.7.2 机械检查硬项全 PASS）
```

## 使用
在对话中让 Agent 用手机 MT 管理器 MCP 操作手机文件或 APK（如“用 MT MCP 看一下这个 APK 的签名”“帮我把这个 smali 改了重新打包”）；跨会话复用时直接读 ~/.config/mmcp/conn.json 连接。

## 版本与发布
- 当前版本：3.3.0
- 产物 / 下载：GitHub Releases：https://github.com/ElegantGeek/mmcp/releases
