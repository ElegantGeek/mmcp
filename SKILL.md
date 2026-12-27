---
name: mmcp
description: "V3.6.1 · 手机 MT 管理器 MCP（mt_* 工具）执行规范（配套薄 CLI `mmcp`：probe / tools / schema / search）：接入判定、连接配置落盘（连上后把 MCP 地址与 token 存入 MMCP 专属配置 ~/.config/mmcp/conn.json，下次直连）、链路探活、Android 应用/APK 反编译准备（识别到反编译需求：先连 MCP 取当前 MCP 操作目录 → 提取目标安装包放进该目录 → 打开反编译分析）、文件访问策略与目标确认、能力边界选路（小改走 MCP 打包 / 大改外部编译写回 / 纯文件读写 ZIP 加解密）、写前确认、产物回写手机本地、选路避坑与参数分页规则。触发词：MT管理器、MMCP、MT MCP、用 MT MCP 改手机上的 APK、分析/修改 APK、Smali/资源/so、重新打包签名、手机 ZIP、反编译、APK 反编译、安卓应用反编译、安卓软件反编译、反编译安装包、逆向分析、mt_file、mt_zip、mt_crypto、加解密。仅当任务要操作手机 MT 管理器的 APK MCP（mt_* 工具）才用；云主机或电脑本地文件、云端文件、与手机 MT MCP 无关的任务不用它。"
metadata:
  version: "3.6.1"
  category: "workflow"
  tags: "mt-manager, mcp, android, apk, smali, zip"
  owner: "ElegantGeek"
---

# MMCP

只管手机 MT 管理器 MCP（`mt_*` 工具）怎么连、怎么选、怎么改、怎么反编译、产物怎么回手机；组网/隧道归 EasyTier Mesh skill，MT 服务开没开归用户。

实况：MT 2.26.12 / MT MCP 0.2.0，89 个 `mt_*` 工具；`tools/list` 约 88 万字符，别整份读——用配套 CLI `mmcp`（仓库 `cli/mmcp`，Python3 单文件，装到 PATH）：`probe` / `tools [--refresh]` / `schema <工具>` / `search <词>`（可选 `call <工具> '<json>'`），退出码 0 成功 / 1 无配置或找不到 / 2 token 失效 / 3 超时拒连；也可看返回的 `nextActions`。`[未实测]` = 照 schema 整理、未跑通，用前查实时 schema。

## 键

- `H` = 当前 MCP 操作目录：连上后从 MCP 返回的信息取得（先看 `mt_device_get_info` / `mt_file_get_access_policy` 的实时返回与 schema，别硬编码默认路径）；取不到就问用户在 MT「APK MCP → 设置」里的当次目录。
- `S` = 本次产物在手机上的落点：`H/<项目>/<新版本>/`。
- `C` = MMCP 专属连接配置 `~/.config/mmcp/conn.json`：`{"url","token"}`，0600；连上即写、下次直读。

## 流程

1. **准入**：任务涉及手机 MT MCP（反编译 / 分析 / 修改 Android 应用或 APK，或看到 `mt_*` 工具，或用户给出 MCP 地址/token，或 `C` 已有配置）→ 第 2 步；都没有 → 直说 MMCP 未接入并停。出口：判定明确。
2. **探活**：跑 `mmcp probe` → exit 0 进第 3 步；1 无配置 → 向用户要 MT 页面 MCP 地址 + token，`mmcp probe --url <URL> --token <TOKEN>` 成功即进第 3 步；2（401/403）→ 向用户要当前 token 重试，成功即进第 3 步；3（超时/拒连）→ 说清链路不通或 MT 服务没开，保留产物等恢复，不重试不伪造成功。无 CLI 时按同判据裸 POST `initialize`（JSON-RPC `2025-03-26`），200 后写 `C`（0600）。出口：initialize 200 且 `C` 可用。
3. **策略与目标**：先按「键」取得当前 `H`；访问策略被拒 → 请用户在 MT「设置 → 文件」加规则后停；APK 目标优先「当前 APK」（需用户在 MT 停留 APK 信息框），否则给 `H` 内相对路径或已安装应用名。出口：`H` 与目标已定。
4. **反编译准备**：识别到反编译 / 逆向 Android 应用或 APK 需求 → 本步，否则 → 第 5 步。定位目标应用（`mt_apk_list_available_apks` 或已安装应用名）→ 提取它的安装包（用 MCP 的安装包提取 / 复制工具，工具名与参数用 `mmcp search` / `mmcp schema` 查实时返回；**未实测**）→ 把安装包放进 `H`（MCP 当前操作目录；写后 `mt_file_list` 核对存在）→ `mt_apk_workspace_open` 打开后按「选路」读 Manifest / 资源 / dex 伪代码 / SO 开始反编译分析。出口：目标 APK 已在 `H` 并已打开，可按选路分析（非反编译需求已跳第 5 步）。
5. **判边界**：改现成 dex/资源/AXML/so 小范围 → 第 6 步；要编译 Java/Kotlin 源码、新增类、整页界面重写 → 第 7 步；纯手机文件读写/ZIP/加解密 → `mt_file_*`/`mt_zip_*`/`mt_crypto_*` 直接做。**MCP 没有编译器**，别硬写 smali 模拟大改。出口：路线已定。
6. **小改打包**（未完整实测）：在临时工作区打开 APK、建编辑会话改；改动先出 diff 并过检查，用户同意再打包（签名按用户要求）；产物落手机并回读核对；临时工作区用完即删。出口：产物落手机且已核对。
7. **大改写回**：从手机取原工程/原 APK → 外部编译出 APK（记版本与签名）→ 写到 `S` → 回读核对，只报手机本地路径 `S`。新签名与原包不同先告知需卸旧版，用户同意才装机（未实测）。出口：产物落手机且已核对。

