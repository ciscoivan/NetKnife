
# NetKnife
<img width="1168" height="784" alt="netknife_icon" src="https://github.com/user-attachments/assets/f6ca2012-8048-47e8-9379-f6b9eab7e478" />
# NetKnife (NK) — AI 网络运维小刀

> by ivan · International Communication Instrument Co., Ltd.
> 版本: v0.1.0-mvp

NetKnife 是一个 AI 驱动的网络设备（核心路由器 P/PE/CE、交换机、OLT、BNG/CGN）、防火墙 / 无线控制器（WLC）与 Linux 服务器运维工具。
你用自然语言描述需求，AI 自动通过 SSH、Console 串口、SecureCRT 或真实浏览器（Web 管理页）
登录设备、决策并执行排查与配置，实时展示每一步动作和回显；配置类变更先自动备份（CLI/Linux）、
经人工确认后才下发。面向现场交付场景：**客户电脑上有什么终端/浏览器就用什么**，同时自带内置引擎可独立工作。

---

## 目录

- [快速开始](#快速开始)
- [界面功能与操作](#界面功能与操作)
- [执行通道](#执行通道)
- [支持的设备与系统](#支持的设备与系统)
- [AI 模型厂商配置](#ai-模型厂商配置)
- [安全机制](#安全机制)
- [备份与审计](#备份与审计)
- [本次优化与回归测试](#本次优化与回归测试)
- [常见问题](#常见问题)
- [源代码结构与二次开发](#源代码结构与二次开发)

---

## 快速开始

### 方式一：单文件 exe（客户现场推荐）

```
dist\NetKnife.exe
```

1. 双击 `NetKnife.exe`（无需安装 Python 或任何依赖）
2. 程序自动启动本地服务并打开浏览器界面 http://127.0.0.1:7100/
3. 首次使用：右上角「⚙ 模型设置」添加任一家大模型厂商的 API Key（见下文）；若在**无外网的离线机房**或仅需手工/批量推送 `.txt`/`.cfg` 配置，也可直接把左侧「工作模式」切换为「手动直连（无需 LLM Key）」
4. 左侧填设备信息（常用设备可点 `☆` 保存，不含密码）→「连 接」→ 等界面出现“AI 模式已就绪 / 手动直连模式已就绪”→ 底部输入需求或命令

> 本地配置文件 `llm_config.json`（Windows 下 API Key 使用系统 DPAPI 绑定当前用户加密）与常用设备清单 `devices.json`（不含密码）保存在 exe 同目录。**把 exe 拷给客户前请勿附带这两个文件**，客户在界面里自行填写即可。

### 方式二：源码运行（开发/二次开发）

```bash
cd netpilot
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
.\.venv\Scripts\python.exe netknife_web.py --port=7100
```

> 注意：paramiko 必须 ≤3.5.1，新版删除了老网络设备需要的 SHA-1 SSH 算法实现。

### 命令行模式（无界面，便于脚本化）

```bash
set NET_USER=noc
set NET_PASS=xxx
set NET_SECRET=enable_xxx                                                            # 可选: 特权密码与登录密码不同时指定
.\.venv\Scripts\python.exe netpilot_agent.py 172.16.1.1 --type cisco_ios
.\.venv\Scripts\python.exe netpilot_agent.py 172.16.1.1 --type cisco_ios --record txt   # 退出自动导出 .txt/.cfg 命令记录
set NET_JUMP_PASS=jump_xxx
.\.venv\Scripts\python.exe netpilot_agent.py 10.0.0.1 --type huawei_vrpv8 --jump ops@10.99.0.1:22   # 经 Linux 跳板机中转 (ProxyJump)
.\.venv\Scripts\python.exe netpilot_agent.py COM4 --baud 115200      # 串口开局
.\.venv\Scripts\python.exe netpilot_agent.py --list-ports            # 列出串口
.\.venv\Scripts\python.exe netpilot_agent.py --llm-list              # 查看模型厂商配置
```

---

## 界面功能与操作

### 界面语言

- 右上角可在「中文 / English」之间切换，选择会保存在浏览器本地。
- 静态界面、连接状态、确认卡片、模型设置和常见后端状态消息会随语言切换。
- 语言会在新连接时传给 AI，AI 的分析、提问和总结会使用所选语言。
- 为避免会话中途语言不一致，连接期间语言选择会暂时锁定；CLI 命令行模式当前仍为中文。

### 连接面板（左上）

| 字段 | 说明 |
|---|---|
| 常用设备 | 顶部下拉框支持一键保存/选择/删除常用或最近连接设备（存 `devices.json`，**绝不保存密码、特权密码或跳板机密码**），同一内网 IP 走不同跳板机自动独立保存并显示 `via <跳板机>`，选中后自动回填表单、聚焦密码框即可秒连 |
| 接入方式 | 网络设备 (SSH) / Linux 服务器 (SSH) / Console 串口 (开局) / **Web 管理页 (防火墙/WLC/HTTPS)** |
| 设备地址 | IP 或主机名（支持 `IP:端口` 与 `[IPv6]:端口`）；串口模式下变为 COM 口选择 + 波特率（9600/19200/38400/57600/115200）；Web 管理页模式下支持 `https://10.1.1.1:8443` 或直接填 `IP:端口`（自动补 `https://` 并放行自签名证书） |
| 设备类型 / 厂商参考 | 网络设备 SSH 留空自动识别，串口模式留空默认 `cisco_ios`；Web 管理页模式内置 **防火墙/安全设备**（深信服 AF/AC、华为 USG、山石 StoneOS、飞塔 FortiGate、Cisco Firepower FMC/FTD、Cisco ISE、Palo Alto PAN-OS、Check Point）与 **无线控制器 WLC/AC**（Cisco WLC 9800/AireOS、华为 AC/AirEngine、锐捷 RG-WS/AC、华三 H3C WX、Aruba Mobility Controller/Instant）共 14 类预设，并可选「附带页面截图（视觉模型增强，不支持自动降级纯文本）」与「断开会话时自动关闭浏览器窗口」 |
| 执行通道 | 内置引擎（推荐） / SecureCRT 通道（现场可见） |
| 工作模式 | **AI 智能运维** / **手动直连（无需 LLM Key）**：两种 CLI 模式均支持**类 SecureCRT 混合 `Tab` 缩写补全与 `?` 实时命令帮助**；AI 智能运维模式同时支持 `!<命令>` 直发设备 CLI（最近 2 条只读输出自动脱敏注入下一轮 AI 上下文）；内网离线机房无大模型 API 时可直接选手动直连，安全闸门、自动备份、确认卡片、`.txt`/`.cfg` 配置推送与命令记录照常生效 |
| 命令记录 | 仅内置引擎可见：可选择导出 `.txt` / `.cfg` 文件或关闭；会话退出时自动生成全部已执行命令与返回结果 |
| 账号/密码/特权密码 | 登录凭据（SSH 模式下密码留空自动尝试本机 SSH 私钥 / SSH Agent 免密登录）；网络设备与串口模式支持可选**特权密码（Enable Secret）**，留空时默认沿用登录密码，CLI 可用 `NET_SECRET` 环境变量指定；未能进入特权视图 (`>`) 时界面明确告警 |
| SSH 跳板机 / 堡垒机 (可选) | 仅内置引擎 SSH 模式可见（折叠面板）：填写 Linux 跳板机 `IP[:端口]` 或 `user@IP[:端口]`、账号与密码（留空自动尝试本机 SSH 密钥/Agent），基于 Paramiko `direct-tcpip` 隧道直穿隔离网（零额外依赖），支持厂商自动识别与批量运维共享单条跳板隧道；常用设备可保存跳板机地址与账号，**绝不保存跳板机密码** |

- 左上角提供「连 接」与「断 开」按钮：会话期间可随时主动断开释放设备连接，刷新或关闭页面也会自动中止后台会话并关闭 SSH/串口连接。

### 主区域（右侧）

- **类 SecureCRT 多标签页并发会话（最多 8 标签）**：主区域顶部内置会话标签栏（点击 `+`、按 `Alt+T` 或双击标签栏空白区新建标签，点击 `📋` 复制当前标签连接参数且不复制密码，点击 `💾` 保存非敏感多标签工作区至本地供下次自动恢复，双击标签标题可自定义别名，右键循环切换 `PROD / STG / LAB` 环境色带，单击或 `Alt+1~8` 切换、点 `×`/`Alt+W` 或鼠标中键关闭），支持在同一页面同时登录并独立对话操控多台设备（SSH / Console 串口 / SecureCRT / Web 防火墙管理页可混开，连上后自动显示设备真实主机名；每标签独立 WebSocket、独立连接表单快照、独立 AI 上下文、独立 `↑`/`↓` 命令行历史、独立终端回显与 `Ctrl+F` 搜索/按类型过滤、独立忙碌状态栏、独立防失联横幅与滚动位置）；后台标签有未审批的紫色确认卡、绿色 AI 提问或生效中的防失联提交时持续闪烁「待确认 / 待回复 / `🛡 MM:SS` 倒计时」角标提醒，后台完成的「对比变更前后」在对应标签日志内提供一键「📊 查看对比」按钮，切标签自动恢复密码掩码、存在活跃会话时刷新/关页弹出防误断提醒，关闭标签仅释放该设备会话不影响其他标签页
- AI 的思考、执行的每条命令、设备回显实时滚动显示（支持防拉回智能滚动 + 右下角「↓ 回到底部」、超过 40 行的超长回显自动折叠并支持一键展开/收起、命令与回显块悬停一键「复制」、顶部栏提供「🩺 一键巡检」「💾 备份」「**📌 割接快照**」「**⏪ 回滚基线**」「📌 保存配置」「📝 导出报告（Markdown）」「🔍 搜索（`Ctrl+F` 关键字定位 + 仅命令 / 仅 AI / 仅告警过滤，自动展开命中折叠块）」「清屏」及断线自动重连；右上角提供「**📐 模板开局**」、「**⬆ 系统升级**」与「⚡ 批量运维」，覆盖标准化开局交付、四阶段受控 OS 升级与多设备批量运维）
- **实时动态状态栏与停止任务**：输出流底部实时显示「正在连接设备 / AI 思考中 / 正在执行命令（含命令预览）/ AI 正在分析回显 / 正在下发配置（含分段进度）」动态加载指示与已耗时秒数，忙碌时右侧提供「■ 停止任务」按钮可随时打断当前 AI 思考/限速重试而不中断设备连接；AI 提问/人工登录卡片同样提供「■ 停止任务」按钮可随时取消当前轮次；左侧连接状态点同步呼吸灯提示（黄色连接中 / 青蓝执行中 / 绿色空闲待命），等待人工确认或提问时自动隐藏，并同步禁用忙碌期间的发送与推送按钮
- **类 SecureCRT 混合 `Tab` 缩写补全、`?` 实时命令帮助与 `!<命令>` 直发**：在手动直连与 AI 智能运维模式下连接网络设备/Linux（SSH/串口/SecureCRT）时，输入命令前缀（如 `sh ip int br`、`dis bgp p`）实时弹出 0 ms 本地厂商词库与历史候选项，按 **`Tab`** 优先查询真机 PTY 实时补全（自动展开缩写并展示多候选及说明，不支持或无匹配时无缝回退本地词库），按 **`?`** 或点击右侧 **`?`** 按钮直接读取设备在线命令帮助（不污染会话输入，AI 模式下自动屏蔽中文/自然语言防误触设备 PTY）；AI 智能运维模式下输入 **`!<命令>`**（如 `!show ip int brief`，输入 `!` 按 `Tab` 可浏览常用命令）可直接绕过 LLM 零延迟执行设备命令（同样受安全闸门与确认卡片保护），且最近 2 条只读 `!` 命令输出会自动脱敏带入下一轮 AI 对话上下文
- 底部输入框提交需求（手动直连模式下直接输入设备命令），例如：
  - `查看设备接口状态`
  - `Tunnel101 administratively down，帮我排查原因`
  - `把 GigabitEthernet0/2 的 description 改成 to-fw-link，改完验证`
  - `看看系统负载和磁盘`（Linux 服务器）
  - `查看当前安全策略，新增一条放行 10.1.1.0/24 访问 443 的规则`（防火墙 Web 管理页）
  - `查看当前 WLAN 列表与在线 AP 数量`（无线控制器 WLC Web 管理页）
- 配置类变更会弹出紫色确认卡片：先自动备份，确认无误点「✔ 确认下发」才真正执行；支持点击「✎ 编辑」在线微调配置行（微调后仍强制经过高危命令安全闸门校验，并**实时刷新回滚预览**），并自动附带可折叠的 **「↩ 一键回滚方案」**（Cisco IOS-XR / 华为 VRP V8 / Junos / Nokia SR OS / VyOS / PAN-OS 提供原生原子回滚指令，Cisco IOS/XE/NX-OS、华为 VRP V5/OLT、H3C、中兴 OLT 等自动生成保留 3 层及以上嵌套父视图上下文的逆向 `no`/`undo` CLI，对 `no description`/`no ip address` 等缺失原值无法自动还原的命令标记为仅参考并提示用 `backups/` 备份恢复，Linux 提供 `.netpilot.bak` 备份还原命令；支持一键复制及变更实际生效后一键申请回滚，停止后续任务也不会误禁用已执行卡片的回滚按钮）：
  - **🛡 防失联提交（Commit Confirmed / Trial）与立即取消试跑（Abort Trial）**：在 Cisco IOS-XR、华为 VRP V8、Juniper Junos、Nokia SR OS MD-CLI 与 VyOS 上，确认卡片额外提供「🛡 防失联提交（默认 5 分钟，可自定义 1~60 分钟）」选项，下发时自动执行厂商原生试跑提交（`commit confirmed` / `commit trial` / `commit-confirm`；若配置块内附带裸 `commit` 行会自动剥离防绕过），若变更引发网络失联设备会在超时后自动回滚；顶部横幅实时显示 `MM:SS` 倒计时（最后 60 秒转红警报），切到其他标签页时该后台标签同步闪烁 `🛡 MM:SS` 琥珀/红色倒计时角标；验证业务正常后点击「✅ 确认固化提交」永久固化，若发现业务异常可直接点击「↩ 立即取消试跑」（华为 VRP V8 执行 `abort trial` 并自动应答确认、Nokia SR OS MD-CLI 执行 `commit confirmed cancel`、Junos 执行 `rollback 1` + `commit`，均经过确认闸门；Cisco IOS-XR 保持原配置会话以便自动 `do` 只读验证并在超时或断开时自动回滚）；
  - **🔍 变更后一键对比（Post-Change Diff）**：网络设备配置下发完成后，确认卡片上会激活「🔍 对比变更前后」按钮，一键抓取最新运行配置并自动弹出与变更前备份的红绿行级 Diff 核验结果
- **全厂商割接基线快照 & 双引擎配置回滚（单设备 + 多设备批量）**：
  - **单设备工作台（Plan A）**：割接前点击顶部栏「📌 割接快照」强制落盘完整 running-config 基线（并持久化至 `backups\cutover_snapshots.json`，零密码），同时尽最大努力建立设备原生检查点；割接失败时点击「⏪ 回滚基线」打开回滚工作台（支持选择割接快照或任意历史 `.cfg` 备份），实时抓取最新配置展示红绿 Diff、管理面/默认路由风险预警（`vty`/`ssh`/`aaa`/`0.0.0.0`）与可切换的双引擎回滚方案：
    - **Tier 1（原生整机原子回滚，10 类平台）**：华为 VRP V8（`CommitId`）、Cisco IOS-XR（`CommitId`）、Cisco NX-OS（`checkpoint`）、Cisco IOS/IOS-XE（`configure replace`）、Juniper Junos（`load override` + `commit`）、Arista EOS（`configure replace`）、H3C Comware V7（`configuration replace file`）、Nokia SR OS MD-CLI（`admin rollback save/revert`）、VyOS（`save`/`load` + `commit`）、Palo Alto PAN-OS（`save config`/`load config` + `commit`）；若设备老版本/权限受限导致原生检查点不可用，自动优雅降级至 Tier 2；
    - **Tier 2（全厂商通用配置树 Diff 精准增量回滚，覆盖全部 30 类网络/OLT/防火墙厂商）**：手握完整割接前基线原文，对被覆盖的单值配置（`description` / `ip address` / `switchport trunk allowed vlan` / `sysname` / `mtu` 等）直接重刷基线原值（不发破坏性 `no`/`undo`）、自动删除割接新增的安全对象（`vlan` / `acl` / `Loopback` / `route-map` 等）并重建被删段落，同时兼容 Junos/VyOS `set` 格式；执行前可在线微调命令行并可选防失联提交（Commit Confirmed），执行后**自动抓取最新配置与基线做 Diff 复核**并报告是否 100% 恢复一致；
  - **多设备批量割接快照 / 回滚（Plan B）**：在「⚡ 批量运维 → ⏪ 割接快照/回滚」标签页，支持割接前并行对最多 100 台 SSH 设备一键创建批次快照（共享跳板机隧道，落盘批次索引与 Markdown 报告）；割接失败时按批次一键批量回滚（支持「智能优选原生/自动降级 Diff」或「强制配置树 Diff」，默认遇错即停、可选复核 100% 一致后自动保存启动配置，并输出批量回滚验收报告）。
- **受控网络设备系统升级工作台（状态机模式，右上角「⬆ 系统升级」）**：
  - 专为现网 **Cisco IOS-XR**（ASR 9K / NCS / 8000）、**Cisco IOS-XE / IOS**（Cat 9K/8K / ASR 1K / ISR，自动区分 Install 与 Bundle 模式）、**Cisco NX-OS**（Nexus 9K/7K/5K/3K）、**华为 VRP V5 & V8**（S5700-S12700 / AR / CE6800-16800 / NE40E / ME60 / NE8000）与 **Juniper Junos OS**（MX / PTX / EX / QFX / SRX / ACX，默认上传至 `/var/tmp/`）设计，**完全独立于 AI 自由对话**（AI/手动聊天的 `reload` / `reboot` / `install activate|all|rollback|remove` / `startup system-software` / `request system software add|rollback|delete|in-service-upgrade` 安全闸门 100% 保持硬封禁），可选经过 SSH 跳板机中转；
  - **四模 FTP / SFTP 镜像传输**：
    - **外部 FTP 服务器**：设备拉取，支持自定义端口、VRF / `vpn-instance` / `routing-instance`、源地址、华为主动/被动模式；
    - **外部 SFTP/SCP 服务器**：设备端 `file copy scp://... /var/tmp/...`（Juniper）或 `copy sftp://...`（Cisco）拉取，自动处理首次主机指纹确认与交互式密码提示；
    - **内置一键临时只读 FTP 服务器**：纯标准库零依赖，同时兼容 `PASV` 被动模式与华为默认 `PORT` 主动模式，单文件只读、一次性随机凭据、实时传输进度条、传输结束或取消即刻关闭释放端口；
    - **本机 SFTP 直推至设备（推荐 Juniper `/var/tmp/`）**：基于 Paramiko SFTP 复用 SSH 凭据与可选跳板机隧道，直接将本机 `.tgz` 镜像推送至设备 `/var/tmp/`，无需在防火墙开放设备回连端口，实时展示传输进度；
  - **四阶段强状态机（业务时间可安全走完前 3 阶段，割接窗口再重启激活）**：
    1. **阶段 1 · 零中断预检**：检查当前版本、Flash/`harddisk:`/`cfcard:/`/`/var/tmp/` 剩余空间、双主控/双 RE/堆叠、IOS-XE Install/Bundle 模式，强制留存升级前运行配置备份与只读健康巡检基线；
    2. **阶段 2 · 零中断上传与校验**：按所选 FTP/SFTP 方式上传至设备 Flash 或 `/var/tmp/`（支持华为双主控 `slave#` 与 Juniper 双路由引擎 `re1:` 备板同步），随后强制执行完整性校验（Cisco `verify /md5|/sha512`、`show file ... sha256sum|md5sum`、`run sha256sum|md5sum`；华为 `check system-software`；Juniper `file checksum md5|sha1|sha-256`），哈希不匹配严禁继续；
    3. **阶段 3 · 零中断预置启动项（绝不重启）**：先保存当前配置；Cisco IOS-XR 执行 `install add source` 解包入库；NX-OS 执行 `show install all impact` 兼容性与 ISSU 评估；IOS-XE Bundle 模式写入 `boot system` + `config-register 0x2102` + `show boot` 复核（Install 模式就绪待激活）；华为写入 `startup system-software`（可选 `slave-board`）并 `display startup` 复核；Juniper 执行 `request system software add /var/tmp/<镜像> no-copy` 完成兼容性校验与预安装（绝不重启）；
    4. **阶段 4 · 割接窗口受控激活与自动验收**：必须**手动输入完整目标主机名/地址**才能解锁重启/激活（Cisco IOS-XR `install activate`、NX-OS `install all nxos`、IOS-XE Install `install add ... activate commit` 或 Bundle `reload`、华为 `reboot`、Juniper `request system reboot`）；随后自动轮询等待设备上线（3~45 分钟可随时取消），重连后自动核验**版本号变化、升级前后配置 Diff、升级前后巡检基线对比**并生成脱敏 Markdown 升级交付报告（`records\upgrade_*.md`）；Cisco IOS-XR 支持一键**固化版本（`install commit`）**或主机名确认**回滚（`install rollback to committed`）**，Juniper 支持主机名确认**回滚上一版本（`request system software rollback`）**。
- **模板开局工厂 & 参数表批量部署（右上角「📐 模板开局」，`config_templates.py`）**：
  - 面向“新设备标准化开局交付 & 批量差异化刷基线”，内置纯 Python 标准库零依赖的安全变量模板引擎（支持 `{{var}}` 必填变量、`{{var|默认值}}` 可选默认值与 `{{#if var}}` / `{{#if var ==|!=|in|notin|startswith|notstartswith "..."}}` 条件块，严禁 `eval`/属性遍历彻底杜绝 SSTI），内置 **14 套内置模板（含首项「🌐 全厂商通用 Day-0 开局」一张表混合数通与防火墙 12 大平台：华为 VRP V5/V8/USG 防火墙、Cisco IOS/XE/XR/NX-OS/ASA 防火墙、Juniper Junos、H3C Comware、FortiGate 与 Palo Alto PAN-OS 防火墙，按每行 `device_type` 自动路由 + 掩码/前缀自动互转，全部厂商统一支持 `mgmt_iface` 带外/带内管理口并自动区分交换机 SVI 与路由器物理口跳过误建 VLAN，以及 13 套单厂商 Day-0 与安全基线模板）**，全部 12 套 Day-0 模板（1 套全厂商通用总表 + 11 套单厂商 Day-0 模板）原生支持配置 **管理员登录账号密码（`admin_user` / `admin_password`，留空时绝不创建无密码账号或改写既有用户，前端掩码输入且绝不落盘）、可选 Enable 特权密码与 Console 口密码、以及登录方式选择（仅 SSH / 仅 Telnet / SSH + Telnet 同时开启，自动按厂商生成对应服务开关、`service-type`、VTY `protocol inbound`/`transport input`、ASA `ssh/telnet ... management` + `aaa authentication ... LOCAL`、USG `service-manage` + `firewall zone trust`、FortiGate `allowaccess`、Palo Alto `disable-ssh`/`disable-telnet` 与 `phash` 以及华为 VRP/USG 必需的 `ssh/telnet server-source -i <源接口>` / `all-interface` / `none`）**，并支持本地原子持久化自定义模板（`templates.json`，带 Windows 文件锁重试，绝不保存密码）；
  - **模式 A（单台开局填参）**：选模板自动提取变量生成表单与必填/默认值标记，实时预览渲染配置并执行单 Token 空白/Excel 公式错误值（`#N/A`/`#REF!`）/IP/掩码/VLAN/厂商语法 + 高危安全闸门校验，支持一键复制、导出 `.cfg` 或 **🚀 一键推送到当前活动会话**（无缝走紫色确认卡片、变更前自动备份、回滚方案预览与分段下发，兼容 Console 串口 / SSH / SecureCRT）；
  - **模式 B（参数表批量开局，1~100 台设备差异化配置）**：支持按当前所选模板**一键下载标准 Excel 参数模板（`.xlsx`，含 `Device_Params` 示例数据工作表 + `填写说明` 字段指南工作表，纯标准库生成零依赖）** 与 **CSV 参数模板（`.csv`，UTF-8 BOM）**，支持 **直接上传 `.xlsx`（纯标准库 `zipfile` + `xml.etree.ElementTree` 解析，智能优先定位 `Device_Params` 页签并跳过说明页，支持共享字符串富文本、`inlineStr` 与稀疏空列对齐，内置 XXE/DOCTYPE 拦截与 20 MB 解压防炸弹保护）**、上传 `.csv`/`.tsv`（UTF-8/GB18030 自动识别）或 **直接从 Excel 全选复制粘贴（Tab 分隔，兼容常见中文表头如 `设备IP`/`厂商`/`主机名`/`管理IP`/`掩码`/`网关` 自动映射）**；逐台渲染并过厂商语法 + 安全闸门校验（支持**仅看报错行**筛选、重复 `host` 预检告警与粘贴区改动自动重解析，可点击单行预览每台专属 CLI），提供双交付出口：
    1. **📦 离线 ZIP 打包（`主机名_IP.cfg` + `README_MANIFEST.txt`）**：适合无网隔离机房或 Console 串口逐台开局；
    2. **🧪 批量预检 (Dry-Run) & 🚀 批量差异化 SSH 下发**：每台设备下发各自渲染的专属配置，复用 `BatchManager`（共享跳板机隧道、每台变更前自动备份、默认遇错即停、实时进度与可取消、审计日志 `logs\batch_*.log` 与 Markdown 交付报告 `records\batch_*.md`）。
- **导入配置推送（`.txt` / `.cfg`）**：底部工具栏提供「📄 导入配置推送 / Push Config」按钮，可直接选择本地 `.txt` 或 `.cfg` 配置文件导入（上限 512 KB，自动识别 UTF-8 / GBK 编码）。程序按厂商智能过滤空行、注释（`!` / `#` / ASA `:`）、导出版本头（`Building configuration...`、`version 15.2` 等）及外层模式包装（Cisco 剥离 `conf t`/`end`，华为/华三剥离 `system-view`/`return`，Junos / PAN-OS / VyOS 需 `set` 格式并在退出前自动 `commit`，IOS-XR / 华为 VRP V8 同样自动 `commit`，FortiGate 完整保留 `config ... end` 块，MikroTik / EXOS 无配置模式逐条下发），拦截多行 `banner`/`header`、Linux 跨行脚本与高危命令；经变更前自动备份与紫色确认卡片人工审阅后下发（内置引擎超过 20 行自动按每 20 行分段实时刷新进度与回显，段间支持随时中断），并自动扫描设备回显报错（内置引擎与 SecureCRT 通道均支持；CLI 模式可输入 `:push <文件路径>` 触发）。

### 左下

- **配置备份**：每次变更前的 running-config / 配置文件副本，点击文件名直接**弹窗在线预览**，右侧 `⬇` 下载，满 2 份时可点击「对比 Diff」做行级红绿差异对比
- **命令记录**：内置引擎开启记录功能后，会话退出时自动生成的 `.txt` / `.cfg` 命令及回显全量记录，支持在线预览与下载
- **审计日志**：每次会话的完整操作记录（连接、每条命令、确认决定、编辑微调与快捷保存），支持在线预览与下载

---

## 执行通道

### 内置引擎（默认）

NetKnife 通过内置的 SSH/串口协议栈直连设备，零依赖，任何电脑都能用。
老设备（只支持 SHA-1 SSH 算法）已自动兼容。

- **命令全量记录导出**：选择内置引擎时可在下方「命令记录」选择导出为 `.txt` 或 `.cfg`（或关闭）。会话过程中执行的全部只读与配置命令及其设备返回结果（自动剥离 ANSI 颜色码，文件头随中/英文界面语言自适应）会在退出或断开时自动生成到 `records\` 目录，并在左侧「命令记录」栏实时列出供一键下载。CLI 模式可通过 `--record txt` / `--record cfg` 启用。

### SecureCRT 通道（现场可见）

检测到客户机器装有 SecureCRT 时可选。AI 的每条命令在**真实弹出的 SecureCRT
窗口**里执行，现场人员全程看着终端滚动；Web 界面同步显示。执行完窗口保持打开，
现场人员可直接接管手动操作。

- 支持 SSH 和 Console 串口（COMx + 波特率）两种方式
- 自动处理：登录 banner（含 # 字符的 ASCII 画）、串口唤醒、Cisco 初始配置向导（自动答 no）
- 兼容 SecureCRT 8.x 的 JScript 引擎，不需要 Python 脚本支持
- 会话结束时自动发送 `exit` 释放设备 vty 线路
- 含凭据的桥脚本在会话就绪后立即删除；连接失败或超时时也会清理

### Web 管理页通道（防火墙 / 无线控制器 WLC / HTTPS 后台）

针对深信服 AF/AC/NGAF、华为 USG、山石、飞塔、Cisco Firepower (FMC/FTD)、Cisco ISE、Palo Alto、Check Point 等防火墙/安全设备，以及 **Cisco WLC (9800/AireOS)、华为 AC/AirEngine、锐捷 RG-WS/AC、华三 H3C WX、Aruba Mobility Controller/Instant** 等无线控制器，在左侧「接入方式」选择 **Web 管理页 (防火墙/WLC/HTTPS)** 即可使用：

- **复用本机 Edge / Chrome（零重型依赖）**：直接通过 Chrome DevTools Protocol (CDP) 拉起本机已安装的 Edge 或 Chrome（独立临时配置目录，不碰个人浏览器数据），自动放行自签名 HTTPS 证书；未指定端口时按厂商优先级并行执行**真实 HTTP/HTTPS 探针**（过滤仅 TCP 通但 TLS 挂起的端口，如华为 USG `443` 挂起而 `8443` 正常，并自动跟随 80 端口同主机 HTTPS 端口重定向；支持华为 USG `8443`/`8444`、Aruba WLC `4343`、深信服 `443`/`4430`/`4433`/`8443`、山石 `443`/`4433`/`8443`、飞塔 `443`/`8443`/`4443`、Check Point `443`/`4434`/`8443`、Cisco/锐捷/华三/华为 WLC `443`/`8443`/`80` 等），首跳异常自动回退 HTTP 或下一候选端口，对过旧 TLS 1.0/1.1 给出明确提示；浏览器窗口**现场全程可见**（默认断开会话时保留窗口便于现场人工接管，也可在左侧勾选「断开会话时自动关闭浏览器窗口」通过 CDP `Browser.close` 优雅回收完整进程树）；
- **纯文本 + 视觉双模自适应 & 复杂防火墙/WLC 控件兼容**：默认递归穿透多级 `iframe` 与 Shadow DOM 提取编号语义 DOM 快照（兼容 ExtJS `.x-form-trigger`/`.x-boundlist-item`、ElementUI `.el-select-dropdown__item`、AntD `.ant-select-item-option`、Angular `mat-select`/`[role="option"]`、树形菜单 `[role="treeitem"]`、非标准按钮与中文空格按钮如「登 录」「保 存」，DeepSeek / Kimi 等纯文本模型直接可用）；大型策略/WLAN 弹窗控件置顶优先编号并保留首尾（最高展示 120 项、超出保留前 100 + 末 20 项），确保底部「确定 / 保存 / 取消」按钮永不被后台长表格或长表单截断；`scroll` 动作支持按控件 `id` / `frame` 编号精准滚动可见弹窗、Shadow DOM 及 `iframe` 内长表格滚动容器（自动忽略 `visibility:hidden`/`opacity:0`/`aria-hidden="true"` 的隐藏弹窗，手动直连模式同步支持 `scroll` 指令）；ARIA 开关 `[role="switch"]`/`[role="checkbox"]` 支持幂等 `check` 防误关；支持同设备相对路径导航（仍封禁 `//外部域名`）；勾选「附带页面截图」后同步发送压缩 JPEG 截图（按固定权重计算上下文预算，保住多轮操作记忆），若当前模型不支持图片（报 400/422）自动无缝降级为纯文本 DOM 模式；
- **建连自动登录 & 验证码/多段弹窗人机协作**：填写了账号密码且登录页无验证码时，建连后等待 `window.onload` 跳转与 SPA/iframe 渲染完成并自动填入凭据点击登录，同步支持 **HTTP 401 Basic Auth**（如 Cisco AireOS WLC）经按目标主机限定作用域的 CDP `Fetch.authRequired` 自动注入认证（绝不向第三方站点泄漏凭据）、**全厂商登录前（最多 2 段）/登录后（最多 3 段）安全声明与公告向导弹窗自动点击**（如华为 USG「严禁未经授权」警告确认、FortiGate/Cisco Disclaimer `Accept`、Palo Alto/深信服公告与向导 `Later`/`确定`、抢占登录确认等，遇到「密码错误」「修改初始密码」「验证码/MFA」或高危词绝不误点），并在登录后等待重型 SPA 首页（如 Cisco Catalyst 9800 Angular Dashboard）渲染出控件后再返回（兼容 `j_username`/`secretkey`、`hide_pwd -> platcontent` 密码占位框切换与填表前初始禁用的登录按钮、零 Token 消耗，且密码仅通过 `{{PASSWORD}}` 占位符本地替换、日志与 DOM 快照全部脱敏）；自动忽略隐藏密码框与修改初始密码表单（多密码框），自动关闭纯提示类 `alert` 防止 CDP 假死；点击、回车提交或页面导航若触发**浏览器原生 `window.confirm()` / `beforeunload` / `window.prompt()` 弹窗**，立即在 NetKnife 中弹出紫色确认卡片或输入提问框交由工程师一键确认、填写文本或取消并驱动 CDP 应答（兼容链式弹窗与浏览器端提前手动关闭，等待期间点「■ 停止任务」会自动取消弹窗防止浏览器假死）；遇到图形验证码、滑动验证或动态口令（FortiToken / MFA / OTP）时暂停，提示你在可见浏览器窗口手动完成后继续；
- **同级安全闸门**：查看菜单/策略/日志/搜索自动执行；填表、点击复选框/单选框/策略开关/提交按钮，以及点击「保存 / 应用 / 提交 / 确定 / 是 / Yes / 新增 / 修改 / 删除 / 执行 / 放行 / 阻断 / 绑定 / 解绑 / 下线 / 踢出 / 回滚 / Commit / Deploy / Publish / Restart / Reload / Reset / Restore / Upgrade / Block / Deny / Allow / Stop / Flush / Purge」等写操作一律弹出只读紫色确认卡片人工审批；重启系统、关机、恢复出厂/默认、清空配置、软件/固件升级、`Reload Controller`、`Restore Configuration`、改删管理员密码等由代码级硬拦截；所有操作记录至 `logs\web_*.log`。

### PuTTY / MobaXterm

已自动检测并在界面提示。PuTTY 无脚本接口（后续版本通过 plink 支持）；
MobaXterm 无法脚本化（后续版本提供“代开窗口”模式）。当前这两类环境请用内置引擎。

---

## 支持的设备与系统

| 类型 | 厂商/系统 | 设备类型标识 | 配置推送方式 |
|---|---|---|---|
| 路由器/交换机 | Cisco IOS / IOS-XE / NX-OS / ASA（ASR 1000 / Cat 8000 / Cat 9000 / Nexus 9K/7K） | `cisco_ios` `cisco_xe` `cisco_nxos` `cisco_asa` | `configure terminal` … `end`（支持 MPLS/L3VPN/TE/SR/VPLS/VPWS/EVPN/VXLAN/H-QoS） |
| | Cisco IOS-XR（ASR 9010 / ASR 9910 / NCS 5000/5500/540/5700 / 8000 · BNG/CGN/PE/P） | `cisco_xr` | 两阶段提交，退出前自动 `commit`（提交失败自动回显 `show configuration failed`；放行 `admin show ...` 只读巡检；全覆盖 BNG/CGN/MPLS/SRv6/SR-TE Policy/VPLS/VPWS/EVPN/H-QoS） |
| | 华为 VRP（V5：AR / S5700 / S6700 / S7700 / S12700 / ATN） | `huawei` | `system-view` … `return`（支持 MPLS/L3VPN/TE/VPLS/VPWS/VXLAN/MQC & H-QoS） |
| | 华为 VRP V8（ME60 / NE40E / NE8000 / NE5000E / CE6800-16800 · BNG/CGN/PE/P/DC） | `huawei_vrpv8` | 两阶段提交，自动 `commit` 后 `return`（全覆盖 BNG/CGN/MPLS/L3VPN/TE/SR/SRv6/SR-TE Policy/VPLS/VPWS/EVPN/VXLAN/H-QoS） |
| | Nokia SR OS（7750 SR / 7950 XRS / 7250 IXR / 7705 SAR · PE/P/CE） | `nokia_sros` | 自动适配 MD-CLI（`edit-config exclusive` + `commit` + `admin show configuration`）与 Classic CLI（`configure` + `admin display-config`），放行 `info`/`admin show`/`oam` 只读检测，保存 `admin save` |
| | H3C / HP Comware（CR16000 / CR19000 / SR8800 / S6800 / S9800 / S12500） | `hp_comware` | `system-view` … `return`（支持 MPLS/L3VPN/TE/SR/SRv6/SR-TE Policy/VPLS/VPWS/EVPN/VXLAN/H-QoS） |
| | Juniper Junos（MX / PTX / ACX / QFX / EX） | `juniper_junos` | `set` 格式，自动 `commit`（支持 MPLS/L3VPN/RSVP-TE/SR/SRv6/SR-TE/VPLS/VPWS/EVPN/VXLAN/H-QoS） |
| | 锐捷 RGOS（RG-N18000 / RG-RSR77 / RG-S6500 / RG-S6900） | `ruijie_os` | `configure terminal` … `end`（支持 MPLS/L3VPN/TE/SR/SRv6/VPLS/VPWS/EVPN/VXLAN/H-QoS） |
| | Arista EOS / Aruba AOS-CX / HP ProCurve / Dell OS10 | `arista_eos` `aruba_aoscx` `hp_procurve` `dell_os10` | 类 Cisco 配置模式（支持 EVPN/VXLAN/MPLS/SR-TE/QoS） |
| | 中兴 ZXROS（ZXR10 M6000-S / T8000）/ 迈普 | `zte_zxros` `maipu` | 类 Cisco 配置模式（支持 MPLS/L3VPN/TE/SR/SRv6/VPLS/VPWS/EVPN/VXLAN/H-QoS） |
| | Extreme EXOS / MikroTik RouterOS | `extreme_exos` `mikrotik_routeros` | 无配置模式，逐条直接生效（RouterOS 支持 MPLS/VPN/VPLS/VXLAN/Queue Tree H-QoS） |
| | VyOS | `vyos` | `set` 格式，自动 `commit`（支持 `commit-confirm` 防失联提交） |
| 防火墙 | 华为 USG 防火墙（USG6000E / USG6500E / USG9500） | `huawei_usg` | `system-view` … `return`（支持 `HRP_M`/`HRP_S` 双机提示符、`service-manage`、`firewall zone`、`aaa manager-user` 与 Day-0 模板） |
| | FortiGate (FortiOS) | `fortinet` | 完整保留 `config … end` 块 |
| | Palo Alto PAN-OS | `paloalto_panos` | `set` 格式，自动 `commit`（提交超时放宽至 240 秒） |
| | 山石 Hillstone StoneOS | `hillstone_stoneos` | `configure` … `end` |
| | 其他 Netmiko 支持的平台（如深信服等） | 手填 Netmiko `device_type` | 由 Netmiko 驱动进出配置模式；两阶段提交设备需在文件里自带 `commit` |
| OLT 光线路终端 | 华为 OLT (MA5600T / MA5680T / MA5683T / MA5800 SmartAX) | `huawei_olt` | 自动 `enable` + `undo smart` / `infoswitch cli OFF` / `scroll`，`config` … `return`，备份 `display current-configuration`，保存 `save`（SSH / Console 串口 / SecureCRT 全支持） |
| | 中兴 OLT (ZXA10 C300 / C320 / C600 / C620 / C650 / C680) | `zte_olt` | `configure terminal` … `end`，备份 `show running-config`，保存 `write`（自动区分 C300/C320 与 C600/C650 Titan 语法） |
| | 烽火 OLT (AN5516 / AN6000) | `fiberhome_olt` | `configure terminal` … `end`，备份 `show running-config`，保存 `write` |
| | 诺基亚 / 阿尔卡特 OLT (7360 / 7362 ISAM) | `nokia_isam` | `configure` … `exit all`，备份 `info configure`，保存 `admin save` |
| | 博达 / C-Data / VSOL / 瑞斯康达 OLT | `bdcom_olt` `raisecom_ros` | 类 Cisco 配置模式，`configure terminal` … `end` |
| 服务器 | Ubuntu / CentOS / RHEL / Debian 等 | `linux`（选“Linux 服务器”自动隐藏并固定） | 每行一条 shell 命令，非 root 自动 sudo |

> 支持简称：`me60`/`ne40`/`ne40e`/`ne8000`/`ne5000e`/`ce6800`-`ce16800`、`asr9k`/`asr9010`/`asr9910`/`ncs`/`ncs5500`/`ncs540`/`ncs5700`/`cisco8000`、`asr1k`/`cat8000`/`cat9k`/`n9k`/`nexus`、`sros`/`nokia`/`7750`/`7750sr`/`7950xrs`/`7250ixr`、`mx`/`mx480`/`mx960`/`ptx`/`acx`/`qfx`、`cr16000`/`cr19000`/`sr8800`/`s12500`、`m6000`/`t8000`/`zxr10`、`n18000`/`rsr77`、`7280r`/`7800r`、`olt`/`ma5800`/`ma5680`/`smartax`、`c300`/`c320`/`c600`/`c650`/`zxa10`、`fiberhome`/`an5516`/`an6000`、`isam`/`nokia_olt`、`bdcom`/`cdata`/`vsol`、`raisecom`、`xr`/`iosxr`、`vrpv8`、`arista`/`eos`、`panos`/`paloalto`、`mikrotik`、`zte`、`hillstone`、`h3c`、`vrp`、`junos`、`ruijie`、`fortigate` 等。SSH 留空可自动识别 Cisco IOS/XE/XR/NX-OS/ASA、华为 VRP/VRP V8/OLT、Nokia SR OS、H3C、锐捷、Junos、Arista、中兴 ZXROS/OLT、烽火 OLT、博达 OLT、瑞斯康达、迈普、山石、VyOS、FortiGate、MikroTik 与 Linux，其余回退 Netmiko 全量探测。
>
> 限制：SecureCRT 通道暂不支持 MikroTik 与 Linux（请用内置引擎）；FortiGate 无会话级关闭分页命令，串口/SecureCRT 下超长输出可能出现 `--More--`。以上均为离线模拟测试，尚未在各厂商实机上逐一验证。

Linux 服务器支持：发行版自动识别（apt/dnf、netplan/NetworkManager 等按实际系统生成命令）、
非 root 账号自动套 sudo、配置变更前在设备上留时间戳副本（`xxx.netpilot.bak.时间戳`）。

### Web 管理页支持预设（防火墙 / 安全设备 / 无线控制器 WLC）

| 分类 | 厂商 / 平台 | 预设标识 | 自动探测默认端口优先级 | 适配说明 |
|---|---|---|---|---|
| 通用 | 通用 Web 设备 (HTTPS/HTTP) | `generic` | `443 / 8443 / 8444 / 4343 / 4433 / 4430 / 4434 / 4443 / 80 / 8080` | 常规 HTTPS/HTTP 管理后台，支持多端口与 HTTP 自动回退 |
| 防火墙 / 安全 | 深信服 AF / AC / NGAF | `sangfor` | `443 / 4430 / 4433 / 8443 / 80` | 穿透多层 `iframe` 与 ExtJS 控件、中文空格按钮 |
| | 华为 USG 防火墙 | `huawei_usg` | **`8443 / 8444`** `/ 443 / 80` | 优先探测 `8443/8444`；支持 `hide_pwd -> platcontent` 密码占位框切换、登录后警告确认与 ExtJS 确认弹窗置顶编号 |
| | 山石 Hillstone StoneOS | `hillstone` | `443 / 4433 / 8443 / 80` | 优先探测 `443/4433`，兼容 ExtJS / Vue 界面与原生确认弹窗接管 |
| | 飞塔 FortiGate (FortiOS) | `fortinet` | `443 / 8443 / 4443 / 80` | 兼容 `secretkey`、Shadow DOM、三段式声明/向导弹窗、FortiToken 2FA 人工接管 |
| | Cisco Firepower (FMC / FTD) | `cisco_fmc` | `443 / 8443` | 兼容初始禁用登录按钮，区分 Save 与 Deploy |
| | Cisco ISE | `cisco_ise` | `443 / 8443` | 兼容 `j_username`、慢重定向轮询与策略集 Save |
| | Palo Alto PAN-OS | `paloalto` | `443 / 8443` | 兼容 ExtJS 下拉/大弹窗与 `id="submit"`，全局 Commit 需人工确认 |
| | Check Point (Gaia / WebUI) | `checkpoint` | `443 / 4434 / 8443` | 兼容 SMB / Quantum Spark `4434` 与 Apply/Publish |
| 无线控制器 (WLC/AC) | Cisco 无线控制器 (WLC 9800 / AireOS) | `cisco_wlc` | `443 / 80 / 8443` | 已在实机 Catalyst 9800-CL 验证自动登录与仪表盘解析；支持 Angular `mat-select`、AireOS HTTP 401 Basic Auth 与原生 `window.confirm` 接管 |
| | 华为无线控制器 (AC / AirEngine) | `huawei_ac` | `443 / 8443 / 80 / 8080` | AC6005/AC6605/AC6508/AC6805/AirEngine 无线业务与 AP 组、自定义下拉与大弹窗 |
| | 锐捷无线控制器 (RG-WS / RG-AC) | `ruijie_wlc` | `443 / 80 / 8443 / 8080` | eWeb / WIS 无线控制器管理界面，支持原生确认弹窗接管 |
| | 华三无线控制器 (H3C WX / Comware) | `h3c_wlc` | `443 / 80 / 8443` | Comware V7 Web 无线服务与 AP 管理，支持自定义下拉与原生确认弹窗接管 |
| | Aruba 无线控制器 (Mobility Controller / Instant) | `aruba_wlc` | **`4343`** `/ 443 / 8443 / 80` | 默认优先探测 `4343` 端口，提示 Pending Changes / Deploy / Save |

---

## AI 模型厂商配置

右上角「⚙ 模型设置」（或直接点击主页顶部「厂商名 · 模型名」胶囊）：

- 预设 9 家厂商模板：Kimi（月之暗面）、DeepSeek、智谱 GLM、通义千问、OpenAI、
  豆包（火山方舟）、硅基流动、OpenRouter、Ollama（本地）
- 均为 OpenAI 兼容接口；选「自定义端点」可接任意兼容服务（含企业内网部署，接口地址需以 `http://` 或 `https://` 开头）
- 填入 Key 后可「拉取模型」在线列出该 Key 可用的模型，既可从下方弹出的下拉框直接选择，也可在模型输入框中通过候选列表补全；已配置过的厂商可直接切换模型无需重复输入 Key
- 「连通性测试」验证 Key + 模型可用；「保存并设为默认」生效
- **多厂商切换与管理**：已配置列表绿色高亮当前默认厂商（`✔ 当前默认`），点击任意已保存厂商右侧的「设为默认」即可即时同步主页胶囊（显示「厂商名 · 模型名」）与下方模板；支持一键「删除」不再使用的厂商（删除默认项时优先切换到剩余同时具备 Key 和模型的完整配置）；保存/拉取/测试前自动校验 API Key 仅含可见 ASCII 字符（防止误复制空格/换行/中文引发请求头编码报错）；若本机设置了环境变量 `NETPILOT_LLM_KEY`，弹窗顶部会自动弹出黄色覆盖提醒
- 配置以原子写入方式保存在本地 `llm_config.json`（exe 同目录 / 源码目录），不上传；Windows 下 API Key 自动通过系统 DPAPI（`CryptProtectData` / `CryptUnprotectData`，绑定当前 Windows 用户）加密存储，启动 Web 服务时自动将旧明文配置升级为 `dpapi:` 密文；列表脱敏展示 Key（8 位及以内统一隐藏为 `****`）

限速与容错说明：免费/低档账号常见 RPM 限制（如 Kimi RPM=3），程序遇到 429 限速或 502/503/504/网络瞬断会自动退避重试（遵循 `Retry-After`；期间可点「■ 停止任务」中止当前轮次并保持设备连接，或点「断 开」立即释放会话），属正常现象。

---

## 安全机制

1. **危险命令与高危网页操作硬拦截**：`reload` / `reboot` / `shutdown` / `erase` / `format` / `delete flash:` / `commit replace`、系统安装/启动项切换命令（`install activate/all/rollback/remove`、`install add ... activate`、`startup system-software`、`request system software add|rollback|delete|in-service-upgrade`、`load packetfile`，仅允许通过隔离的「⬆ 系统升级」状态机人工解锁）、运营商与骨干网整机破坏命令（`cut access-user all`、`clear subscriber session all`、`reset bgp/mpls ldp all`、`clear [ip] bgp [af] *|all`（放行 `soft` 软刷新与单邻居重置）、`clear mpls ldp neighbor *|all`、`reset board/slot/card/mpu/lpu`、`hw-module ... shutdown/reset/reload/power-off`、`clear card`、OLT `clear configuration`（放行 VRP V8 `clear configuration candidate`））及 Web 端重启/关机/恢复出厂/清空配置/升级固件/改删管理员密码等，程序直接拒绝执行（AI 与在线微调均无法绕过）
2. **只读/配置分类器与防挂死保护**：AI 把配置命令伪装成只读命令时会被识别拦截；Linux 下拦截 `ss -K/--kill` 强杀连接、`systemctl` 带值参数子命令绕过，以及 `tail -f` / `journalctl -f|--follow=` / `dmesg -w` / `docker logs -f|--follow=` / 无 `--no-stream` 的 `docker stats` 等无限流式阻塞命令，并对无 `-c` 的 `ping`/`ping6` 自动补 `-c 4`；Web 端复选框、单选框、ARIA 开关与提交按钮均强制人工确认，无法借登录放行规则绕过
3. **配置前置校验、确认闸门与微调复检**：`ai_loop()`、Web/CLI 手动直连、导入配置推送与在线微调均执行 `validate_config_lines()` 格式校验（自动拦截 Junos/PAN-OS/VyOS 花括号块、多行 `banner`/`header` 与 Linux heredoc）；任何配置下发前必须人工点击确认；可「跳过」或「✎ 编辑」在线微调，微调后的配置行仍强制复检 `classify()` 高危命令闸门；「保存启动配置」与 Web 写操作使用只读确认卡片，不允许篡改为任意命令
4. **变更前自动备份与两阶段提交 / 防失联保护**：网络设备每次下发配置块前自动备份 running-config（Nokia SR OS 自动区分 MD-CLI `admin show configuration` 与 Classic CLI `admin display-config`）；Linux 备份涉及的配置文件（在线修改路径后自动补备份）；两阶段提交设备（IOS-XR / VRP V8 / Junos / Nokia SR OS / PAN-OS / VyOS）自动 `commit`（支持勾选限时防失联提交 `commit confirmed` / `commit trial` / `commit-confirm` 且自动剥离配置块内附带裸 `commit` 防绕过，并可一键固化或通过确认闸门执行 `abort trial` / `commit confirmed cancel` / `rollback 1 + commit` 立即取消试跑），IOS-XR 普通或试跑提交失败均自动回显 `show configuration failed`，华为 VRP V8 提交失败或中途中断均自动执行 `clear configuration candidate` 防退模卡死
5. **审计日志与会话报告**：完整记录会话全过程（含编辑微调 `[USER-EDITED]`、快捷保存 `[SAVE]`、任务中止 `[TASK-CANCELLED]` 与部分下发 `[CONFIG-PARTIAL]`），可追溯；支持一键导出 Markdown 会话交付报告
6. **AI 指令约束**：系统提示词禁止 AI 修改登录账号密码、禁止保存配置（除非用户明确要求）；Web 密码仅经 `{{PASSWORD}}` 占位符本地替换且日志脱敏为 `******`，绝不上云
7. **本机访问、CSRF 防护与凭据保护**：Web 服务仅监听 `127.0.0.1`，`TrustedHostMiddleware` 兼容 `[::1]`，全部 `POST/PUT/PATCH/DELETE` 写接口强制校验 `Origin`、`Sec-Fetch-Site` 与 `Content-Type: application/json` 阻断跨站简单请求，且修改模型厂商 `base_url` 时强制重填 API Key 防密钥外泄；常用设备 `devices.json` 绝不保存密码、特权密码或跳板机密码；`llm_config.json` 在 Windows 下以 DPAPI 加密存储 API Key

---

## 备份与审计

```
backups\   # 配置备份与割接快照索引:  主机名_IP_时间戳.cfg、cutover_snapshots.json (零密码)
records\   # 命令记录与巡检/预检/割接/升级报告:  主机名_IP_时间戳.txt/.cfg、inspect_*.md、batch_*.md、upgrade_*.md
logs\      # 审计日志:  agent_IP_时间戳.log (CLI/SSH/串口)、web_IP_时间戳.log (Web 管理页)、batch_*.log (批量运维)、upgrade_*.log (系统升级脱敏日志)
```

界面左下角支持**点击文件名弹窗在线预览**（2 MB 有界读取防大文件占内存）、点击 `⬇` 下载以及两份备份的**行级红绿 Diff 对比**，顶部栏支持一键导出 Markdown 会话交付报告；命令行模式下保存在运行目录同名文件夹。

---

## 本次优化与回归测试

### 安全与核心逻辑

- 收紧 Linux 只读命令分类：命令拼接、重定向、后台执行和命令替换必须进入配置确认流程；管道仅在所有阶段均为只读时直接执行。
- 堵住只读分类器绕过漏洞：`docker`/`podman` 二级只读子命令仅在首词为管理对象名词（如 `container`/`image`/`compose` 等）时生效，防止 `docker rm ps`、`docker run ls` 等被误判为只读；对带执行或修改能力的 `env`/`mount`/`hostname`/`date`（含 `-s...` 紧贴参数与 POSIX 时间戳设时）/`dmesg`（含 `-Tc`/`-n1` 等组合短参数）/`journalctl` 增加参数校验；网络设备只读前缀增加词边界匹配，并将 `| redirect` / `| tee` / `| append` / `| save` / `>` 等写文件或导出重定向一律归入配置确认；`ip` 禁止 `append`/`prepend`/`up`/`down` 混入只读；`classify()` 内部统一识别发行版别名并扩展 `delete /force flash:...` 拦截。
- 修复 `systemctl status ssh` 等只读查询被误判为配置变更的问题。
- 修复 Linux 非 root 账号 `sudo_wrap()` 缺陷与密码防泄漏：改用 `printf '%s\n'` 配合 `shlex.quote` 经 stdin 传密码，彻底避免 `echo` 解析反斜杠或 `-n`/`-e` 导致 `sudo` 认证失败；命令本身带 `sudo` 前缀或包含重定向/拼接（如 `echo ... > /etc/...`、`cmd1 && cmd2`）时改用 `sudo -S -p '' sh -c ...` 包装；`_send_cmd()` 自动过滤长命令关闭 `cmd_verify` 时远端 PTY 回显的 `sudo -S` 命令行，严防 Linux 明文密码泄漏到界面、审计日志、命令记录或大模型上下文；`run_read()` 同步支持 `sudo` 前缀提权。
- 修复主机名/地址含 Windows 非法文件名字符（如 IPv6 的 `:`、控制符）导致备份与审计日志创建失败的问题；保护 Linux `hostname` 返回空时的索引异常；同一秒内连续备份自动追加随机后缀防覆盖；Linux 备份过滤 `/etc`、`/opt`、`/usr/local` 顶层目录并用 `shlex.quote` 转义路径；连接建立后若初始化失败自动 `disconnect()` 避免句柄与 COM 口泄漏。
- 增强 AI 决策循环健壮性：新增 `parse_ai_step()` 兼容纯 ```` ``` ```` 与大小写 ```` ```JSON ```` 代码块；设置连续无效/高危响应上限（4 次自动中止当前任务），防止异常模型陷入无限循环消耗额度；LLM 请求失败时回滚末尾悬空 `user` 消息，避免严格 OpenAI 兼容接口报 400；超长设备回显（>12,000 字符）在回传 LLM 时做头尾截断防撑爆上下文（界面与审计日志仍保留完整回显）；兼容空白 `NETPILOT_LLM_TEMP` 环境变量；统一 `en-US` 等语言码的英文完成前缀判定；增强 `llm_providers` 与 `LLM.decide()` 对异常 JSON 响应及损坏配置文件的校验。
- 修复 CLI `--type` 参数失效、缺值提示以及 `--llm-add` 复用已保存凭据等问题；CLI 手动模式与交互提示捕获 `Ctrl+C` / `EOF` 优雅退出并保存审计日志。
- 内置引擎和 SecureCRT 通道均改为每个配置块下发前重新备份，不再整个会话只备份一次。
- 修复内置串口引擎完全不可用及非 Cisco 厂商串口崩溃问题：COM 口经 `serial_settings` 传递；针对 Netmiko 4.8.0 仅内置 `cisco_ios_serial` 的限制，华为/华三/锐捷/Juniper 等非 Cisco 设备自动回退复用 `cisco_ios_serial` 底层串口收发，同时保留真实厂商语法用于关闭分页（如 `screen-length 0 temporary`）和进出配置模式（如 `system-view` / `return`）；将 `_serial_wakeup()` 提前至 `ConnectHandler` 建连之前执行，真正解决新设备停留在 Cisco 初始向导 `[yes/no]:` 时的登录卡死问题。
- 完善三种接入方式（网络设备 SSH / Linux 服务器 SSH / Console 串口）的建连逻辑：新增 `IP:端口` 与 `[IPv6]:端口` 自定义 SSH 端口解析（内置引擎与 SecureCRT 通道均生效）；Cisco/锐捷等设备自动传入 `secret` 并在用户视图 `>` 下自动尝试 `enable()`；规范化设备类型大小写并支持 `h3c`/`vrp`/`junos`/`ruijie`/`fortigate` 等常见简称；Linux 服务器模式前端自动隐藏网络设备类型框并固定 `linux`，Linux 备份存在性检查（`test -e`）同步走 `sudo_wrap` 以兼容 root 专属目录；SSH 模式前端校验必填账号，串口模式补充 `19200`/`38400`/`57600` 标准波特率并修正标签提示。
- 优化网络设备 SSH 留空自动识别速度：新增 `fast_autodetect()` 优先用 1~4 条探针命令快速匹配 Cisco IOS/XE/NX-OS/ASA、华为 VRP、华三 H3C/HP Comware、锐捷 RGOS、Juniper Junos、FortiGate 与 Linux（避免 Netmiko 默认 `SSHDetect` 因 `cisco_ios` 置信度 95 而扫描全部 52 个厂商导致 25~30 秒卡顿），未命中再自动回退 Netmiko 全量探测；前端「设备类型」输入框同步提供常见厂商 `<datalist>` 快捷下拉候选。

### SecureCRT 通道

- 就绪判定改为读取屏幕当前行并识别完整提示符（要求首字符为字母/数字，避免误匹配 `###`/`--->` 等横线或 ASCII 画），避免登录 banner 或提示符在 `WaitForString()` 注册前到达时被误判为“未等到提示符”。
- 修复“能登录但执行命令没有输出”及分页卡死问题：同步读取输出后恢复实时绘制，登录后自动关闭分页，并在关闭分页完成后再发送 `@@NK_READY@@` 就绪信号。
- 修复多厂商与特殊输出截断问题：在 JScript 桥中实现 `readUntilPrompt()`，按厂商匹配多提示符结尾（华为/华三 `[">", "]"]` 兼容 `system-view` 的 `[Huawei]`，Juniper `[">", "#"]`，Cisco 及其他设备兼容特权 `#` 与用户模式 `>`），并校验行尾完整提示符格式，避免配置正文含 `#`（如 banner/description）导致备份截断与后续命令串台。
- 修复打包单文件 EXE 时 `scrt_runtime` 误落入 PyInstaller 临时解压目录（`_MEIPASS`）的问题，改为跟随 `BASE_DIR`；运行时 IPC 文件与备份文件追加唯一后缀，避免同秒重连串读旧日志或覆盖备份。
- 凭据含空格或引号时通过 `quoteArg()` 保护 `crt.Session.Connect()` 参数；`@@NK_QUIT@@` 在桥内释放非串口 SSH vty 后立即退出，不再干等 40 秒超时；IPC 投递改用 `Path.replace()` 原子替换，日志尾随改为二进制偏移读取；显式拒绝 Linux 使用 SecureCRT 通道，并关闭 Windows 注册表句柄及失败时的临时桥脚本和审计文件。

### Web 与前端交互

- 修复 WebSocket 断开时后台工作线程永久阻塞在 `inbox.get()` 导致 SSH vty / COM 串口 / SecureCRT 会话与审计文件泄漏的问题：引入 `SessionAborted` 中断机制并在断连后短暂等待旧会话收尾，前端新增「断开 / Disconnect」按钮；每个会话使用独立 `inbox` 并加进程级活动会话锁；当第二个标签页因已有活动会话被拒绝连接时同步下发 `session_closed`，避免该标签页永久卡在“连接中”锁定态。
- 修复 Web 界面原始输出显示 `\x1b[95m` / `[0m` 等 ANSI 颜色转义码的问题：`WebPresenter` 自动剥离 ANSI 控制序列，并统一配置确认提示与中止提示的英文翻译。
- 新增中文 / English 界面切换，选择会保存在浏览器本地，并在新连接时同步给后端和 AI；切换语言时同步刷新本机终端提示与按钮文案。
- 新增真实的 `session_ready` 事件，区分“连接中”和“已连接”，连接成功后才允许提交需求；会话结束或断连时同步清除输入框高亮并禁用残留的确认/提问卡片，防止旧卡片误提交到新会话。
- 修复前端若干交互缺陷：修复「拉取模型」后下拉框因 CSS `#modelSelectWrap { display: none }` 与 `sel.style.display = ""` 冲突而始终不显示的 Bug，同时为 Model 输入框补充 `<datalist>` 候选与弹窗按钮防挤压换行；拉取模型或连通性测试保存配置后实时刷新已配置列表与顶部状态条，空模型名测试前显式校验；消除点击「跳过」时重复输出两次提示的问题；切换模型厂商模板时正确重置/回填配置并支持已配置厂商不重填 API Key 直接更新模型；串口模式对 `deviceType` 去首尾空格；环境变量配置的 LLM 同步显示在顶部状态条；HTTPS 场景自动切换 `wss://`；使用递增 ID 避免确认/提问卡片冲突。
- 加强备份/日志下载路径校验，以及文件列表、串口列表和模型列表的 HTML 转义。

### 测试与打包

- 新增 `.txt` / `.cfg` 配置文件导入与安全推送功能：支持 Web 底部栏一键导入（中英双语）与 CLI `:push <路径>`，按厂商智能过滤外层模式进出包装（Cisco 剥离 `conf t`/`end`、华为/华三剥离 `system-view`/`return`、Junos 剥离 `configure`/`commit`/`exit`、FortiGate 保留 `config ... end` 块结尾不误删）、强校验高危命令黑名单、拦截多行 `banner` 与 Junos 花括号层级格式（需 `display set` 格式）、先自动备份再弹出可滚动的紫色确认卡片人工确认下发；Junos 在内置 SSH、串口回退与 SecureCRT 三通道均会在退出配置模式前自动 `commit`（避免未提交变更被丢弃）；下发后自动扫描各厂商设备回显报错行（Cisco/华为/华三/Junos/FortiOS/Linux）并给出“尚未保存到启动配置”提示；顺带修复了确认卡片 `.confirm-card .lines` 缺少 `white-space: pre-wrap` 导致多行配置折行显示的问题。导入文件编码自动识别：优先 UTF-8（含 BOM），失败回退 GBK（中文 Windows 记事本默认 ANSI 编码），避免中文 `description` 乱码下发；Linux 目标按「每行一条独立命令」下发，不支持跨行脚本结构（`if/fi`、heredoc、`\` 续行）。
- 二轮审查新增修复：
  - **WebSocket 输入错位**：`WebPresenter.deliver()` 仅在引擎正在等待该类型输入（需求 / 提问应答 / 配置确认）时才接收消息，修复确认阶段误收新需求或文件推送导致会话抛异常、重复点击残留消息被下一轮当成需求等问题。
  - **跨站劫持与 DNS rebinding 防护**：WebSocket 校验 `Origin`（仅本机页面），HTTP/WS 增加 `TrustedHostMiddleware`（仅 `127.0.0.1` / `localhost` / `::1`），防止用户浏览器中的恶意网页驱动本地 NetKnife 连设备或消耗 LLM 额度。
  - **端口占用**：默认端口被占用（如已开着另一个 NetKnife）时自动顺延到下一个空闲端口，不再让浏览器误打开旧实例。
  - **Linux 提权密码防泄漏**：登录后自动执行 `unset HISTFILE; set +o history`，避免 `sudo -S` 经 stdin 传入的密码明文落入远端 `~/.bash_history`。
  - **配置文件防损坏**：`llm_config.json` 改为临时文件 + 原子替换写入，崩溃/断电不会丢失已配置的 Key；前端文件列表刷新失败不再抛未处理异常。
- 最新审查优化：
  - **LLM 429 限速等待可即时打断**：`WebPresenter.sleep_interruptible()` 改用事件等待替代固定 `time.sleep()`，限速退避期间点击「断开」或关闭页面可立即释放会话，不再干等最长 60 秒；同时优先遵循服务端返回的 `Retry-After` 响应头，并对非数字 `NETPILOT_LLM_TEMP` 给出明确报错。
  - **前端模型设置异常兜底**：为设置弹窗内所有接口请求补充 `try/catch`，服务重启或网络异常时不再出现“拉取中/测试中”永久卡住。
  - **清理死代码**：移除 `netknife_web.py` 未使用的 `ConnectCheck` 模型。
- 配置推送多厂商适配增强：
  - **两阶段提交厂商不再静默丢失变更**：此前 Cisco IOS-XR、华为 VRP V8、Palo Alto PAN-OS、VyOS 未内置知识库，配置只写入 candidate 未 `commit`，且备份命令错误套用 Cisco `show running-config`；现统一纳入 `COMMIT_VENDORS`，内置 SSH、串口回退与 SecureCRT 三通道均在退出配置模式前自动 `commit`（文件自带 `commit` 不重复提交，提交失败计入回显报错）。
  - **新增厂商知识库**：Arista EOS、Aruba AOS-CX、HP ProCurve、Dell OS10、中兴 ZXROS、迈普、山石 StoneOS、Extreme EXOS、MikroTik RouterOS，补齐备份/保存命令、退出命令、关闭分页命令与常用简称；未内置的 Netmiko 平台连接时给出明确提示。
  - **导入文件更健壮**：自动跳过 `show running-config` / `display current-configuration` 导出头（`Building configuration...`、`Current configuration :`、`version 15.2` / `7.1.070` / `ASA Version` 版本头、IOS-XR 时间戳行；保留 `router rip` 的 `version 2`）及 ASA `:` 注释行；PAN-OS/VyOS 同 Junos 一样强制 `set` 格式；新增拦截华为/华三多行 `header ... information` 横幅与 Linux 跨行脚本（`<<EOF` / `\` 续行）；内置引擎下发超过 20 行的大配置文件时自动按每 20 行分段推送，实时刷新进度百分比、当段设备回显与底部状态栏（保留子视图上下文且段间支持随时中断；中途中断或报错时提示已生效行数，两阶段提交厂商明确提示尚未 `commit`，并将已下发部分写入审计日志 `[CONFIG-PARTIAL]` 与命令记录）；报错超过 5 处时提示查看上方回显或审计日志；回显报错识别新增 IOS-XR 提交失败、PAN-OS、MikroTik、山石等格式。
  - **安全闸门补强**：新增封禁 MikroTik `reset-configuration`、PAN-OS `request restart`、IOS-XR `commit replace`、FortiOS `execute factoryreset/shutdown`、EXOS `unconfigure switch`；MikroTik `/... print`、`/export` 识别为只读。
  - **SecureCRT 通道修正**：ASA 改用 `terminal pager 0`、FortiOS 不再发送无效的 `terminal length 0`；`commit` 命令读取超时放宽到 240 秒；支持 `$` 结尾提示符（VyOS）。
- 内置 SSH 模块审查优化：
  - **建连更稳、报错更清晰**：SSH 建连/认证/Banner 超时放宽到 20/30/30 秒，适配远端 TACACS+/RADIUS 慢认证与广域网老设备；Netmiko/Paramiko 冗长英文异常转换为「认证失败 / 连接超时 / 连接被拒绝 / 算法协商失败」等可操作提示（Web 英文界面同步翻译）。
  - **设备类型拼写预检**：手填了 Netmiko 不支持的类型时，连接前立即提示并给出相近候选（如 `cisco_iso` → `cisco_ios`），不再输出整屏驱动列表。
  - **MikroTik 自动识别**：留空设备类型时新增 `/system resource print` 探针（Netmiko 自带 52 平台自动识别不含 MikroTik）。
  - **主机名解析修正**：新增 `hostname_from_prompt()`，正确解析 `<HUAWEI>`、`[~CE6850]`、`RP/0/RSP0/CPU0:XR1#`、`admin@J1>`、`[admin@MikroTik] >`、`FGT60F (root) #` 等提示符（原先华为会残留 `<`），备份/记录文件命名更规范。
  - **安全闸门补强**：`diagnose` / `test` / `check` / `verify` 类命令若带 `clear`、`kill`、`reset` 等动词（如 FortiOS `diagnose sys session clear` 会清空全部会话）改为需人工确认；封禁 Cisco `test crash`；串口后缀类型（如 `mikrotik_routeros_serial`）按真实厂商规则分类。
  - **AI 提示词按厂商区分**：此前统一要求“不要包含 `config ...` 本身”，会误导 AI 省略 FortiOS 的 `config ... end` 块；现按无配置模式 / 两阶段提交 / 常规配置模式 / Linux 分别给出下发规则。
- Web 界面交互优化：
  - **AI 思考中 / 命令执行中实时状态指示**：新增输出流底部动态状态栏（`#busyBar`），带旋转加载环与实时耗时计时器，自动随连接中、AI 思考中、命令执行中（含命令预览）、AI 分析回显中、配置下发中切换并支持中英文双语；左侧连接点增加呼吸灯动画（黄色连接中 / 青蓝执行中 / 绿色空闲），未连接或忙碌时同步置灰禁用「发送」和「导入配置推送」按钮。
  - **终端流与表单体验升级**：防拉回智能滚动（向上翻看日志时暂停自动滚底，右下角浮现「↓ 回到底部」按钮）；命令与设备回显块悬停一键「复制」；顶部栏展示当前连接目标并提供「清屏」；首屏提供三步快速引导与可点击示例提示词；模型设置弹窗支持右上角 `×` 与 `Esc` 关闭，登录表单支持 `Enter` 直接连接，密码与 API Key 支持显示/隐藏切换；补充独立用户消息气泡（`.ev.user`）、暗色滚动条、英文自然折行与窄屏响应式适配。
  - **后端细节加固**：SSH 建连默认启用 `keepalive=30` 防空闲断连；移除建连参数中的 `read_timeout_override=90`（避免 Netmiko 4.8 将显式传入的 180 秒串口/备份与 240 秒提交超时反向覆盖回 90 秒），Linux 登录后探针命令显式设定 30 秒超时；新增 `_handle_device_error()` 单条设备命令异常容错（命令读超时或分段下发异常时若连接仍存活，自动发送 `Ctrl+C` + 清空缓冲并尝试安全退出配置模式回到特权视图，不再强制结束整个会话，记录 `[DEVICE-ERROR]` 并反馈给 AI/用户继续排查；仅在连接确实断开时终止会话）；两阶段提交厂商无论配置行数多少均提示「正在提交配置 (commit) ...」，且 `commit` 发生超时/传输异常时记录 `[CONFIG-PARTIAL]` 并尝试安全退出配置模式；Linux 配置推送同步支持中途即时响应断开、串口 180 秒超时与 `[CONFIG-PARTIAL]` 留痕；AI 提问空回答自动补占位文本防严格接口 400；备份超时放宽至 SSH 180 秒 / 串口 240 秒，串口只读与配置段超时放宽至 180 秒，内置引擎 `commit` 超时放宽至 240 秒，超过 75 字符的超长命令（含 Linux `sudo` 拼接命令）自动关闭 `cmd_verify` 避免 80 列终端/PTY 折行导致批量刷 ACL/策略误超时；SecureCRT 通道单命令超时 SSH 90 秒 / 串口 180 秒、备份超时 SSH 180 秒 / 串口 240 秒、Python 侧同步按命令超时 +30 秒等待，串口登录先校验 `isPromptLine()` 避免被 banner 中的 `#`/`>`/`]` 误触发 55 秒冻结、`readUntilPrompt()` 兼容纯 `\r` 断行、建连中途取消时向常驻桥投递退出信号，`isPromptLine()` 兼容华为 VRP V8 的 `[~HUAWEI]` / `[*HUAWEI]` 提示符，`ScrtSession.run_config()` 对齐中断检查与 `[CONFIG-PARTIAL]` 留痕；`classify()` 仅对 Linux 剥离 `sudo` 防网络设备误判只读；CLI `--llm-*` 统一短密钥脱敏、接口协议校验、`--llm-test` 校验已选模型并补充 `--llm-delete`；新增 `requirements.txt`、`build_exe.bat` 与 `.gitignore`；新增 `DELETE /api/llm/{pid}` 与前端模型删除按钮（删除当前默认厂商时自动切换剩余厂商）；`POST /api/llm/use/{pid}` 忽略纯空白模型名并拒绝将未选模型的自定义端点设为默认；建连过程中点击「断开」时立即中止并关闭连接，不再短暂闪烁「已连接」状态；前端 WebSocket 断开后自动退避重连（单次断线仅提示一次防刷屏，保留屏幕历史日志）；`fetch_models()` 拉取模型失败时直接透传上游状态码与错误正文；新增 `_trim_messages()` 长会话 LLM 上下文自动裁剪（预算 60,000 字符，按完整 `user/assistant` 轮次淘汰最早历史，始终保留 `system` 提示词与最新请求，防止长排障会话触发上下文超限）；`LLM` 改用 `requests.Session()` 复用 TLS 连接并将 `502/503/504` 与网络瞬断纳入可中断退避重试（会话退出自动关闭释放连接）；`scrt_bridge.py` 新增 `cleanup_runtime_files()`，启动 SecureCRT 会话时自动清理 `scrt_runtime/` 中超过 7 天的陈旧日志与残留临时文件，并将 `_wait_marker()` 轮询改为可中断等待（点击「断开」可立即释放会话，不再干等超时）；前端在弹出确认/提问卡片期间自动禁用「清屏」防止误删交互卡片导致会话卡死；修复多厂商 `set` 格式校验与 MikroTik SecureCRT 拒绝提示的英文翻译缺失；API Key 脱敏不再暴露短密钥全文（8 位及以内显示 `****`，长密钥首尾各保留 4 位）；自定义接口地址强制校验 `http://`/`https://` 协议；`llm_config.json` 原子保存改用独立临时文件并清理残留；`--port` 参数增加合法范围校验；首页响应补充 `Cache-Control: no-store` 防止升级 EXE 后浏览器命中旧缓存；`/api/llm` 及串口/备份/记录/日志列表请求同步禁缓存，前端 `esc()` 补齐单双引号转义防属性逃逸，主页模型胶囊改为显示「厂商名 · 模型名」（未选模型时显示非绿灯提示）并支持点击直达设置，多厂商切换时高亮当前默认项、联动表单模板与即时刷新主页胶囊，且在 `NETPILOT_LLM_KEY` 环境变量覆盖时给出醒目提示。
- 新增 8 项现场运维功能与安全增强：
  - **独立特权密码（Enable Secret）**：支持在 Web 表单与 CLI（`NET_SECRET`）指定独立于登录密码的 enable 特权密码（留空沿用登录密码），内置引擎与 SecureCRT 通道均在 `enable` 失败仍停留在 `>` 用户视图时给出明确告警。
  - **Web 端手动直连模式（含类 SecureCRT `Tab` 补全 & `?` 实时帮助）**：无需配置 LLM API Key 即可在无外网内网机房直连设备执行命令、推送 `.txt`/`.cfg` 配置、触发自动备份/确认闸门与命令记录导出；内置 **混合式 CLI 自动补全**：输入时 0 ms 匹配按厂商本地命令词库与当前标签历史（支持 `sh ip int br` / `dis bgp p` 等缩写匹配），按 **`Tab`** 向内置引擎直连设备发送 `<前缀>\t` 实时补全真实命令/接口/VRF 并在读取后立即 `Ctrl+U`/`Ctrl+C` 清行（绝不执行），输入 **`?`** 或点击 **`?`** 按钮可实时查询设备原生语法帮助并浮窗展示。
  - **常用 / 最近设备清单**：通过 `/api/devices` 本地保存非敏感连接元数据（`devices.json`，严禁保存密码/特权密码），一键回填表单或删除，连入成功后自动加入最近列表。
  - **「停止当前任务」按钮**：AI 思考、限速退避或连续多步排障期间可随时点击「■ 停止任务」即时打断当前轮次而不中断设备 SSH/串口会话，清理悬空对话并可继续输入新需求。
  - **待确认配置在线微调**：紫色确认卡片支持「✎ 编辑」直接修改配置行后再下发，后端强制复检 `classify()` 高危命令闸门并记录 `[USER-EDITED]` 审计日志。
  - **快捷备份 / 保存配置 + 在线预览 + 行级 Diff**：顶部流栏新增「💾 备份」与「📌 保存配置」（零 Token 消耗，保存走确认闸门并支持串口/SecureCRT 自动应答 `[Y/N]`）；侧边栏备份/记录/日志支持 `/api/view` 弹窗在线预览与 `/api/diff` 两份备份红绿行级对比。
  - **Windows DPAPI 加密存储 API Key**：`llm_providers.py` 在 Windows 下通过内置 `ctypes` 调用 `CryptProtectData` / `CryptUnprotectData` 加密持久化 `llm_config.json` 中的 `api_key`（绑定当前系统用户，启动时自动将旧明文升级为密文）。
  - **超长回显自动折叠 + 导出会话报告**：超过 40 行的 `.ev.output` 回显自动折叠并支持一键展开/收起；顶部流栏支持一键导出完整 Markdown 会话交付报告（含 AI 推理、命令与回显）。
- 新增 **Web 管理页设备通道**（`web_device.py`）：复用本机 Edge/Chrome（CDP 协议，零额外第三方依赖，`NetKnife.exe` 体积基本不变），内置 **防火墙/安全设备**（深信服 `443/4430/4433/8443`、华为 USG `8443/8444`、山石 `443/4433/8443`、飞塔 `443/8443/4443`、Cisco Firepower、Cisco ISE、Palo Alto、Check Point `443/4434/8443`）与 **无线控制器 WLC/AC**（Cisco WLC 9800/AireOS、华为 AC/AirEngine、锐捷 RG-WS/AC、华三 H3C WX、Aruba 默认 `4343`）共 14 类预设及默认端口并行自动探测与多端口/HTTP 回退；支持跨多层 `iframe` 与 Shadow DOM 编号语义 DOM 快照（兼容纯文本大模型、ExtJS/jQuery/Angular/Vue 初始禁用按钮、`j_username`/`secretkey` 与中文空格按钮）+ 建连无验证码自动代填登录与 HTTP 401 Basic Auth 认证头注入（支持重型 SPA 首页等待、多密码框改密页保护与原生 `alert` 防卡死）+ 可选视觉截图（模型不支持图片时自动降级纯文本）、`{{USERNAME}}`/`{{PASSWORD}}` 凭据本地替换防密码上云、验证码/MFA 人工接管协作、Web 写操作确认闸门与高危按钮硬封禁、`/api/browsers` 检测与常用设备保存。
- 新增 **OLT 光线路终端完整支持（SSH + Console 串口 + SecureCRT）**：内置华为 OLT（`huawei_olt`：MA5600T/MA5680T/MA5683T/MA5800 SmartAX）、中兴 OLT（`zte_olt`：ZXA10 C300/C320/C600/C620/C650/C680）、烽火 OLT（`fiberhome_olt`：AN5516/AN6000）、诺基亚 ISAM（`nokia_isam`：7360/7362）与博达/C-Data/VSOL/瑞斯康达（`bdcom_olt`/`raisecom_ros`）共 6 类 OLT 知识库与常用型号别名；华为 OLT 登录后自动免密 `enable`，串口预唤醒与 SecureCRT 通道原生兼容 `>>User name:`（带空格）与 `YES/NO` 提示并自动补发 `undo smart` / `infoswitch cli OFF` / `scroll` 防 `{ <cr> }:` 二次回车与刷屏告警卡死、退出自动应答 `Are you sure to log out? (y/n)`；中兴 OLT 提示词自动引导先区分 C300/C320 与 C600/C650 Titan 语法；安全闸门新增封禁 `reset board` / `board reset` / `clear configuration` / `load packetfile`。
- 新增 **运营商级 BNG / CGN 专项增强（华为 ME60 / NE40E + Cisco ASR 9010 / ASR 9910 / NCS）**：新增 `me60`/`ne40`/`ne40e`/`ne8000` 与 `asr9k`/`asr9010`/`asr9910`/`ncs`/`ncs5500`/`ncs540`/`ncs5700` 别名及前端下拉提示；硬封禁整机用户掉线与板卡复位高危命令（`cut access-user all`、`clear subscriber session all`、`reset slot/mpu/lpu`、`hw-module ... shutdown/reset/reload/power-off`）；Cisco IOS-XR 下放行 `admin show ...` 为只读命令，且 `commit` 失败时自动回显 `show configuration failed` 精准定位错误行；AI 提示词补充华为 ME60/NE40E 与 Cisco ASR9k/NCS 的 BNG/CGN 巡检与依赖配置指引。
- 新增 **全主流厂商核心路由（PE/CE）与交换机承载网协议全栈支持（MPLS / MPLS VPN / MPLS-TE / SR / SRv6 / SR-TE Policy / VPLS / VPWS / EVPN / VXLAN / H-QoS）及 Nokia SR OS 完整适配**：新增 `nokia_sros`（7750 SR / 7950 XRS / 7250 IXR，自动兼容 MD-CLI 与 Classic CLI 备份/提交/退出，放行 `info`/`admin show`/`admin display-config`/`oam` 只读诊断与 `TiMOS` 快速识别）及主流核心设备别名（NE5000E/CE6800-16800/S12700、ASR1K/Cat8K/Cat9K/Nexus9K/Cisco8000、Juniper MX/PTX/ACX/QFX、H3C CR16K/19K/SR8800/S12500、Arista 7280R/7800R、锐捷 N18000/RSR77、中兴 M6000/T8000 等）；骨干网安全闸门新增硬封禁全量 BGP/LDP 硬重置与线卡复位（`reset bgp all`、`reset mpls ldp all`、`clear [ip] bgp [af] *|all`（放行 `soft` 软刷新与单邻居重置）、`clear mpls ldp neighbor *|all`、`clear card <n>`、`admin shutdown`）；为全部 15 类核心路由/交换机厂商注入分层依赖指引（Underlay → 隧道层 → 业务控制面 → 接入与 H-QoS）及各厂商专属 CLI 语法要点。
- **全项目深度审计加固（两轮专项收口）**：
  - 华为 VRP V8（ME60/NE40E/CE）在 `commit` 失败或配置段中途异常时自动执行 `clear configuration candidate` 清理候选配置再退模，彻底避免 `return` 触发 `[Y/N/C]` 交互卡死，并将 `clear configuration` 封禁精准收窄为放行 `clear configuration candidate`；
  - `ai_loop()` 在下发配置前新增 `validate_config_lines()` 校验，提前拦截 Junos 花括号块、多行 `banner`/`header` 与 Linux heredoc 并引导 AI 改写为合法格式；CLI 手动模式 `manual_loop()` 对齐全厂商配置入口（`sys` / `configure` / `edit-config exclusive` 等）；
  - `detect_config_errors()` 新增识别 Cisco IOS-XR（`!! SEMANTIC ERRORS:`、`!! SYNTAX/AUTHORIZATION ERRORS:`、`!!%`）与 Nokia SR OS（`MINOR:`、`MAJOR:`、`CRITICAL:`）报错行；
  - Nokia SR OS 完善 SecureCRT 与串口回退兼容：`isPromptLine()` 支持 `*A:PE1#`、退出改为 `logout`、串口回退按提示符自动区分 MD-CLI（`edit-config exclusive` + `commit` + `quit-config`）与 Classic CLI（`configure` + `exit all`）；
  - Linux 只读分类拦截无限流式跟踪命令（`tail -f`/`-F`、`journalctl -f`、`dmesg -w`、`docker logs -f`、无 `--no-stream` 的 `docker stats`），并在 `run_read()` 中为不带 `-c` 的 `ping`/`ping6` 自动限包 `-c 4`；
  - Web 通道加固：断开会话（`SessionAborted`）与停止任务（`TaskCancelled`）均自动取消浏览器原生 `confirm`/`prompt` 防假死；`CDPClient.call()` 与 `web_ai_loop()` 预检异步延迟弹出的原生确认框（如 `setTimeout(() => confirm(...))`），杜绝 10 秒超时空快照；复选框/单选框/ARIA 开关确认检查提前至登录放行之前，且收紧 `Enter` 匹配防止 `"Allow SSH Login"` 开关或 `"Enter Maintenance Mode"` 按钮绕过确认；`<select>` 下拉框改为两阶段匹配（全局精确匹配优先，防止 `["untrust1", "trust1"]` 选 `trust1` 时被子串误选成 `untrust1`）；`setNativeValue` 兼容 `contenteditable` 富文本控件；`_detect_http_basic_auth()` 改用 `stream=True` 且有界读取 4 KB；前端确认/提问卡片 `answerConfirm()`/`answerAsk()` 增加防连点守卫；`parse_ai_step()` 兼容推理模型 `<think>` 块与围栏前后说明文本；复用 `cisco_ios` 驱动的 OLT 保存时显式传递厂商保存命令 `write`；`classify()` 拦截 IOS-XR `| file` 写盘与破坏性 `test cable-diagnostics tdr` / `test platform`；SecureCRT 提示符兼容无 VDOM 飞塔 `FGT60F #`；`devices.json` 与 `llm_config.json` 读写变更增加进程级互斥锁。
- 新增 **三大核心运维能力升级（`ops_addons.py`：多设备批量巡检/下发 + 确认卡一键回滚方案 + 全厂商一键巡检模板）**：
  - **多设备批量运维中心（顶部「⚡ 批量运维」）**：支持从常用 SSH 设备一键勾选或粘贴 `IP[:端口][,设备类型]` 清单（上限 100 台，绝不保存密码），使用线程级 Presenter（`use_thread_presenter`）完全隔离并发任务避免污染主会话：
    - **批量只读巡检**：1~8 并发并行执行内置模板或自定义只读命令（严格复检 `classify == "read"`），自动汇总每台设备健康状态（OK/WARN/CRIT/ERROR）并落盘可在线预览与下载的 Markdown 批量巡检报告；
    - **批量安全配置下发**：下发前对全部目标厂商前置过黑名单与 `validate_config_lines()` 校验、展示回滚方案预览并需二次确认；每台设备变更前强制自动备份 `running-config`，默认开启 **遇错即停（`stop_on_error=True`）** 并在首台建连失败或设备回显报错时立即跳过后续设备，可选无报错后自动保存启动配置，支持随时「■ 停止批量任务」。
  - **确认卡片附带一键回滚方案（`/api/rollback/preview` + `WebPresenter`）**：每次下发 CLI/Linux 配置的紫色确认卡片均自动附带厂商专属回滚方案——两阶段提交核心设备（IOS-XR / VRP V8 / Junos / Nokia SR OS / VyOS / PAN-OS）给出原生原子回滚指令，即时生效 CLI 厂商（Cisco / 华为 VRP V5 & OLT / H3C / 锐捷 / Arista / 中兴 OLT 等）自动生成保留 `interface`/`router`/`vrf` 等父视图上下文的逆向 `no`/`undo` 命令并标注覆盖原值提醒，Linux 提取目标文件路径给出 `.netpilot.bak` 还原命令；支持一键复制及应用后点击「↩ 申请执行回滚」（仍走完整备份与确认闸门）。
  - **全厂商一键巡检模板与健康异常解析（顶部「🩺 一键巡检」+ `/api/inspect/templates`）**：内置 5 套零 Token 消耗、100% 纯只读巡检模板（核心路由 PE/CE 综合体检、运营商 BNG/CGN 专项巡检、OLT 光线路终端巡检、交换机/数据中心巡检、Linux 服务器综合体检），自动按当前设备厂商匹配 CLI 命令，自动解析 CPU/内存/磁盘高负载、板卡故障、接口 `err-disabled`/`ERROR DOWN`、BGP 非 Established 邻居、OLT 离线 ONT/严重告警与 Linux 失败服务，流式回显并自动保存 Markdown 交付报告至 `records\`。
- 新增 **SSH 跳板机 / 堡垒机支持（Jump Host / ProxyJump）**：在 `netpilot_agent.py` 中新增零额外依赖的 `JumpHostTunnel`（基于 Paramiko `direct-tcpip` 隧道 + 30s keepalive），支持 `IP[:端口]`、`[IPv6]:端口` 与 `user@IP[:端口]` 简写，密码留空时自动尝试本机 SSH 密钥/Agent；单设备会话自动识别（`SSHDetect`）与主连接共用同一跳板连接，`BatchManager` 批量巡检/下发对整批目标共享单条跳板隧道以规避堡垒机登录限流，明确区分跳板机认证/转发被拒与目标设备错误；支持 CLI `--jump` / `--jump-user` / `--jump-pass`（及 `NET_JUMP_*` 环境变量）、Web 左侧栏与批量弹窗配置及常用设备保存非敏感跳板机地址/账号（绝不存/不记跳板机密码）。
- 新增 **Web 管理页 iframe/滚动容器精准滚动 & 厂商知识库模块化拆分（`vendor_profiles.py`）**：
  - `web_device.py` 增强 `scroll` 动作（支持 `direction: down|up|top|bottom`、`id` 定点滚动所属 `iframe` 内最近可滚动祖先容器含 Shadow DOM、`frame` 指定 `iframe` 编号滚动，以及外层 `overflow:hidden` 时自动按控件数降序回退滚动可见弹窗与子 `iframe` 内的长策略表 `div`），适配华为 USG / 深信服 ExtJS 等内嵌长表格页面；
  - 将 30 类网络设备/OLT/承载网/Linux 厂商知识库、100+ 型号别名、快速探测指纹、承载网协议规则、14 类防火墙/WLC Web 预设与双引擎系统提示词统一抽离至零外部依赖的 `vendor_profiles.py`（`netpilot_agent.py` 与 `web_device.py` 完整重导出保持 100% 向后兼容），便于后续持续扩展新机型。
- **五大增强功能专项审查与终轮加固**：
  - **一键回滚深度加固**：改用多层配置视图栈（精准处理 `router bgp` → `address-family` 嵌套及 `exit`/`quit` 弹栈）；拦截 `no description` / `no ip address` 等去否定后缺少参数的非法逆向命令，自动置 `can_apply=False` 并提示使用 `backups/` 备份还原；确认卡片在线编辑配置行后自动刷新回滚预览；后续取消新任务不再误禁用已执行卡片的回滚按钮。
  - **批量运维与巡检解析加固**：批量报告先落盘再原子更新任务终态（消除前端轮询竞态）；目标清单按 `(host, port)` 去重并拒绝非法 URL/CIDR；`/api/batch/status` 轮询裁剪大回显体积防页面卡顿；中断或失败仍保留备份文件名；全选/反选或修改目标自动重置二次确认；修正巡检异常分析对 NX-OS CPU、`Critical: 0`、表头的误报并补齐 Linux `free -h` / Juniper CPU / IPv6 BGP 检测；单设备巡检模板按设备系统自动过滤（防止 Linux 模板误跑到网络设备）。
  - **SSH 跳板机与常用设备加固**：`JumpHostTunnel.open_channel()` 支持跳板断链自动重连，完善 IPv6 标签与认证失败提示；常用设备按 `jump_host` 区分 ID 防止同一内网 IP 走不同跳板机互相覆盖，批量弹窗勾选带跳板机的常用设备时自动带出共享跳板配置；`DeviceSession` 连接跳板机后即时响应中止信号。
  - **Web 滚动与前端交互加固**：`scroll` 优先滚动可见弹窗/内部长表格并过滤 `visibility:hidden` / `opacity:0` / `aria-hidden="true"` 隐藏弹窗，补充原生弹窗处理、虚拟滚动 0.25s 稳定等待与 Web 手动模式 `scroll` 指令；修复复制按钮文案被覆盖及清屏未清理 `rollbackStore` 等前端细节。
- **全局深度安全加固与二期运维能力升级**：
  - **第一步全面安全与可靠性修复**：
    - 后端新增全局 HTTP CSRF 中间件（校验 `Origin` / `Sec-Fetch-Site` / `application/json`）并禁止修改 `base_url` 时静默复用旧 API Key；`TrustedHostMiddleware` 补齐 `[::1]`；`llm_config.json` / `devices.json` 全量读写加锁；`session_closed` 改为释放全局线程锁前发出消除快速重连竞态；断开会话通过 `force_abort()` 主动关闭底层传输实现秒级释放；`/api/diff`、`_list_files()` 与 WS `out_q` 均设为有界上限。
    - Web 管理页修复 `type="text"` 密码代理框 `text` 字段明文脱敏；修复 `Yes`/`是` 锚点按钮与 `Restart`/`Reload`/`Reset`/`Block`/`Allow`/`Stop` 等英文写操作按钮安全闸门；Basic Auth 改用按目标域限定的 CDP `Fetch.authRequired` 杜绝跨源凭据泄漏；完善 `CDPClient` 原生弹窗事件排空、容忍 `No dialog is showing` 与链式弹窗保护；补齐非法端口/裸 IPv6 校验、Shadow DOM 滚动容器查找及 `web_manual_loop` 异常捕获。
    - 核心引擎与 SecureCRT 通道修复 Linux 80 列折行 `sudo -S` 密码脱敏、拦截 Linux `ping -f` 洪水包、修正 `FAST_DETECT_GROUPS` 防止主机名含 `C600` 的 Cisco 误判 `zte_olt`、修复 Nokia SR OS Classic CLI 走 SSH 误调 `commit()`；SecureCRT JScript 桥升级为递增命令序号（`@@NK_CMD:<id>@@` / `@@NK_CMD_DONE:<id>@@` / `@@NK_CMD_TIMEOUT:<id>@@` / `@@NK_CANCEL@@`）彻底消除中断与超时错位，修复 `quoteArg()`、ASCII JSON 编码、增量 MBCS 解码、Nokia MD-CLI 与 VRP V8 候选清理。
    - 回滚与巡检增强：支持 3 层及以上嵌套视图栈（如 `bgp -> vpn-instance -> ipv4-family`）、`exit-address-family`、`switchport trunk allowed vlan add/remove` 互逆及 Extreme EXOS / 华为 OLT 自动索引防错；修复 `cisco_xe` 巡检命令、检出全量 CLI 报错、过滤 Ubuntu `/snap/*` `squashfs` 100% 误报与华为 `CPU Usage Threshold` 误报、新增 OSPF/LDP/Linux Load 异常识别；批量报告落盘后即时释放内存中原始大回显并禁用冗余单设备审计文件。
    - 前端修复批量弹窗内点击「📄 预览报告」被遮挡的 `z-index` 层级缺陷、修复中文输入法 IME `Enter` 误提交、建连/会话期锁定左侧表单、等待后端 `config_applied` 后再解锁回滚按钮、修复 `copyText()` 跨语言还原与内联 `onclick` 拼接、补全英文模式下厂商下拉/批量提示/动作描述国际化并限制日志 DOM 上限。
  - **第二步核心运维能力升级**：
    - **🛡 防失联提交（`commit confirmed` / `commit trial`）与立即取消试跑（Abort Trial）**：Cisco IOS-XR / 华为 VRP V8 / Juniper Junos / Nokia SR OS MD-CLI 确认卡片支持勾选防失联限时自动回滚提交（1~60 分钟；内置引擎在真实 Netmiko 会话上直接走原生 `commit(confirm=True, confirm_delay=...)` 或 `expect_string` 长等待彻底消除 2 秒静音截断，华为 VRP V8 绕过 Netmiko 4.8.0 `commit()` 提前 `return` 卡死缺陷并自动应答试跑固化 `[Y/N]`，SecureCRT 通道自动隐藏不误导勾选）；生效后顶部横幅提供一键「✅ 确认固化提交」与「↩ 立即取消试跑」（华为 `abort trial`、Nokia `commit confirmed cancel`、Junos `rollback 1 + commit`）；试跑或普通提交报错均自动触发 IOS-XR `show configuration failed` / 华为 `clear configuration candidate` 清理，后续普通 `commit` 成功后自动消除过期横幅。
    - **🔍 变更后一键配置 Diff**：配置下发完成后确认卡片自动出现「🔍 对比变更前后」按钮，一键抓取最新运行配置并直接弹出与变更前备份的红绿行级差异对比（`/api/diff` 同步返回 `truncated` 标记防超大配置误判无差异）。
    - **📊 割接前后巡检基线对比**：批量运维中心新增「📊 巡检基线对比」标签页与 `GET /api/inspect/compare`（流式逐行解析并跳过围栏代码块，任意超大 50 MB 多设备报告均不截断、防 OOM 且不产生幻影设备），优先置顶 `inspect_*.md` / `batch_inspect_*.md` 巡检报告，准确区分「未完成（incomplete）」避免 `crit -> skipped` 误判改善，支持一键复制 Markdown 交付摘要。
    - **二轮全局深度审计收口**：
      - **安全边界与防误删**：回滚生成器新增 `vrf`/`route-map`/`service instance`/`domain` 子视图与接口下 `ospf enable`/`isis enable`/`qos-profile` 叶子保护（杜绝 NX-OS 生成 `no vrf`），撤销单值参数自动去尾值，含略过命令自动置 `can_apply=False`；Web 通道严禁 `{{PASSWORD}}` 填入非密码框、新增兜底 `_scrub_secrets()` 清洗、`navigate` 拦截破坏性路径/跨端口/HTTPS 降级、覆盖 `<button type="submit">` 与 `清除/重置/恢复/升级/完成` 写按钮及图标按钮提示；Cisco AireOS 两步 Basic Auth 跨过首页点击 Login 生效并设 2 次重试上限防锁号；WebSocket `/ws` 与 HTTP CSRF 同步校验精确同源端口与 `Sec-Fetch-Site`；CLI `--llm-add` 改 `base_url` 同步禁止复用旧 Key；`llm_providers.py` 拒绝 DPAPI 失败静默明文落盘与瞬时读取失败误清空；Linux 80 列折行跨行密码正则 100% 脱敏；
      - **真机稳定性与可用性**：Linux 登录自动 `stty cols 512` + `PAGER=cat SYSTEMD_PAGER=cat SYSTEMD_COLORS=0` 并在 `run_read()` 自动为 `systemctl`/`journalctl` 补 `--no-pager`、管道内 `ping` 补 `-c 4`；分类器放行 `cat /etc/passwd`、引号内 `|` 与 `show ip bgp | include *>`，补封 `clear ip bgp vrf ... *` 与 `docker compose -f ps up` 绕过；`_trim_messages()` 保住当前用户初始目标；`JumpHostTunnel` 支持半开断链自动重连；巡检分析修复 OLT 告警与 Linux `df` `Permission denied` 短路、`systemd >= 248` `×` 失败服务、NX-OS `user+kernel` 合并 CPU、Juniper `routing-engine` 内存、华为 V8 CPU、IOS-XR `| utility head -n 15` 与 BGP 时间戳误报；SecureCRT 桥新增 `@@NK_CMD_START:<id>@@` 隔离、1 秒切片可秒停、Unicode 降级防崩、Nokia MD-CLI `environment more false` 与精确提示符尾裁切；Web CDP 绕过 Windows 系统代理、链式原生弹窗循环处理、识别 `dialog[open]`/Bootstrap `.modal-dialog`/`[contenteditable="true"]`；批量停止主动 `force_abort()` 全部活跃会话与共享跳板隧道；前端保护已生效卡片的「对比变更前后」按钮并修复停止按钮防复弹。
    - **三轮全局验证性审计收口（16 项 P1 + 细节加固）**：
      - **核心引擎与 SecureCRT**：补齐模块级 `import time`；Cisco IOS-XR `commit confirmed` 期间保持原配置会话打开直至固化提交后再退模（避免退出触发 `Do you wish to exit? [no]:` 阻塞或回滚）；Nokia SR OS 与华为 VRP V8 `expect_string` 锚定行首行尾防止被 `INFO: CLI #2090:` / `[ex:/]` 提前截断；`JumpHostTunnel` 拆分独立重连锁（`close()` 永不阻塞）且单目标通道超时不再误拆兄弟会话共享的存活跳板连接；Linux `run_read()` 管道多阶段 `sudo` 统一提权；SecureCRT JScript 桥新增 `inboxControlOnly()`（1 秒切片轮询仅消费 `@@NK_QUIT@@`/`@@NK_CANCEL@@` 绝不误删待执行命令）与取消后 2 秒 `Ctrl+C` 排空，提示符尾裁切兼容 `[~HUAWEI-GE0/0/1]` 子视图；
      - **回滚、批量与巡检解析**：回滚生成器修复 `interface` 视图下 `vrf forwarding` / `vrf member` / `ospf` / `isis` / `qos-profile` / `bridge-domain` 叶子识别，拦截 `no switchport mode` 残缺逆向，同级子视图自动弹栈回对应祖先深度（如 `router bgp -> vrf CUST_A -> address-family -> vrf CUST_B`）；`BatchManager.cancel()` 期间正在中断的设备统一记为 `cancelled` 不误判 `error`；巡检分析修复 `Memory usage` 误触发 CPU 告警、NX-OS `16G total, 512M used` 单位换算、Juniper 多行 `User + Kernel` 累加、Arista/Linux `%Cpu(s)` 无 `%` 号格式、`df -h` `Operation not permitted` 与 OLT `Critical: 0, Major: 3` 及告警含 `Error:` 文本误判；Markdown 报告改用 CommonMark 动态长度反引号围栏防回显冲突；
      - **Web 管理页、前后端与构建**：`CDPClient` 显式传入 `proxy=None` 绕过企业 Windows 系统代理；纯图标按钮改用 `getAttribute('class')` 遍历全部 `i/svg/span` 子节点并补全 `trash`/`del`/`pencil`/`plus`/`ban`/`power`/`power-off` 词表；放行 `[contenteditable="true"]` 富文本输入框；Cisco AireOS 多 frame Basic Auth 改为按 `requestId` 计数（单请求上限 2 次、总上限 8 次）兼顾多帧登录与防锁号；`force_abort()` 在开启「断开自动关闭浏览器」时先发 `Browser.close` 再关 WS；`origin_allowed` 严查 `http`/`https` 协议、禁止 `userinfo` 并修复 `:0` 假值与默认端口回退；DPAPI/写盘 `RuntimeError` 返回结构化 500 JSON；`WebPresenter` 取消前移检查消除幽灵确认卡，断连收尾抑制红色误报；`/api/diff` 与前端补齐截断告警提示、`need_goal` 锁定陈旧卡片、`cancelBatchJob` 异常恢复及 `a.btn-sm` 按钮样式对齐；`build_exe.bat` 补充 `dist\backups`/`logs`/`records`/`*.zip` 分发残留告警。
    - **类 SecureCRT 单页面多标签页并发会话与专项加固**：后端将单会话全局锁升级为基于 `use_thread_presenter` 线程局部隔离的多会话注册表（`MAX_CONCURRENT_SESSIONS = 8`），`session_ready` 回传真实设备主机名，且 `web_device._pick_free_local_port()` 增加线程级 15 秒端口预留防止多 Web 标签并发拉起 Edge/Chrome 时撞调试端口；前端主区域顶部新增会话标签栏（`+`/`Alt+T`/双击空白新建、`📋` 复制连接参数且不复制密码、`Alt+1~8` 切标签、中键/`×`/`Alt+W` 安全关闭、状态呼吸灯、以 `tb.waiting` 单一真相源驱动后台「待确认 / 待回复」角标防漏显、未读提示点、每标签独立侧边栏表单快照、独立 `↑`/`↓` 命令行历史与滚动守卫、后台完成 `post_diff` 提供内联「📊 查看对比」按钮、后台连入不覆盖当前标签常用设备下拉框、串口同步复位防跨标签异步竞态覆盖、切标签自动恢复密码掩码、活跃会话 `beforeunload` 防误关页保护）。
    - **四轮全局深度审计收口与现场体验升级**：
      - **核心协议与两阶段提交加固**：Cisco IOS-XR `commit confirmed` 试跑期间保持配置会话（含串口通道 `cisco_xr_serial`），`run_read()` 与 `backup()` 自动补齐 `do ` 前缀、`classify()` 放行 `do <只读命令>` 仍严拦高危/写命令，且固化提交报错时不提前退模保留横幅；修复 Nokia SR OS Classic CLI（无 `@` 提示符）走内置 SSH 时 Netmiko `config_mode()` 空操作缺陷，显式包一层 `configure` / `exit all`；
      - **SecureCRT 通道控制面隔离与异常退模**：控制信号（`@@NK_CANCEL@@`/`@@NK_QUIT@@`）拆分至独立控制文件 `scrt_ctrl_*.txt` 优先轮询，彻底避免高并发下覆盖未读命令文件；`ScrtSession.run_config()` 在 `commit` 失败或 `TaskCancelled` 中断时按厂商自动执行候选清理与安全退模（IOS-XR `show configuration failed` + `abort`、Junos `rollback 0` + `exit`、VRP V8 `clear configuration candidate` + `return`、Nokia MD-CLI `discard` + `quit-config`）；
      - **Web/多标签并发响应与防卡死**：`WebDeviceSession.force_abort()` 在存在原生 JS 弹窗时先非阻塞取消弹窗再关闭浏览器与 CDP；`WebPresenter.abort()` 异步派发底层 `force_abort()`，彻底避免单标签断开阻塞 Uvicorn 事件循环影响其他并发标签；`fast_autodetect()` 与 `probe_web_urls()` 轮询均接入可中断检查实现建连/端口探测期秒级断开；
      - **回滚/批量/并发文件原子性**：回滚生成器将 `route-map` 升至顶层上下文并拦截覆盖式 `switchport trunk allowed vlan <list>` 杜绝非法 `no ... <list>`；`BatchManager` 在配置已成功下发但保存阶段被取消时记为 `warn` 并保留备份与回显；新增基于 `O_CREAT|O_EXCL` 的 `allocate_unique_file()` 消除多标签同秒写审计/备份/记录/报告碰撞；`llm_providers.py` 补齐模块级 `_CONFIG_LOCK`；`_decide_interruptible()` 预初始化 `requests.Session` 防首轮取消泄漏连接池；`build_exe.bat` 增补 `dist\web_runtime` 与 `dist\scrt_runtime` 分发清理告警；
      - **防失联实时倒计时与类 SecureCRT 快捷体验**：防失联横幅新增实时 `MM:SS` 倒计时（≤60s 转红警示）及后台标签闪烁 `🛡 MM:SS` 倒计时角标；新增每标签独立 `↑`/`↓` 输入历史（保留未发送草稿）、`Alt+1~8` / `Alt+T` / `Alt+W` 标签快捷键与 `📋` 复制标签按钮。
    - **五轮全局深度审计收口（16 项 P0/P1/P2 修复）与现场主力运维台升级**：
      - **防失联提交与多步配置加固**：修复 `cisco_xr_serial` 点击「确认固化提交」误调 `BaseConnection.commit(read_timeout=...)` 必抛 `TypeError` 的 P0 缺陷，并为 IOS-XR SSH `commit()` 补齐 `ValueError` 捕获与 `show configuration failed` 诊断；修复 IOS-XR 试跑期间二次 `run_config()` 重复下发 `configure terminal` 或异常误退试跑会话的问题（失败仅清 delta）；勾选防失联提交时自动剥离配置块内附带裸 `commit` 杜绝静默永久提交；新增 **VyOS `commit-confirm` / `confirm`** 防失联提交支持；
      - **安全闸门、协议与通道收口**：Linux `classify()` 封禁 `ss -K/--kill` 强杀连接、为 `systemctl` 增加带值选项解析防 `-H status stop sshd` 绕过、拦截 `docker logs`/`journalctl` `--follow=` 阻塞并补全 `ping6`；Web 手动直连 `interactive_manual_loop()` 补齐 `validate_config_lines()` 校验；SecureCRT 通道修复 `nokia_sros`/`nokia_isam` 提示符含 `>` 导致提前截断串台、将 `scrt_ctrl_*.txt` 纳入定期清理白名单、华为/H3C 退出改用 `quit`（仅 OLT 等 `(y/n)`）并补齐 VyOS `exit discard` / Junos `exit configuration-mode` 异常清理（串口回退同步对齐）；回滚生成器拦截裸 `no switchport trunk allowed vlan` / `undo port trunk allow-pass vlan`；`_decide_interruptible()` 加状态锁消除连接关闭竞态、`export_record()` 先构内容再建文件；目标 SSH 空密码自动启用本机私钥/Agent（`use_keys=True, allow_agent=True`）；
      - **多标签并发、弹窗防夺焦与打包加固**：修复正常结束会话后快速重连的 `own_busy` 假死竞态；`WebPresenter.abort()` 原子弹出 `_session_ref` 保证 `force_abort()` 至多派发一次，`CDPClient` 加 `_send_lock` 序列化发送，`WebDeviceSession.force_abort()` 防重入，前端断开防连点；`need_goal`/`ask` 弹窗打开时不再抢走焦点防密码误输；后台防失联角标改为按 `data-cc-tab` 原地更新消除 1Hz 丢点击；`#goalInput` 编修与 `fillExample()` 自动退出历史模式防丢字；全局快捷键补齐 IME `isComposing`、`!e.repeat` 与 `!e.shiftKey` 守卫；`duplicateActiveTab()` 单次建表且 Web 模式同步聚焦密码框；`NetKnife.spec` 增补 `uvicorn.protocols.websockets.websockets_sansio_impl`；
      - **三大现场效率升级**：① 终端内 `Ctrl+F` 搜索与「全部 / 仅命令 / 仅 AI / 仅告警」过滤（自动展开命中折叠输出、实时增量高亮、支持 `Enter`/`Shift+Enter` 跳转）；② 标签页双击自定义别名、右键切换 `PROD / STG / LAB` 环境色标与 `💾` 保存/右键清除非敏感多标签工作区（绝不存密码，重启自动恢复）；③ 批量运维新增 **「🧪 预检 (Dry-Run)」**（`POST /api/batch/preflight`），并行验证连通性、厂商识别、特权模式权限与配置合法性但不下发任何变更；新增真实无头 Edge/Chrome CDP 前端自动化冒烟测试。
    - **六轮深度回归验证收口（12 项 P0/P1/P2 修复 + 4 项细节优化）**：
      - 修复 `addCard()` 在开启日志过滤时误引用 `kind` 抛 `ReferenceError` 导致确认/提问卡片无法渲染的 P0 缺陷；修复 Netmiko 4.8.0 无密码 SSH 传 `use_keys=True` 但未提供 `key_file` 必抛 `ValueError` 的 P0 缺陷（新增 `~/.ssh/id_{ed25519,ecdsa,rsa,dsa}` 自动探测，始终启用 `allow_agent=True`）；修复批量预检发现异常时 `"severity"` 键名导致报告生成抛 `KeyError: 'level'` 的 P0 缺陷并保留每台设备 `summary` 摘要；
      - 修复 VyOS `commit-confirm` 未应答 `Proceed? [confirm][y]` 及 `confirm_pending_commit()`/`abort_pending_commit()` 未传 `exit_config_mode=True` 滞留配置模式；收紧 Linux `classify()` 拦截 `sudo -p <只读命令> <危险命令>` 走私、`systemctl` 组合短参、`dmesg -W` 与 `ip -b`/`-n`；`_has_commit()` 增加精确词边界防止 `committed-rate`/`commit check` 误判，防失联提交剥离全部 `commit comment/label` 变体并拒绝纯 `commit` 块；IOS-XR 试跑到期自动 `check_config_mode()` 核实退模状态；
      - 批量预检新增 `ENABLE_VENDORS` 用户视图 (`>`) 权限告警；终端搜索补齐清屏/淘汰游离节点清理、跨标签自动展开激活中的搜索栏、实时增量匹配高亮、右键 `💾` 清除已保存工作区、重启恢复常用设备选中态与串口 `COMx` 标题，以及批量校验报错英文翻译。
    - **打包瘦身与防泄密护栏**：`NetKnife.spec` 显式声明 `hiddenimports`、关闭 `upx=False`（显著降低企业杀软误报）并排除未用到的 `PIL`/`rich`/`pygments`/`watchfiles`/`pytest`/`tkinter` 重依赖；`build_exe.bat` 改用 `NetKnife.spec` 构建并在 `dist\` 残留本地 `llm_config.json`/`devices.json` 或运行目录时发出分发告警。
    - **三通道统一快速中止（`force_abort`）与目录整理**：为 `WebDeviceSession`（关闭 CDP WebSocket）与 `ScrtSession`（投递 `@@NK_QUIT@@`）补齐 `force_abort()`，与内置 SSH/串口通道一致；历史原型脚本已归档至 `legacy/` 目录。
    - **Web 通道「断开会话时自动关闭浏览器窗口」开关**：支持按需保留窗口人工接管或断开时自动经 CDP `Browser.close` 回收，并支持随常用设备保存记忆。
- 离线回归测试扩展至 172 项（含 12 项真实本机 Edge/Chrome CDP 浏览器/前端交互测试、5 项真实本地 Paramiko `direct-tcpip` 跳板机 SSH-in-SSH 端到端测试、49 项全项目安全加固/CSRF/防失联提交与实时倒计时/多标签页并发隔离/全厂商割接双引擎回滚（Plan A + Plan B）/二至七轮全局深度审计/批量预检 Dry-Run/无头浏览器前端冒烟回归测试、12 项批量运维/一键回滚/一键巡检模板全链路测试、4 项深度审计回归测试及 OLT/BNG/CGN/承载网专项测试），并在真实 Cisco Catalyst 9800-CL WLC 上完成了只读自动登录与仪表盘控件解析实测。
- 历史原型与 SecureCRT 实验脚本已归档至 `legacy/` 目录，凭据从 `NET_PASS` 环境变量读取，不在测试源码中硬编码。
- 标准测试发现不会触发真实设备连接：

```bash
.\.venv\Scripts\python.exe -m unittest discover -v
```

### 全厂商割接基线快照与双引擎回滚（Plan A + Plan B + 专项审计加固）

- 新增独立模块 `cutover_rollback.py`，实现 **Tier 1 原生整机原子回滚（10 类平台） + Tier 2 全厂商配置树 Diff 精准增量回滚（29 类网络/OLT 厂商通用兜底）** 双引擎：
  - Tier 2 按**依赖安全顺序**生成回滚 CLI（先重建被删对象 → 再恢复修改节与根配置摘除新引用 → 最后删除割接新增无引用对象），主 IP 原值精确重刷覆盖、同时排除 `secondary`/`sub` 辅地址与多值 `ipv6 address` 防残留幽灵 IP，过滤华为 VRP V8 / H3C / Junos 导出时间戳噪声行，并做管理面风险提示与安全闸门复检；
  - Tier 1 在 Nokia SR OS MD-CLI 下通过 `show system rollback` 按唯一 `comment` 精准定位序号防 `latest-rb` 漂移误回滚（检查点被挤出时拒绝盲目回滚）；Cisco IOS-XR 若处于 `commit confirmed` 试跑会话先 `abort` 退模再下发 EXEC 回滚，成功后自动清除防失联横幅；严格校验基线备份路径不越界 `backups\`；
- 单设备多标签会话新增顶部「📌 割接快照」与「⏪ 回滚基线」工作台（`#cutoverMask`），支持从持久化快照或任意历史 `.cfg` 备份生成预览、在原生与 Diff 模式间切换（100% 一致时双模式均防误点）、在线微调 Diff 命令、一键复制命令、删除过期快照、缺失备份警告、勾选防失联提交及断连自动清空旧快照状态；`⚡ 批量运维` 新增第 4 标签页「⏪ 割接快照/回滚」，支持最多 100 台设备批量建快照组、选中批次实时预览设备与跳板机清单、一键删除旧批次及按批次一键回滚（仅复核 100% 一致时才自动保存，遇报错或仍有剩余差异均触发遇错即停，零密码持久化）。

- **七轮全项目全局审计收口（7 项 P0 + 14 项 P1 + 10 项 P2 一次性加固）**：
  - **Web 安全与防泄密**：`_FRAME_ACT_JS` 填表记录聚焦前 `prevActive`，仅允许跳转至新获焦点的真实 `type="password"` 输入框且带 `is_secret` 硬拒绝非密码框写入，彻底杜绝明文密码落入账号框；`probe_web_urls()` 禁止显式 `https://` 静默降级明文 `http://`；`CDPClient.drain_events()` 排空上限扩至 512 防高频 SPA 漏收原生弹窗关闭；
  - **割接回滚与配置树 Diff 深度加固**：修复 Cisco/华为缩进 ` !`/` #` 清空 BGP/VRF 父视图栈与无 `quit` 的 `crypto pki certificate chain` 吞掉后续配置；IOS-XR 严格锚定第 1 行 CommitId/Label 绝不跳抓旧提交；Nokia SR OS 兼容 `latest` 与多行 Comment 匹配；`/api/backups` 过滤 `cutover_snapshots.json` 与 `*.tmp`；`_save_index()` 截断时自动固定活跃批次引用的快照防批量回滚缺记录；花括号格式 Junos/PAN-OS 与 Extreme EXOS 拒绝误生成 Cisco `no` 命令；SecureCRT 补齐按命令 `auto_yes` 信封、EXOS `* ` 与 FortiGate 多层 VDOM 提示符兼容及 `<...>` 厂商限定；
  - **核心引擎与前端状态收口**：安全闸门补封华为/华三 `delete /unreserved|/quiet` 与 `format cfcard:/sd*/slot*/bootdisk/hda*`、`diagnose debug/sniffer` 与裸 `ping`；Junos / VyOS / Nokia MD-CLI 提交失败与中断均清理脏候选配置；Linux 80 列初始化补 `cmd_verify=False`；批量自动识别放行 Linux `systemctl reload`；手动直连支持多行粘贴逐行校验、CLI 支持免密 SSH 密钥登录；前端引入每标签 `sessionEpoch` 防跨设备/跨标签旧回滚误触、断连自动关闭弹窗、`Ctrl+F` 仅搜正文不误中复制按钮、`GET /api/cutover/snapshots?host=IP:port` 归一化匹配、`submitBatchEndpoint()` 兼容 HTTP 422 报错展示。

- **受控网络设备系统升级工作台（`os_upgrade.py`，Cisco IOS-XR / IOS-XE / NX-OS / 华为 VRP / Juniper Junos & VMHost）**：
  - 新增纯标准库零依赖 RFC 959/2428 单文件只读 `TempFtpServer`（Windows 下使用 `SO_EXCLUSIVEADDRUSE` 优先尝试 21 端口并安全回退随机端口；支持 `PASV` / `EPSV` / 华为 `PORT` 主动模式、兼容 `./<file>` 路径、防 FTP Bounce SSRF、限制空闲超时与行缓冲并追踪全部数据套接字即时关闭）、Paramiko **本机 SFTP 原子直推**（先写 `.nkpart` 完整落盘后原子重命名、失败自动清理残留、带 30s 保活与总超时、复用 SSH 凭据与跳板机隧道并支持秒级取消）、外部 SFTP 拉取与外部 FTP（URL 密码自动转义）四模支持；
  - 实现四阶段强状态机 `UpgradeManager`（单锁原子启动防并发竞态 + 提示符感知长耗时轮询与底层 SSH 断连即刻检测 + 重传新镜像自动清空旧预置状态 + 终态写盘报告；Pre-Check 留基线 → Upload + 按厂商严格校验 MD5/SHA1/SHA256/SHA512 与华为 VRP V5 降级兼容、建连失败不误发 `quit` → Stage Prep 零中断预置，支持 Juniper 普通 Junos 与 **VMHost** `junos-vmhost-install-*.tgz` 自动切换 `request vmhost software add/reboot/rollback`、Cisco Catalyst 跳过不支持的 `config-register`、IOS-XR `;vrf` URL 语法 + 异步 `show install request`/`show install log` 验证与多包 `id <op_id>` 激活、以及 `install rollback to committed` → 按设备隔离主机名确认激活重启与自动验收）；
  - **第八/九轮全项目全局审计收口**：修复升级模块跳板机 `JumpHostTunnel` 调用与失败泄漏、补封 `HARD_BLOCK_NETDEV` 下 `admin`/`do`/`run` 前缀与 `request vmhost` / `install deactivate|replace` 绕过、修复 Juniper VMHost 重启交互提问 (`Reboot the vmhost ? [yes,no]`) 与 URL 百分号编码密码脱敏、修复 IOS-XR Stage 4 异步失败 `show install log` 核验与 Stage 3 状态保持 `running`、修复华为 FTP 远端断连后防误发 `quit`、修复原生 `in_cfg` 回滚失败 `TypeError`、补齐 Palo Alto PAN-OS 候选报错/提交失败 `load config from running-config.xml` 清理、修复健康 Cisco/华为 BGP 误报并兼容 2 段压缩 IPv6 双行邻居 (`2001:db8::2`)、修复 Junos/VyOS `set` 引号多词值与新增标量叶无值 `delete`、Linux 免密密钥 `sudo -n` 快速失败、SecureCRT 凭据脚本移入 `try:`、Web 浏览器早期目录清理与 `kill` 后 `wait`、FastAPI `lifespan` 停机自动取消升级/批量任务，以及前端全部 7 个弹窗 `z-index` 焦点锁定/恢复、关闭弹窗后台低频轮询防 `beforeunload` 误弹与完整中英文对齐。
- **模板开局工厂与参数表批量部署（`config_templates.py` + `BatchManager.start_personalized_config`）**：
  - 新增纯标准库零依赖模块 `config_templates.py`（安全变量模板引擎 `{{var}}`/`{{var|默认值}}`/`{{#if ...}}` 零 SSTI 与参数换行注入拦截、10 套多厂商模板含 8 厂商通用总表自动路由与掩码/前缀自动互转、IP/子网掩码/前缀/VLAN 1–4094 与 Junos 加密密码前置合法性校验、本地 `templates.json` 原子 CRUD 持久化且零密码、`.csv`/GB18030/Excel Tab 粘贴与原生纯标准库 `.xlsx` 解析含富文本/数值 `.0` 归一/大小写不敏感路径/稀疏空列对齐/XXE 与流式解压 20 MB 防炸弹拦截、`.xlsx` 双表参数模板动态生成与离线 `.zip` 打包导出）；
  - 扩展 `ops_addons.py` `BatchManager.start_personalized_config()`、`parse_personalized_targets()` 与 `mask_cli_passwords()` 支持每台设备携带独立渲染配置执行 Dry-Run 预检或在线批量差异化下发（完整保留自动备份、安全闸门、共享跳板机、遇错即停、实时取消、回显密码自动脱敏与 Markdown 报告）；前端右上角新增「📐 模板开局」工作台（`#tplMask`，支持 Mode A 单台填参一键推送当前会话 + Mode B 参数表批量渲染/ZIP/SSH 差异化下发，含防竞态请求序号、关闭弹窗清理密码缓存、中英文热切换与 `Escape`/焦点管理对齐）。
- **第十轮全项目深度审计收口（7 项 P0 + 18 项 P1 + 12 项 P2 一次性修复）**：
  - **关键 P0 阻断与安全闸门**：修复模板开局 Mode B 触发批量预检/下发时调用不存在的 `switchBatchTab` 导致崩溃（改为 `setBatchTab("config")`）；清除 `scrt_bridge.py` `JS_TEMPLATE` 中的非 ASCII 中文注释彻底根治 SecureCRT 通道 `UnicodeEncodeError`；在 `cutover_rollback.py` 预览与执行前强制校验快照 `host`/`device_type` 严防跨设备/跨厂商误回滚；在 `os_upgrade.py` `_do_activate()`/`_do_stage()` 优先重抛 `TaskCancelled` 防止取消保存时跌落执行 `reload`/`reboot`；封堵 `dmidecode --dump-bin`、`iproute2` 缩写写命令（`ip a f`/`ip r d`）、网络设备分号/换行符拼接命令及 `systemctl`/`docker`/`podman` 未知参数绕过；
  - **核心协议、回滚与升级可靠性**：修复 Netmiko 4.8.0 Cisco IOS-XR `commit confirmed` 的 `"onfirm"` 回显自匹配缺陷；串口回退与 SecureCRT 通道升级为两阶段提交（候选报错自动 `discard`/`rollback 0`/`load config from running-config.xml` 清理并跳过 `commit`，Nokia MD-CLI 先 `exit all` 再 `quit-config`）；华为/H3C `port trunk allow-pass vlan` 改为精准增量差集回滚防止误删管理 VLAN、Junos 快照附带 `display set` 供 Tier 2 兜底；`mask_cli_passwords()` 统一收口并兼容带提示符前缀的 CLI 回显；`TempFtpServer.stop()` 竞态清理与 `UpgradeManager._launch_stage()` 异常释放状态锁；
  - **模板解析、持久化与 Web/UI 加固**：`.xlsx` 解析跳过 OOXML `<rPh>` 拼音节点并全量扫描 XXE；拦截反掩码（如 `0.0.0.255`）及 `mgmt_mask`/`mgmt_prefix` 冲突，允许未引用备注列含 Excel 换行；`templates.json`/`devices.json` 读失败拒绝静默覆写并统一 JSON 500；`web_device.py` HTTP Basic Auth 严格绑定同协议+同端口作用域、Windows 下 `taskkill /T /F` 彻底清理 Chromium 子进程树、SPA `#fragment` 高危路由拦截；前端补全 `#tplMask` 标签样式与密码显隐清理、Mode A 防抖即时冲刷、升级弹窗跨主机禁带密码及 `#cutoverSnapSel` 预览期防切错锁。
- **第十一轮全项目深度审计收口（6 项 P0 + 19 项 P1 + 12 项 P2 一次性修复）**：
  - **高危回滚与安全闸门**：`ops_addons.py` `_SUB_CONTEXT_RE` 补齐 `area\s+\S+` 防止华为/H3C OSPF 一键回滚误删整个区域、Cisco VLAN 逆向改为合法 `no name`；`netpilot_agent.py` 封堵过滤管道后 `;`/`>` 绕过与 Linux `date -us` 组合短选项绕过，并精确锚定 `HARD_BLOCK_*` 命令位消除 `show reload`/`display reboot-info`/`last reboot`/`reload cancel`/`ip link show up`/`docker compose -f ... logs` 等误杀；历史 `backup_file` 割接预览/回滚反查快照索引或文件名真实 `host` 防跨设备误推；`scrt_bridge.py` 登录后锚定已识别主机名防 BGP/NAT/华为输出误判提示符截断备份，并补齐超时 `Ctrl+C` 恢复与实时日志脱敏；
  - **割接回滚、协议与升级可靠性**：`cutover_rollback.py` 全面兼容 H3C `port trunk permit vlan` / `port hybrid vlan` 及华为 `all` 展开，改为先补缺失再撤多余（make-before-break）并保护隐含默认 VLAN 1；原生 `commit_confirmed` 回滚兼容 VyOS 交互确认且正确激活顶部固化横幅；补齐 NAT 端口区分、IPv6 等价、PAN-OS 伴随 `set` 采集、Junos 双引号删除与 SecureCRT 候选清理；IOS-XR `commit confirmed` 正则等待 `[confirm]`、Nokia MD-CLI 试跑期保持配置会话避免退模触发取消弹窗；`os_upgrade.py` 行首锚定 FTP `530`/`550`/`421` 消除文件大小尾数误报，补齐华为备板同步、Cisco `copy sftp://` 与 IOS-XE 折行交互提示及 Junos VMHost basename 识别；
  - **模板、Web 与前端细节收口**：`config_templates.py` 修正华为 VRP V8 Console `cipher` 与 `syslog_server`、Cisco IOS-XE `mgmt_vlan` 默认 SVI 联动、`mgmt_prefix="/24"` 归一化及 `.xlsx` 显式 `t="n"` 剥离 `.0`，同步修复 `all_vendors_day0_template.csv` 行尾；`llm_providers.py` 增加 Windows 原子替换重试及本地 Ollama 绕过代理；`web_device.py` 修复显式 `:443`/`:80` 与同主机 `http→https` 跳转下的 Basic Auth/AI 导航作用域及 iframe `press_enter` 上下文；前端修复 `#settingsMask` 关窗清理 `#llmKey`、`#tplMask` Mode A 在途请求等待/跨厂商默认值隔离与 Mode B `parse-table` 竞态锁、`#previewMask`/`#diffMask` 请求序号及全部中英文翻译对齐。
- **第十二轮模板开局模块专项审计与实战优化（6 项 P1 + 5 项 P2）**：
  - **真机 CLI 坑与功能收口**：华为 VRP V5/V8 与 H3C Comware 统一将 `local-user`/`ssh user` 收入 `{{#if admin_password}}` 条件块，杜绝密码留空时创建无密码账号或覆写 `service-type`；新增 `startswith`/`notstartswith` 条件操作符，全厂商统一支持 `mgmt_iface` 带外/带内管理口（SVI 接口号与 `mgmt_vlan` 自动对齐防孤岛、华为 V5 `MEth` 自动绑定 `server-source` 并跳过建 VLAN、H3C `M-GigabitEthernet` 跳过建 VLAN、Cisco IOS-XE 路由器三层口跳过全局 `vlan <id>` 并原生支持 `mgmt_vrf` 专用管理 VRF 路由/NTP/Syslog、Cisco NX-OS 物理口自动补 `no switchport` 且带内 `Vlan*` 自动切换全局路由与 NTP/Syslog）；拦截密码 `?` 触发在线帮助与华为/H3C 空格密码（弱密码非阻断告警）、拦截单 Token CLI 字段空白及 Excel 公式错误值（`#N/A`/`#REF!` 等）；`templates.json` 原子替换增加 Windows `PermissionError` 退避重试；
  - **Mode B 参数表健壮性与体验升级**：修复关闭 `#tplMask` 时 `pasteHasSecret` 误判表头 `admin_password` 导致无密码表格被清空的问题（改为仅当数据行敏感列存在非空明文值时清理）并补齐 `renderBatchFromRows()` 关窗守卫；清空粘贴区时立即同步清理旧缓存杜绝误推旧配置；支持常见中文 Excel 表头自动映射、`.xlsx` 智能优先定位 `Device_Params` 跳过说明页、渲染阶段前置校验 `host` 格式并按 `host:port` 归一化检测重复主机（`10.1.1.9` 与 `10.1.1.9:22` 同机去重）且在关窗前拦截、粘贴区修改脏状态自动重解析、确认弹窗显式提示跳过报错行数、一键「仅看报错行」筛选，以及全新空配设备 Console RSA 密钥初始化提示。
- **防火墙 Day-0 模板全线接入**：新增 **Cisco ASA**（`cisco_asa`：`Management0/0` `management-only` / 子接口自动补 `vlan <id>` / `nameif management` / `security-level 100` / `route management` / `ssh|telnet ... management` + `aaa authentication ... LOCAL`）、**华为 USG 防火墙**（`huawei_usg`，全线接入华为 VRP 家族巡检/回滚/割接 Diff/配置剥离与 `huawei` Netmiko 驱动：`Vlanif` 自动建 VLAN、`service-manage` 放行、`firewall zone trust`、`aaa manager-user` 与 `server-source`）、**FortiGate 防火墙**（`fortinet`：`config ... end` 块、`allowaccess`、`super_admin` 与全引号字段/密码双引号拦截）与 **Palo Alto (PAN-OS) 防火墙**（`paloalto_panos` / 别名 `pa`：标准 `set` 命令、`disable-ssh`/`disable-telnet` 开关、`phash` 加密密文校验与 `syslog_server` 提示）4 套内置 Day-0 模板，并接入「🌐 全厂商通用 Day-0 总表（12 平台合表）」与 CLI 回显脱敏（补齐 ASA `passwd`、FortiGate `set password`、Palo Alto `phash` 与 Junos `encrypted-password`）。
- **第十四轮全项目深度审计收口（3 项 P0 + 10 项 P1 + 7 项 P2 共 20 项一次性修复）**：
  - **关键 P0 修复**：修复按历史 `.cfg` 备份文件预览/回滚割接基线时误遍历 `list_snapshots()` 返回字典导致必现 `AttributeError` 崩溃；修复一键回滚方案生成器缺失 `user-interface`/`firewall zone`/`local-user ... class`/`manager-user` 上下文且原样回显明文密码的问题（凭据行强制省略禁用自动下发并全局脱敏）；修复割接 Diff 回滚把华为 `vlan batch` / Cisco 单行全局 `vlan` 误判为视图头而生成 `quit`/`exit` 踢断会话的问题（并新增华为 `vlan batch` 最小集合增量回滚）；
  - **核心协议、升级与 SecureCRT**：修复华为 VRP 带 `vrf` 拉包 FTP 命令参数顺序（`vpn-instance` 移至 `host [port]` 之后）、Cisco NX-OS ISSU 正则恒为 `False`（改为 `(?<!non-)\bdisruptive\b`）、IOS-XR 异步 `install add`/`activate`/`commit` 超时报错与 `install rollback` 断连正常识别；修复 `LLM.decide()` 补齐本机 Ollama 代理绕过与取消竞态锁；补齐 SecureCRT `huawei_usg` + 双机 `HRP_M/S` 提示符识别、非可中断退模清理 `_recover_cfg_exit`、华为 `press the enter key):` 保存提示与全防火墙密码脱敏；修复 Nokia SR OS Classic/MD-CLI 原生回滚门控反转与 MD-CLI `commit confirmed` 会话状态同步及 `/admin show configuration` 绝对路径备份；
  - **Web / API / 模板与前端加固**：修复 `GET /api/cutover/snapshots` 保留 `host:port` NAT 隔离且非法端口不再 500、`_save_devices()` 补齐 Windows 原子替换重试、Web Basic Auth 区分首次子资源并发与错误重试防误报且重定向保留自定义路径、安全闸门报错全面脱敏与非通用模板拦截拼错 `device_type`；修复前端批量/升级提交报错后轮询停摆与按钮误解锁、模板下发失败不再提前清表、升级弹窗重开恢复跳板机密码及全厂商 `cisco_ios` 复制准确命中 Cisco IOS-XE 模板。
- **全项目架构精简与维护性/性能专项优化**：
  - **厂商家族集合单一真相源 + 公共原子落盘工具**：在 `vendor_profiles.py` 统一维护 `HUAWEI_UNDO_VENDORS` / `VRP_PROMPT_VENDORS` / `VRP_HEADER_VENDORS` / `VRP_SYSVIEW_VENDORS` / `SET_FORMAT_DIFF_VENDORS` 供全部后端模块共享引用，并抽离公共 `atomic_write_text()`（含 Windows 防杀软锁退避重试与异常临时文件清理）替代 5 处重复原子落盘代码；新增按需调试追踪 `NETKNIFE_DEBUG=1`（`debug_log()`，默认静默）；
  - **核心配置下发引擎拆分**：将 `DeviceSession.run_config()` 拆分为 `_run_config_linux()`、`_run_config_serial_fallback()`、`_run_config_commit_vendor()`、`_run_config_standard()` 四个单一职责通道辅助方法，行为 100% 兼容且更易审计与扩展；
  - **零构建前端模块化 + 轮询差分渲染**：将原 5,906 行单体 `static/index.html` 拆分为 `static/index.html`（827 行）+ `static/app.css` + `static/i18n.js` + `static/app.js` + `static/batch_upgrade.js` + `static/templates.js`（零打包器、JS/CSS 自动附加 `Cache-Control: no-cache` 防升级旧缓存）；`renderBatchJob()` 与 `renderUpgradeJob()` 新增状态签名缓存，700–800 ms 轮询状态未变化时跳过冗余 DOM 重建并保护日志选区；
  - **快速测试入口与纯净客户发布包**：新增 `run_tests.py`（支持 `--fast` 跳过外部浏览器与真 SSH 服务测试实现秒级单元测试迭代，默认全量运行）；`NetKnife.spec` 启用 `optimize=1`；`build_exe.bat` 自动输出仅含 `NetKnife.exe`、通用开局 CSV/XLSX 模板与 `README.md` 的零凭据纯净发布包 `release\NetKnife_release.zip`。
- **第十五轮全功能深度审查收口（7 项真实 Bug + 6 项性能优化 + 5 项边界加固）**：
  - **核心与升级通道修复**：补齐 `Presenter.is_aborted()` / `WebPresenter.is_aborted()` 彻底修复 SecureCRT 异常退模清理 `_recover_cfg_exit()` 首轮 `AttributeError` 静默失效；修复 IOS-XR 阶段 4 `install activate` 轮询 600 秒 `TimeoutError` 被误判为正常重启断连并统一三处异步 `install` 轮询为 `_wait_xr_install_op()`；补齐 Nokia SR OS MD-CLI `commit()` 无异常返回报错时的 `discard` 清理与 `commit confirmed` 试跑期只读命令自动补 `/` 前缀；修复 IPv6 历史备份文件名被下划线正则误截断导致割接回滚拒绝的缺陷，并为割接后 `verify_after` 提供轻量 `diff_only=True` 快速统计；`TempFtpServer` PASV 模式改为先发 `150` 再 `accept()` 兼容严格 RFC 959 客户端；
  - **模板、巡检与 Web/前端优化**：修复模板工厂模式 B 切换模板或重渲染失败/进行中时 `_ensureBatchTableFresh()` 可能沿用旧 `tplBatchResult` 静默导出或推送的竞态，并修复 ZIP 打包 `sw1`/`sw1_2` 同名冲突；修复 BGP 巡检在健康单行邻居后遇到 Junos 多表头（`Up/Dwn`/`State|#Active`）或 `Total Active` 汇总行时的误报；Web CDP 通道内网 HTTP/Basic Auth 探针禁用系统代理并缓存 `_docRoots` 大幅减少大策略表 DOM 重排；前端 `loadFilesInner()` 改为 `Promise.all` 并行加载 + 序号防乱序，完成 `i18n.js ← app.js ← batch_upgrade.js / templates.js` 严格单向模块分层。
- **第十六轮全项目深度审计收口（10 项高优先级安全与真机可靠性修复）**：
  - **前端凭据清理修复**：修复 5 处 `.forEach(_resetPwdField)` 将数组索引 `0` 误传为 `clearVal` 导致切设备/改升级主机/关弹窗时首位密码框未清空的缺陷（改为显式 `id => _resetPwdField(id)` 与 `clearVal !== false`）；修复 `closeTemplateModal()` 在含明文密码批次关闭时漏清 `tplParsedSourceText`；
  - **安全闸门与脱敏加固**：封禁 MikroTik `[...]` 内联命令替换绕过只读/高危闸门；补强 Linux `HARD_BLOCK` 覆盖 `/sbin/reboot`、`/usr/bin/passwd`、`sudo -u root ...` 与带引号 `rm -rf "/"`；多词 Cisco 密码完整脱敏至行尾（保留尾部 `role`/`privilege` 关键字），并将 `cisco_nxos` 纳入禁空格密码校验；
  - **真机升级、SecureCRT 与割接回滚修复**：修复华为 VRP FTP 拉包嵌套括号提示 `User(ip:(none)):` 正则失配与 Cisco IOS-XR `install activate`/`rollback` 阶段 `[yes/no]` 重启确认未应答；修复 SecureCRT 华为 USG HA (`HRP_M<host>`) 进 `system-view` 卡死与 `_looks_like_prompt_tail()` 残余提示符、两阶段 `rollback`/`load` + `commit` 改主机名后的 `PENDING_RENAME` 提示符失配；消除华为 VRP 割接 Diff 回滚在 `undo vlan batch` 后重复生成 `undo vlan`、防止修改既有 `vlan batch` 生产 VLAN 子属性时误发 `undo vlan <id>` 删业务 VLAN，并修正一键回滚 `generate_rollback_plan()` 把 `vlan batch` 误判为视图头的问题；收紧 Cisco 加密类型正则防纯数字密码泄漏并封禁 `/usr/bin/sudo`、`/usr/bin/systemctl` 及长选项 `--force`/`--now`/`--user=` 绕过。
- 当前 236 项自动化测试、中英文前端词条（438 项）与 486 个 DOM ID 全量对齐检查、177 处内联事件处理器绑定核验、Python 字节码编译检查、前端模块化脚本（`i18n.js`/`app.js`/`batch_upgrade.js`/`templates.js`）语法检查（`node --check`）、12 项真实本机 Edge/Chrome CDP（含无头浏览器多标签/搜索/环境色标/多层弹窗焦点/防失联角标/割接回滚/系统升级与模板 Mode B 批量预检 UI 全流程）测试、真实本地 RFC 959/2428 FTP（PASV + EPSV + PORT + `./file` + 防 Bounce）下载与只读拒绝测试、真实 `.xlsx` 稀疏单元格/富文本/`<rPh>`/`t="n"`/页签智能选择/XXE 拦截与差异化批量推送端到端测试、5 项真实本地 Paramiko `direct-tcpip` 跳板机端到端测试、双标签页并发 WebSocket 隔离测试及 EXE 启动冒烟验证均已通过，无 `ResourceWarning`。
- `dist\NetKnife.exe` 已使用最新源码重新打包并验证可正常启动服务及响应前端/API 接口；真实 SSH、串口和 SecureCRT 设备交互仍需现场回归。

---

## 常见问题

**Q: SecureCRT 窗口已经显示 `vpn#`，但仍报“未等到提示符”**
- 这是提示符竞态：`Connect` 返回时 banner/提示符可能已经到达，旧版只等待之后的新数据。
  当前版本改为读取 SecureCRT 屏幕当前行并识别完整提示符，请使用包含该修复的最新构建。
- 若使用旧构建仍失败，检查设备 vty 是否占满：用内置引擎连上执行 `show line`，有僵尸会话用 `clear line vty N` 清理
- 设备 banner 特殊时把报错截图发给开发者

**Q: 提交需求后没有任何反应**
- 确认界面已出现“AI 模式已就绪”再提交（会话未就绪时提交会被提示拦截）
- 显示“LLM 限速, 重试中”属正常（免费账号 RPM 限制），稍等即可

**Q: SecureCRT 已连接，但执行命令没有输出或一直等待**
- 旧版桥在 `Synchronous=false` 下 `ReadString()` 立即返回空串，且长输出会停在
  `--More--` 等待空格；当前版本已改为同步读取并在登录后自动关闭分页，请使用最新构建

**Q: 串口连不上 / 无反应**
- 确认 COM 口号和波特率（多数 9600，部分设备 115200）
- 串口线同一时间只能被一个程序占用，先关闭其他终端软件里的对应串口会话

**Q: 老设备 SSH  handshake 失败**
- 内置引擎已自动兼容 SHA-1 算法；SecureCRT 通道由 SecureCRT 自身处理

**Q: 提示符识别（内置引擎串口模式）**
- 串口空闲新设备会先发送回车唤醒；Cisco 初始配置向导自动答 `no`

**Q: 导入 `.txt` / `.cfg` 配置推送被提示格式不支持？**
- Juniper Junos / Palo Alto PAN-OS / VyOS 需使用 `set` 命令格式（Junos 用 `show configuration | display set`、PAN-OS 用 `set cli config-output-format set`、VyOS 用 `show configuration commands` 导出），不支持花括号层级格式
- Cisco 多行 `banner motd ^C ...` 与华为/华三多行 `header login information % ...` 暂不支持逐行下发，请改为同一行内带定界符的单行形式（如 `banner motd #welcome#`）
- Linux 目标按每行一条独立命令执行，不支持 `if/fi`、heredoc（`<<EOF`）、`\` 续行等跨行脚本

**Q: 客户机房无外网 / 没有配置大模型 Key，还能用 Web 界面吗？**
- 可以。将左侧「工作模式」切为「手动直连（无需 LLM Key）」即可直连设备，直接输入命令执行，安全闸门、自动备份、紫色确认卡片、`.txt`/`.cfg` 配置推送、一键备份/保存、备份 Diff 与命令记录导出全部可用。

**Q: 设备登录密码和 `enable` 特权密码不一致怎么办？**
- 在左侧「特权密码 (Enable, 留空同登录密码)」输入框单独填写特权密码即可（CLI 模式设置环境变量 `NET_SECRET`）。若密码错误未能进入 `#` 特权模式，程序会自动发 `Ctrl+C` 退回 `>` 视图并在界面给出明确告警。

**Q: AI 排查跑偏或在 429 限速重试中，不想断掉设备连接怎么停下来？**
- 点击输出流底部忙碌状态栏右侧的「■ 停止任务」，可立即打断当前 AI 轮次与后台重试并回到空闲待命态，SSH/串口连接保持不断，直接输入新需求即可继续。

**Q: 把 `llm_config.json` 拷到另一台电脑后提示未配置 Key？**
- Windows 下 API Key 使用系统 DPAPI 绑定当前电脑与 Windows 账号加密存储，换机/换用户无法解密属于正常安全机制；在「⚙ 模型设置」中重新填写 API Key 即可。

**Q: 华为 USG / Aruba WLC / 深信服等设备的 Web 管理端口不是 443 怎么办？**
- 在左侧「接入方式」选 **Web 管理页 (防火墙/WLC/HTTPS)** 并选择对应厂商后，直接填设备 IP 即可：程序会按厂商优先级并行探测可达端口（如华为 USG 优先 `8443`/`8444`、Aruba WLC 优先 `4343`、深信服 `443`/`4430`/`4433`/`8443`、Check Point `443`/`4434`），并在首跳非 HTTPS 时自动回退 HTTP。如果设备改了自定义端口，直接填 `IP:端口`（如 `192.168.55.2:9443`），程序会严格按你指定的端口直连。

**Q: 防火墙 / WLC 的 Web 登录页有图形验证码、MFA/FortiToken 或首次改密怎么办？**
- 程序会自动识别验证码、二次认证或含多个密码框的修改初始密码表单，暂停自动登录并提示你在**弹出的可见 Edge/Chrome 窗口**中手动完成；手动操作完成后回到 NetKnife 界面点击继续或输入需求即可，不会断开浏览器会话。若设备使用过旧的 TLS 1.0/1.1 加密套件导致现代浏览器拒绝连接，界面会直接给出明确提示，建议改用 SSH 通道运维。

**Q: 在 Web 后台关闭/删除安全策略或 WLAN 时弹出「确认 / 取消」窗口怎么处理？**
- 分为两种弹窗，NetKnife 均已原生适配：
  1. **页内浮层确认框**（如华为 USG / 深信服 ExtJS、ElementUI、AntD、Angular 弹窗）：DOM 快照自动将弹窗内容及「确定 / 取消」按钮置顶编号（不受后台 200+ 策略行影响），AI 经你点击紫色确认卡片「✔ 确认下发」后自动点击「确定」，点「✘ 跳过」则安全点击「取消」关闭弹窗；
  2. **浏览器原生 `window.confirm()` / `beforeunload` / `window.prompt()` 弹窗**（常见于 Cisco AireOS WLC、H3C、锐捷、山石）：程序通过 CDP 立即截获弹窗并在 NetKnife 中弹出紫色确认卡片或输入提问框，你点击「✔ 确认下发」/ 回复内容或「✘ 跳过」即自动驱动浏览器应答；等待期间点击「■ 停止任务」或「断 开」均会自动取消弹窗防止浏览器卡死。

**Q: 配置运营商核心路由器（ME60 / NE40E / ASR 9010 / ASR 9910 / NCS / Nokia 7750 SR / Juniper MX）的 BNG / CGN / MPLS / SRv6 / EVPN / VXLAN / H-QoS 或 OLT 时需要注意什么？**
- 在左侧「设备类型」可直接填型号简称（如 `me60`、`ne40e`、`asr9910`、`ncs5500`、`7750sr`、`mx960`、`cr16000`、`ma5800`、`c600`）或留空自动识别；
- 首次接入现网高价值设备建议先让 AI 执行只读巡检（或直接点击顶部「🩺 一键巡检」），核对软件版本、单板/License、现有 IGP/BGP/RD/RT/VNI/SID/模板，确认无误后再放行配置变更，变更前会自动备份并通过紫色确认卡片展示全部命令行与回滚方案供审阅或在线微调。

**Q: 隔离网设备无法直连，如何通过 SSH 跳板机（堡垒机）接入？**
- 在左侧连接面板选择「网络设备 (SSH)」或「Linux 服务器 (SSH)」且使用内置引擎时，展开「SSH 跳板机 / 堡垒机 (可选)」填入跳板机 `IP[:端口]`（或 `user@IP[:端口]`）、账号和密码即可（密码留空会自动尝试本机 `~/.ssh` 密钥或 SSH Agent）；批量运维弹窗同样支持配置跳板机，并会对整批设备共享单条 `direct-tcpip` 隧道以减少堡垒机并发登录压力。
- 常用设备保存时仅记录跳板机地址和账号（并在下拉列表显示 `via <跳板机>`），**绝不保存跳板机密码**；CLI 命令行可通过 `--jump user@ip:22` 与 `NET_JUMP_PASS` 环境变量启用。

**Q: 批量下发配置时中途有设备报错会怎样？一键回滚支持哪些场景？**
- 批量下发默认开启「遇错即停（串行执行）」，每台设备下发前均会强制备份 `running-config`，一旦某台建连失败或设备回显报错会立即停止并跳过后续未下发设备，同时生成完整的批量审计日志（`logs\batch_*.log`）和 Markdown 交付报告（`records\batch_*.md`）。
- 一键回滚方案会自动随配置确认卡片生成：IOS-XR / 华为 VRP V8 / Junos / Nokia SR OS / VyOS / PAN-OS 提供原生原子回滚命令；Cisco IOS/XE/NX-OS、华为 VRP V5/OLT、H3C、中兴 OLT 等自动生成保留 3 层及以上父视图上下文的逆向 CLI；若配置包含 `no description`、`no ip address` 等删除原值后无法自动反推原始参数的命令，程序不会生成错误命令，而是明确标注并提示对照 `backups\` 中的变更前备份手动恢复。

**Q: 如何同时登录并操控多台设备？**
- **交互式分别对话/排查（类 SecureCRT 多标签页）**：直接点击主区域顶部的 **`+`** 按钮（或 `Alt+T` / 双击标签栏空白处）新建标签页，同一页面支持同时连接最多 **8 台**设备（SSH / 串口 / SecureCRT / Web 防火墙可混开），各标签独立对话与审批，后台弹出确认卡/提问或防失联倒计时会自动亮起角标提醒。
- **常用快捷键**：`Alt+1~8` 切换到第 N 个标签、`Alt+T` 新建标签、`Alt+W` 关闭当前标签（有活动会话时会先确认）；`Ctrl+F` 打开当前标签终端内搜索与事件过滤栏（全部 / 仅命令 / 仅 AI / 仅告警）；底部输入框 `↑` / `↓` 翻本标签历史需求/命令（最多 100 条，翻动时自动保留未发送草稿）。弹窗打开时快捷键自动失效，避免误操作。
- **自定义别名、环境色标与工作区记忆**：双击任意标签名称可设置自定义别名，右键标签可循环切换 `PROD`（红）/ `STG`（黄）/ `LAB`（绿）环境色带防误操作生产设备；点击标签栏 `💾` 可将当前多标签的非敏感连接参数与色标保存到本地（**绝不保存任何密码**），下次打开自动恢复多设备工作台，右键 `💾` 可一键清除已保存布局。
- **同一设备再开一个会话 / 同网段快速开新设备**：点击 `+` 旁的 **`📋`** 复制当前标签的接入方式、地址、设备类型、账号与跳板机等参数到新标签（**不复制任何密码**，光标自动聚焦密码框），改一下 IP 即可连入下一台。
- **对多台 SSH 设备做预检、统一巡检、批量下发或割接快照/回滚**：点击右上角 **「⚡ 批量运维」**，一次勾选或粘贴最多 100 台目标，支持 1~8 并发批量只读巡检、**「🧪 预检 (Dry-Run)」**（仅验证连通、厂商识别与配置合法性，绝不下发）、遇错即停批量配置下发、割接前后巡检基线对比及**「⏪ 割接快照/回滚」**（割接前批量建基线快照，失败按批次一键双引擎回滚并自动复核 Diff）。

**Q: 割接核心设备怕改错失联怎么办？如何做割接前后自动验收？**
- **防失联提交与立即取消试跑**：连接 Cisco IOS-XR、华为 VRP V8、Juniper Junos、Nokia SR OS MD-CLI 或 VyOS 时，在紫色确认卡片勾选「🛡 防失联提交」并设置超时（默认 5 分钟），下发时会执行 `commit confirmed` / `commit trial` / `commit-confirm`（若配置块内附带裸 `commit` 会自动剥离防绕过）。若管理口断开，设备到期自动回滚恢复；若验证业务正常，点击顶部黄色横幅「✅ 确认固化提交」永久生效；若发现业务异常，在华为 VRP V8 / Nokia SR OS MD-CLI / Junos 上可直接点击「↩ 立即取消试跑」经确认后立即回滚。横幅实时显示剩余时间（最后 60 秒变红），切到其他标签干活时该标签也会持续闪烁 `🛡 MM:SS` 提醒，避免忘记固化导致误回滚。Cisco IOS-XR 试跑期间可继续让 AI 执行 `show` 类验证命令（程序自动补 `do` 前缀）。
- **割接基线快照与全厂商一键回滚**：单设备割接前点击顶部「📌 割接快照」（多设备在「⚡ 批量运维 → ⏪ 割接快照/回滚」一键批量创建），若割接失败点击「⏪ 回滚基线」或按批次申请批量回滚：支持原生检查点的 10 类平台（华为 VRP V8、Cisco IOS-XR/NX-OS/IOS-XE、Junos、Arista EOS、H3C Comware、Nokia SR OS、VyOS、PAN-OS）优先整机原子回滚，其余厂商及原生受限环境自动切换配置树 Diff 引擎按基线原值精准恢复，并在回滚后自动抓取配置与基线做 Diff 复核确认 100% 还原。
- **单设备配置核验**：变更生效后点击确认卡片上的「🔍 对比变更前后」，自动抓取最新运行配置并打开与变更前备份的红绿行级 Diff 窗口。
- **多设备割接基线验收**：割接前/后各跑一次批量只读巡检，随后在「⚡ 批量运维 → 📊 巡检基线对比」选中两份 `.md` 巡检报告，一键生成各设备健康状态变化（恶化/改善/无变化）与新增/消除异常项对照表，并支持复制 Markdown 交付摘要。

**Q: 如何用 NetKnife 安全升级 Cisco IOS-XR / IOS-XE / NX-OS、华为或 Juniper Junos 设备系统？**
- 点击顶部右上角 **「⬆ 系统升级」** 打开四阶段受控升级工作台（AI 对话窗口永远不允许执行重启/升级命令，防止误操作）：
  1. **白天非割接时段（零中断）**：依次点击 **「1. 预检 & 留基线」**（自动核验 Flash 或 Juniper `/var/tmp/` 空间并留存运行配置备份与健康巡检基线）→ 选择 **外部 FTP 服务器**、**外部 SFTP 服务器**、**内置临时只读 FTP** 或 **本机 SFTP 直推（推荐 Juniper `/var/tmp/`，复用 SSH 凭据与跳板机隧道，无需开回连端口）** → 点击 **「2. 上传并校验镜像 (FTP/SFTP)」**（上传后自动核对 MD5/SHA1/SHA256/SHA512 或华为 `check system-software`，可选同步华为 `slave#` 或 Juniper `re1:`）→ 点击 **「3. 预置启动项 (不重启)」**（IOS-XR `install add`、NX-OS `show install all impact`、IOS-XE `boot system`、华为 `startup system-software`、Juniper `request system software add /var/tmp/... no-copy` 校验与预安装）；
  2. **割接窗口期**：在阶段 4 输入完整目标主机名解锁 **「4. 激活重启 & 自动验收」**，设备重启期间自动轮询重连，上线后自动比对新旧版本号、配置 Diff 与巡检基线并输出脱敏交付报告（`records\upgrade_*.md`）；IOS-XR 确认业务正常后可点击 **「✅ 固化版本 (`install commit`)」**，IOS-XR 与 Juniper 均支持经主机名确认回滚上一版本。

---

## 源代码结构与二次开发

源代码目录：`netpilot\`

```
netpilot\
├── netknife_web.py       # Web 服务入口 (FastAPI + WebSocket), exe 的打包入口
├── netpilot_agent.py     # 核心引擎: 设备会话/SSH 跳板隧道/AI 决策循环/安全闸门/审计, 兼作 CLI
├── vendor_profiles.py    # 厂商知识库与提示词 (零依赖): 31 类 CLI/OLT/承载网/防火墙/Linux 厂商 + 14 类 Web 防火墙/WLC 预设
├── ops_addons.py         # 运维增强模块: 变更一键回滚方案 / 全厂商一键巡检模板与异常解析 / 割接基线对比 / 多设备批量运维引擎
├── cutover_rollback.py   # 全厂商割接基线快照与双引擎配置回滚模块 (Tier 1 原生原子回滚 + Tier 2 全厂商配置树 Diff 增量回滚与自动复核)
├── os_upgrade.py         # 受控网络设备系统升级工作台 (IOS-XR/IOS-XE/NX-OS/华为 VRP/Juniper Junos 四阶段状态机 + FTP/SFTP/内置只读 FTP + 自动验收)
├── config_templates.py   # 模板开局工厂与参数表批量渲染引擎 (零依赖安全变量模板 + 多厂商 Day-0 模板库 + .xlsx/.csv/Excel 粘贴解析 + ZIP 离线开局包)
├── scrt_bridge.py        # SecureCRT 通道: 终端检测 + 常驻 JScript 桥 (文件 IPC)
├── web_device.py         # Web 管理页通道: Edge/Chrome CDP 驱动 + 跨 iframe/Shadow DOM 快照 + Basic Auth + 安全闸门
├── llm_providers.py      # LLM 厂商管理: 预设/添加/删除/拉模型/连通性测试/Windows DPAPI 加密
├── legacy_ssh_compat.py  # 老设备 SHA-1 SSH 算法兼容补丁 (建连前自动生效)
├── requirements.txt      # Python 运行与打包依赖清单
├── run_tests.py          # 测试运行入口 (支持 --fast 秒级单元测试 / 默认全量含 -W error::ResourceWarning)
├── build_exe.bat         # Windows 一键跑全量测试、打包 dist\NetKnife.exe 并导出纯净发布包 release\NetKnife_release.zip
├── NetKnife.spec         # PyInstaller 打包配置 (optimize=1)
├── .gitignore            # 忽略本地凭据、运行产物与构建目录
├── test_*.py             # 6 个自动化测试模块，共 236 项回归测试 (含真实 CDP/无头 UI、手动/AI 辅助模式混合 Tab/? 补全与 !直发、模板开局与 .xlsx 解析、全厂商割接双引擎回滚、受控 OS 升级与实时 FTP/SFTP、跳板机与多标签并发端到端测试)
├── legacy\               # 历史单文件原型与早期 SecureCRT/WebSocket 手动实验脚本归档
├── static\
│   ├── index.html        # Web 前端 HTML 骨架 (零构建工具依赖)
│   ├── app.css           # 全局深色样式表
│   ├── i18n.js           # 中英文词条与 API 错误翻译
│   ├── app.js            # 核心多标签工作台、WebSocket 会话、割接/巡检与 LLM 设置
│   ├── batch_upgrade.js  # 批量运维中心 & 受控系统升级工作台 (含轮询差分渲染)
│   ├── templates.js      # 模板开局工厂 & 参数表批量部署前端逻辑
│   └── netknife_icon_square.png
├── llm_config.json       # 模型厂商配置 (本地 DPAPI 加密, 勿提交到 git / 勿随 exe 分发)
├── devices.json          # 常用 / 最近设备元数据 (本地, 不含密码, 勿随 exe 分发)
├── templates.json        # 用户自定义配置模板库 (本地, 不含密码, 按需随身携带或清理)
├── backups\  records\  logs\   # 运行产物 (配置备份与 cutover_snapshots.json 索引 / 命令记录与巡检、预检、割接报告 / 会话与批量审计日志)
├── scrt_runtime\         # SecureCRT 桥的临时工作目录 (自动清理 7 天前陈旧文件)
├── web_runtime\          # Web 管理页通道的独立临时浏览器目录 (自动清理 7 天前陈旧目录)
├── dist\NetKnife.exe     # 打包产物
└── release\NetKnife_release.zip  # 纯净客户发布包 (仅含 NetKnife.exe + 通用开局 CSV/XLSX + README.md)
```

### 重新打包 exe

直接双击或运行 [build_exe.bat](build_exe.bat)（自动检查进程占用、运行全部 236 项测试、基于 `NetKnife.spec` (`optimize=1`) 瘦身打包并自动导出零凭据纯净发布包 `release\NetKnife_release.zip`，同时检测 `dist\` 目录残留），或日常开发执行快速单元测试：

```bash
cd netpilot
.\.venv\Scripts\python.exe run_tests.py --fast   # 秒级纯单元测试 (跳过无头 Edge CDP 与真 SSH 服务)
.\.venv\Scripts\python.exe run_tests.py          # 完整 236 项回归测试
.\.venv\Scripts\python.exe -m PyInstaller --clean --noconfirm NetKnife.spec
```

产物在 `dist\NetKnife.exe`。注意：打包前关闭正在运行的 NetKnife.exe，否则文件被占用。

### 架构要点（改代码前必读）

- **Presenter 双模与线程隔离**：引擎所有交互经 `PRESENTER`（CLI/Web 两个实现），批量任务通过线程局部 `use_thread_presenter()` 与主会话完全隔离；新增交互请走 `active_presenter().emit/ask/confirm`，不要直接 print/input
- **厂商知识库单一真相源**：所有 CLI/OLT/承载网/Linux 厂商档案、别名、探测指纹、Web 预设与系统提示词均集中维护在零依赖的 `vendor_profiles.py`（`netpilot_agent.py` 与 `web_device.py` 自动重导出兼容），扩展新机型优先修改该文件
- **SecureCRT 桥**：`scrt_bridge.py` 生成纯 ASCII 常驻 JScript 注入 SecureCRT，
  通过 `scrt_runtime\` 下的 inbox/out 文件做带递增序号的 IPC（`@@NK_CMD:<id>@@` / `@@NK_CMD_DONE:<id>@@` / `@@NK_CMD_TIMEOUT:<id>@@`），控制信号 `@@NK_CANCEL@@` / `@@NK_QUIT@@` 走独立的 `scrt_ctrl_*.txt`（`JOB.ctrl`）并优先轮询，防止中断或超时后输出错位、控制信号被新命令覆盖。两个关键事实：
  `WaitForString` 只观察不消费，且只等待调用后新到达的数据；提示符可能已经显示在屏幕上，因此
  就绪判断需要读取当前屏幕行。`ReadString` 才消费缓冲区，且在还没有任何数据到达时会立即返回空
- **三通道统一接口与快速中止**：`DeviceSession` 与 `ScrtSession` 保持鸭式同构（`run_read/run_config/backup/save_config/force_abort/close/log_audit`），AI 决策循环 `ai_loop()` 与手动直连循环 `interactive_manual_loop()` 对两个通道透明；`DeviceSession` 额外提供 `confirm_pending_commit/abort_pending_commit` 支持防失联试跑与取消；`WebDeviceSession` 同步实现 `force_abort/close/log_audit`，三通道断开时均可主动关闭底层连接/CDP/IPC 实现秒级释放
- **并发落盘与不阻塞事件循环**：审计日志/备份/命令记录/报告一律经 `allocate_unique_file()`（`O_CREAT|O_EXCL` 独占创建）分配文件名，多标签同秒写入不会互相覆盖；`WebPresenter.abort()` 运行在 Uvicorn 事件循环中，其中可能耗时的 `force_abort()` 必须派发到后台线程，新增中止逻辑请保持该约束；长等待循环务必周期调用 `active_presenter().sleep_interruptible(0)` 以响应断开
- **安全闸门与 CSRF 防护在 Python 侧**：命令与网页动作校验集中在 `classify()` / `classify_web_action()`，HTTP 写接口由 `csrf_guard` 中间件校验同源与 JSON `Content-Type`，SecureCRT 桥与浏览器页面脚本均为“哑执行端”，不自带安全放行逻辑
- **Web 管理页通道**（`web_device.py`）：`WebDeviceSession` 通过 `CDPClient` 直连本机 Edge/Chrome 调试端口，`_FRAME_SCAN_JS` / `_FRAME_ACT_JS` 跨 `iframe` + Shadow DOM 扫描并执行控件操作，弹窗置顶编号、按目标主机限定作用域的 `Fetch.authRequired` 注入 Basic Auth，且自动接管原生 `Page.javascriptDialogOpening`（含事件排空与链式弹窗保护）；`web_ai_loop()` 复用 `_decide_interruptible()`、`_trim_messages()`（多模态图片定权预算）与 `active_presenter()` 确认闸门
- **全厂商割接基线快照与双引擎回滚**（`cutover_rollback.py`）：统一持久化于 `backups\cutover_snapshots.json`（原子替换、绝不存密码）；建快照时先强制本地完整备份再经 `_create_native_checkpoint()` 尝试建立原生检查点（严格经 `_native_out_failed()` 拦截权限/闪存报错避免误判成功）；回滚时支持 Tier 1 原生原子指令与 Tier 2 配置树 Diff 引擎（`build_diff_rollback_plan()`，单值原值精确恢复 + 管理面风险提示 + `classify()` 安全闸门复检），执行前后均自动留存备份并自动做回滚后基线 Diff 复核；单设备由 `handle_special_goal()` 驱动，多设备批次由 `BatchManager` 配合 `/api/cutover/snapshots` 与 `/api/batch/cutover/*` 驱动
- **受控网络设备系统升级**（`os_upgrade.py`）：独立于 AI 聊天与安全闸门，由单实例线程安全的 `UpgradeManager` 配合 `/api/upgrade/*` 路由按四阶段状态机驱动（`precheck` → `upload` → `stage` → 主机名确认解锁的 `activate` + IOS-XR/Junos 后置操作）；支持外部 FTP、外部 SFTP、纯标准库单文件只读 `TempFtpServer`（`PASV` + `PORT` 主动模式）及 Paramiko **SFTP 直推**（直传 Juniper `/var/tmp/`，复用 SSH 凭据与跳板机隧道），传输结束或取消立即清理所有套接字与线程；所有日志与交付报告经 `mask_ftp_secrets()` 严格脱敏，绝不持久化任何 SSH、FTP 或 SFTP 密码

---

*NetKnife (NK) · by ivan · International Communication Instrument Co., Ltd.*
