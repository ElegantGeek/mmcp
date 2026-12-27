---
name: mmcp
description: "V3.3.0 · 手机 MT 管理器 MCP（mt_* 工具）执行规范：接入判定、连接配置落盘（连上后把 MCP 地址与 token 存入 MMCP 专属配置 ~/.config/mmcp/conn.json，下次直连）、链路探活、文件访问策略与目标确认、能力边界选路（小改走 MCP 打包 / 大改外部编译写回 / 纯文件读写 ZIP 加解密）、写前确认、产物回写手机本地、选路避坑与参数分页规则。触发词：MT管理器、MMCP、MT MCP、用 MT MCP 改手机上的 APK、分析/修改 APK、Smali/资源/so、重新打包签名、手机 ZIP、mt_file、mt_zip、mt_crypto、加解密。仅当任务要操作手机 MT 管理器的 APK MCP（mt_* 工具）才用；云主机或电脑本地文件、云端文件、与手机 MT MCP 无关的任务不用它。"
metadata:
  version: "3.3.0"
  category: "workflow"
  tags: "mt-manager, mcp, android, apk, smali, zip"
  owner: "ElegantGeek"
---

# MMCP

职责边界：只管手机 MT 管理器 MCP（`mt_*` 工具）的操作规范——连接配置落盘、探活、选路、改动边界、写回手机、写前确认；组网/隧道连通归 EasyTier Mesh skill，MT 服务开没开归用户。

实况：MT 2.26.12 / MT MCP 0.2.0，89 个 `mt_*` 工具；`tools/list` 原始返回约 88 万字符——先缓存再按工具名查，别整份读进上下文。`[未实测]` = 照 schema 整理、未跑通，用前先查实时 schema。

## 键

- `H` = 手机 MCP 操作目录（MT「APK MCP → 设置」里的 MCP 操作目录），默认 `/storage/emulated/0/MT2/mcp`。
- `S` = 本次产物在手机上的落点：`H/<项目>/<新版本>/`。
- `C` = MMCP 专属连接配置 `~/.config/mmcp/conn.json`：`{"url":"<MCP 地址>","token":"<Bearer token>"}`，权限 0600；连上即写、下次直读。

## 流程

1. **准入**：任务涉及手机 MT 管理器 MCP（工具列表有 `mt_*`，或用户给出 MT 的 MCP 地址/token，或 `C` 已有配置）→ 第 2 步；都没有 → 直说 MMCP 未接入并停，不假装操作手机。出口：判定明确。
2. **探活**：读 `C`（无则向用户要 MT 页面 MCP 地址 + token）→ POST `initialize`（JSON-RPC `2025-03-26`）→ 200 进第 3 步，同时把本次地址 + token 写入 `C`（0600，覆盖旧值）；401/403 → 向用户要 MT 页面当前 token 重试，成功后更新 `C`；超时/拒连 → 说清是接入链路不通或 MT 服务没开（服务开关请用户在手机上确认），保留产物等恢复，不反复重试不伪造成功。出口：initialize 200 且 `C` 为可用配置。
3. **查策略与目标**：文件访问策略被拒 → 请用户在 MT「设置 → 文件」加规则后停；APK 目标优先「当前 APK」（需用户在 MT 停留 APK 信息框不关），否则给 `H` 内相对路径或已安装应用名。出口：可访问目标已确定。
4. **判边界**：改现成 dex/资源/AXML/so 小范围 → 第 5 步；要编译 Java/Kotlin 源码、新增类、整页界面重写 → 第 6 步；纯手机文件读写/ZIP/加解密 → `mt_file_*`/`mt_zip_*`/`mt_crypto_*` 直接做（未实测项先查实时 schema）。**MCP 没有编译器**，别硬写 smali 模拟大改。出口：路线已定。
5. **小改打包**（未完整实测）：在临时 MCP 工作区打开目标 APK 并建编辑会话；改动前读目标取版本号（资源另取 `valueXml`）；语义修改后先出 diff、过检查，用户同意再打包（签名按用户要求）；产物落手机本地并回读核对；临时工作区用完即删。工具名与参数链见「模板」「选路与坑」，不强制照走。出口：产物落手机本地且已核对。
6. **大改写回**：从手机取原工程/原 APK → 外部编译出 APK（记版本与签名）→ 写入 `S` → 回读核对字节数，只报手机本地路径 `S`。新签名与原包不同须先告知需卸旧版，用户同意才装机（未实测）。出口：产物落手机且已核对。

## 模板（照抄改值；路径相对 `H`）