## 实测要点与坑

- **选路**：设备 `mt_device_get_info`；访问策略 `mt_file_get_access_policy`；手机文件 `mt_file_list` / `mt_file_read_text` / `mt_file_search_text`[未实测]（大文件 `mt_file_read_bytes`：`maxBytes ≤ 65536`，按 `hasMore`/`nextByteOffset` 翻页 hex）；APK `mt_apk_list_available_apks` → `mt_apk_workspace_open(temporary:true)`；搜索 `mt_apk_search_structured`（先 `target:"overview"`，其它 `axml` / `resource_table_names|values|file_paths` / `dex_names|strings|members` / `smali` / `native_symbols|strings`）；包内文本 `mt_apk_search_text` / `mt_apk_read_text`（locator 如 `zip_entry:assets/a.txt`）；类 `mt_apk_dex_read_pseudocode(style:"readable")` / `mt_apk_dex_read_class_outline`；SO `mt_apk_native_inspect` → `mt_apk_native_list_items` / `mt_apk_native_disassemble`；签名 `mt_apk_read_signature`；ZIP `mt_zip_*`[未实测]；编解码 `mt_codec_convert` / `mt_crypto_*`[未实测]。
- **坑**：`mt_apk_search_text` 搜不了 dex/arsc/AXML（`WORKSPACE_ENTRY_UNSUPPORTED`）；看类别整读 Smali；`session_diff` 不传 locator 只列目标（`diff:null`）；`build` 输出默认在 Home、不建父目录、不覆盖源 APK；`sign:true` 用 MT 里设置的密钥，`sign:false` 保留原签名信息但不保证有效；`session_check` 过了≠装机生效；`mt_file_create_bytes` 的 hex 约 1MB 上限（实测 50KB 稳），>1MB 走 `mt_file_transfer_create_upload` 或分块（未实测）；上传断连先查目标再续；`temporary:true` 工作区用完 `workspace_delete`，普通工作区别动；`targetVersion`/`valueXml` 过期重读。
- **参数**：几乎全必填（布尔 `false`、空串 `""`、关过滤器 `-1`）；照抄 `nextActions[].arguments`；`INVALID_ARGUMENT` 看 `issues[].path`；`retrySameArguments:false` 别原样重试；`FILE_ACCESS_DENIED` 让用户加规则；`cursor` 原样传，`hasMore`/`incomplete` 为真不许说查完，`notSearchedTargets` 非空时零命中≠不存在。

## 红线

- **产物回手机**：只落 `H` 内 `S`，不发云端链接/附件；不覆盖原文件（要替换先说明并同意；写前 `mt_file_copy` 备份）；用户说只留本地就听用户的。
- **写前确认**：改文件/APK 前说明改什么、是否备份，用户同意再写；`mt_apk_build`、`mt_apk_install`、`mt_file_delete*`、`mt_zip_update`、批量替换必须先同意；回复分清 已确认 / 推测 / 没查完。
- **写是原地覆盖、删除不进回收站**：读→拿 `targetVersion`→写→读回验证；`overwrite` 先 `false`；`mt_file_delete` 先 `mt_file_stat`；批量替换先 `mode:"preview"` 再 `"apply"`，失败即停逐项核对。
- **会话**：只动编辑会话，源 APK 不变。
- **连接配置**：token 只存 `C`，不写进文档或回复正文；用户说别落盘就只本次用。
- **测试本 skill 自身开子代理**跑探测/试 build，只带结论回主上下文。
