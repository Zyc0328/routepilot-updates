# RoutePilot

[下载最新版 · Download the latest release](https://github.com/Zyc0328/routepilot-updates/releases/latest)

## 首次安装

在发布页 **Assets** 中选对应 ZIP，将下表的 `X.Y.Z` 换成发布版本。解压前按同页说明核对 SHA-256。单独的 EXE、HTML 和 JSON 供应用更新使用。**Source code** 是 GitHub 自动生成的公开说明仓库归档，无需下载。

| 平台 · Platform | 首装包 · Full package |
| --- | --- |
| Windows x64 | `RoutePilot_vX.Y.Z_Windows_x64.zip` |
| macOS 14+ · Apple 芯片 / Apple silicon & Intel | `RoutePilot-X.Y.Z-macOS-universal.zip` |

- **Windows** 需要 Microsoft Edge WebView2 Runtime。完整解压到可写的本地文件夹，保留所有 DLL 及原文件名，打开 `RoutePilot.exe`。如果存放资料的 D 盘暂时离线，请在首次使用提示中选“否”，接回原盘再打开。
- **macOS** 退出旧应用，解压通用包，将完整的 `RoutePilot.app` 放入“应用程序”。
- **9.0 用户** 先导出结果，退出旧版，保留原文件和本机资料，手动换装一次。

为兼容已有资料和更新通道，标题保留“工作台开发版”字样，请核对版本号。Windows 程序无发布者签名。Mac 应用仅有临时签名，未经 Apple 公证。应用内更新会验证清单签名和文件摘要。若校验失败或系统拦截，请停止并联系维护者。

## 9.1.3 有哪些变化

1. “导入线路”和“导入邮编”分行显示，可按返仓地点（SC）和邮编直接规划。
2. “已确认，忽略提醒”保留原统计。“不计入统计”按源行排除并重算。恢复该行后，同一行的所有问题都回到“待处理”，包括之前忽略的提醒。
3. 更新后首次进入“数据中心”会展开“本次更新”。点“知道了”收起，点“回看”重新打开。这份说明与“系统更新”的安装欢迎提示分开显示。

## 从 9.1.2 更新

1. 先完成或取消任务，保存修改并导出需要保留的结果。重启会丢失未保存的修改和试算。
2. **9.1.2** 默认匿名检查 GitHub 公开更新，恢复联网后重试。启动提醒可选“立即更新”或“明天提醒”。也可点版本号或“事项进度 → 系统更新”，选“检查更新”，核对 v9.1.3 后选“立即更新”或“稍后”。曾切换来源可用“更新来源 → 恢复公开源”。
3. 如出现保存确认，请先保存或导出，再勾选“我已保存或导出需要保留的内容。”后才可点“安装并重启”。确认前可选“返回”。下载中如有“取消下载”按钮，可取消后重新检查。安装时请保持应用打开，等待自动重启。

**Windows** 若未自动重启或仍显示旧版，请等安装和退出完成，确认程序已关闭后再打开一次核对版本，仍是旧版可从“系统更新”重试，勿强制退出、重复启动、单独替换 EXE 或删除资料。
4. **Mac** 应用内更新只更换工作台。旧应用可能仅在本次打开时记住“本次更新”已读状态。即使工作台已显示 9.1.3，仍需完整换装新版 `RoutePilot.app` 才能获得原生改动。

**回到 9.1.2 时**，含新版异常处置、规划日期或计费时段的会话可能显示“无法读取本地缓存”。请选择“跳过临时工作”，不要删除副本、清除或重新启用缓存。请在副本到期前用 9.1.3 打开并选择“恢复数据”，以免覆盖副本或把已排除的行重新计入。

无法直连 GitHub 或下载超时时，可用核验后的完整 ZIP，或在“更新来源”填写受信本地目录的完整路径，内放同一发布的 `latest.json` 和 Windows 更新 EXE 或 Mac 工作台 HTML。Windows 9.1.0 和 9.1.1 的大文件下载仍受 90 秒限制。遇到限流请稍后重试。

## 数据与联网

导入资料留在本机。公开查新和下载会访问 GitHub，无需登录，不上传业务文件，服务端可见出口 IP。本版仅用随包离线地图，不请求在线图块。请勿将业务文件或敏感截图发到公开仓库。9.1.0 可手动启用在线底图，地图服务可见 IP 和浏览区域。

## First installation

Under **Assets**, choose the full ZIP for your platform from the table above. Replace `X.Y.Z` with the release version. Verify its SHA-256 on the same release page before extracting. The separate EXE, HTML and JSON files are for in-app updates. Skip **Source code**, GitHub’s archive of the public documentation repository.

- **Windows x64** requires Microsoft Edge WebView2 Runtime. Extract the entire ZIP into a writable local folder. Keep all DLLs and original file names together, then open `RoutePilot.exe`. If the D drive holding your data is offline, choose **No** at the first-use prompt and reconnect the drive before reopening.
- **macOS 14 or later** supports Apple silicon and Intel. Quit the old app, extract the universal ZIP and move the complete `RoutePilot.app` to Applications.
- **9.0 users** should export results, quit the old app and install manually once. Keep the original files and local data.

The title may show **Workbench development build** or **工作台开发版** for compatibility with existing data and the update channel. Check the version number. The Windows executable has no publisher signature. The Mac app is ad hoc signed without Apple notarization. RoutePilot verifies the update manifest signature and file digest. If verification fails or your system blocks the app, stop and contact the maintainer.

## What’s new in 9.1.3

1. **Add routes** and **Add ZIPs** now use separate rows. You can plan directly by return depot (SC) and ZIP code.
2. **Acknowledge & ignore** leaves totals unchanged. **Exclude from totals** recalculates without the source row. Restoring that row returns all its issues to **Pending**, including ones you ignored.
3. **What’s new** opens on your first visit to **Data center** after an update. Choose **Got it** to collapse it and **Review** to reopen it. The **System updates** welcome message is separate.

## Updating from 9.1.2

1. Finish or cancel tasks, save changes and export results you need. Restarting discards unsaved edits and estimates.
2. **9.1.2** checks public GitHub releases anonymously by default and retries when the connection returns. At startup, choose **Update now** or **Remind me tomorrow**. Or click the version or **Progress → System updates**, choose **Check for updates**, verify v9.1.3 and select **Update now** or **Later**. If you changed sources, use **Update source → Restore public source**.
3. If prompted, save or export your work. To enable **Install and restart**, check “I have saved or exported the work I need.” Choose **Back** before confirming, or **Cancel download** when available and check again later. During installation, leave the app open until it restarts.

**Windows** users who see no restart or still see the old version should let installation and shutdown finish, reopen the app once to check the version and retry via **System updates** if needed (avoid forced exits, extra launches, replacing the EXE alone or deleting data).
4. On **Mac**, in-app updates replace only the workbench. Older apps may remember that you read **What’s new** only for the current session. Even if the workbench shows 9.1.3, replace the entire `RoutePilot.app` to get native changes.

**Returning to 9.1.2** may show **Cache unavailable** for a session with new issue decisions, planning dates or billing periods. Choose **Skip temporary work**. Do not delete the copy, clear the cache or turn caching back on. Before the copy expires, open 9.1.3 and choose **Restore data** to avoid overwriting it or counting excluded rows again.

If GitHub is unreachable or the download times out, use the verified full ZIP. Alternatively, enter a trusted folder’s absolute path under **Update source**. Include `latest.json` and the Windows update EXE or Mac workbench HTML from the same release. Windows versions 9.1.0 and 9.1.1 still have a 90-second download limit. If rate limited, try again later.

## Data and connections

Imported data stays on your device. Update checks and downloads contact GitHub, which can see your public IP. No sign-in is required and no business files are uploaded. This version uses bundled offline maps without requesting online tiles. Keep business files and sensitive screenshots out of the public repository. In 9.1.0, enabling optional online maps reveals your IP and viewing area to the map provider.