```
mt_file_list            {"path":"","recursive":false,"cursor":"","limit":200}
mt_file_read_text       {"path":"a.txt","encoding":"","targetVersion":"","limit":500,"maxChars":49152,"startLine":0,"startColumn":0}
mt_file_read_bytes      {"path":"a.png","targetVersion":"","byteOffset":0,"maxBytes":65536}
mt_file_create_directory {"path":"<项目>/<新版本>"}
mt_file_create_bytes    {"path":"<项目>/<新版本>/app.apk","hex":"<文件原始字节的十六进制，无分隔>"}
mt_file_create_text     {"path":"a.txt","encoding":"utf-8","writeText":"完整文本"}
mt_apk_list_available_apks {"prefix":"","limit":50,"cursor":""}
mt_apk_workspace_open   {"path":"demo/app.apk","temporary":true}
mt_apk_search_structured {"workspaceId":"<id>","editSessionId":"","target":"overview","query":{"pattern":"关键词","patternType":"literal","caseSensitive":false,"matchMode":"contains"},"prefix":"","includeMatchOffsets":false,"limit":50,"snippetMaxChars":240,"cursor":""}
mt_apk_search_text      {"workspaceId":"<id>","editSessionId":"","scope":{"paths":["assets/config.json"],"recursive":false,"namePattern":"","namePatternType":"literal","nameMatchMode":"contains","nameCaseSensitive":true,"minSize":-1,"maxSize":-1,"minModifiedAt":"","maxModifiedAt":""},"query":{"pattern":"关键词","patternType":"literal","caseSensitive":false,"encoding":"","matchScope":"line"},"maxMatchesPerTarget":3,"contextBefore":1,"contextAfter":1,"maxChars":16384,"cursor":"","limit":50}
mt_apk_resource_read    {"workspaceId":"<id>","editSessionId":"<sid 或空>","reads":[{"locator":"resource:0x7f020000","variant":"default"}],"maxValueChars":4096,"maxValueXmlChars":32768,"maxItemsPerValue":50,"resolveReferences":false,"maxChars":32768,"cursor":""}
mt_apk_session_diff     [未完整实测] {"workspaceId":"<id>","editSessionId":"<sid>","locator":"resource:0x7f020000","format":"auto","encoding":"","contextLines":1,"limit":50,"maxChars":8000,"cursor":""}
mt_apk_build            [未完整实测] {"workspaceId":"<id>","editSessionId":"<sid>","outputPath":"out.apk","overwrite":false,"sign":true}
mt_apk_install          [未实测] {"path":"<项目>/<新版本>/app.apk"}
```

## 选路与坑（仅 MT MCP）

- **选路**：设备 `mt_device_get_info`；文件访问策略 `mt_file_get_access_policy`；手机文件 `mt_file_list` / `mt_file_read_text` / `mt_file_search_text`[未实测]（大文件 `mt_file_read_bytes`：`maxBytes ≤ 65536`，按 `hasMore`/`nextByteOffset` 翻页 hex）；APK `mt_apk_list_available_apks` → `mt_apk_workspace_open(temporary:true)`；搜索 `mt_apk_search_structured`（先 `target:"overview"`，其它 target：`axml`、`resource_table_names|values|file_paths`、`dex_names|strings|members`、`smali`、`native_symbols|strings`）；包内文本 `mt_apk_search_text` / `mt_apk_read_text`（locator 如 `zip_entry:assets/a.txt`）；类 `mt_apk_dex_read_pseudocode(style:"readable")` / `mt_apk_dex_read_class_outline`；SO `mt_apk_native_inspect` → `mt_apk_native_list_items` / `mt_apk_native_disassemble`；签名 `mt_apk_read_signature`；ZIP `mt_zip_*`[未实测]；编解码 `mt_codec_convert` / `mt_crypto_*`[未实测]。
- **坑**：`mt_apk_search_text` 不能搜 dex/arsc/AXML（报 `WORKSPACE_ENTRY_UNSUPPORTED`）；看类不整读 Smali；`session_diff` 空 locator 只列目标（`diff:null`），看差异必传 locator；`build` 输出默认在 Home、不建父目录、不覆盖源 APK；`sign:true` 用 MT 设置里的密钥，`sign:false` 保留签名信息但不保证有效；`session_check` 通过 ≠ 装机生效；`mt_file_create_bytes` 的 hex 上限约 1MB（实测 50KB 稳），>1MB 走 `mt_file_transfer_create_upload` 或分块（未实测）；上传断连先查目标存在再续传；`temporary:true` 工作区用完 `workspace_delete`，普通工作区别动。

## 红线

- **产物回手机**：只落 `H` 内 `S`，不发云端链接/附件；不覆盖原文件（要替换先说明并同意；写前 `mt_file_copy` 备份）；用户明确说只留本地就听用户的。
- **连接配置**：连接成功即把 MCP 地址 + token 写入 `C`（0600），下次直接复用、不再向用户要；token 只存 `C`，不写进 SKILL.md、文档或回复正文；用户明确说别落盘就只本次用。
- **写前确认**：改文件/APK 前说明改什么、是否备份，用户同意再写；`mt_apk_build`、`mt_apk_install`、`mt_file_delete*`、`mt_zip_update`、批量替换必须先同意。回复分清 已确认 / 推测 / 没查完。
- **参数**：几乎全必填（布尔 `false`、空串 `""`、关过滤器 `-1`）；最省事照抄返回的 `nextActions[].arguments`。`INVALID_ARGUMENT` 看 `issues[].path`；`retrySameArguments:false` 别原样重试；`FILE_ACCESS_DENIED` 让用户加规则；`targetVersion` 过期重读。
- **分页**：`cursor` 原样传；`hasMore`/`incomplete` 为真不许说查完；`notSearchedTargets` 非空时零命中≠不存在。
- **写是原地覆盖、删除不进回收站**：读→拿 targetVersion→写→读回验证；`overwrite` 先 `false`；`mt_file_delete` 先 `mt_file_stat`；批量替换先 `mode:"preview"` 再 `"apply"`，失败即停逐项核对。
- **会话**：只动编辑会话，源 APK 不变。
- **测试本 skill 自身开子代理**跑探测/试 build，只带结论回主上下文。
