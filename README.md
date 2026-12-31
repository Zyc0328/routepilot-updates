# RoutePilot 9.1.5

[下载最新版 · Download the latest release](https://github.com/Zyc0328/routepilot-updates/releases/latest)

**首次安装**：下载下表中的 ZIP，解压前核对 SHA-256。**已安装 9.1.4**：先保存并导出，再点版本号检查更新。Mac 应用内更新只替换工作台。

**First install:** Download the ZIP for your platform and check its SHA-256 before extracting. **Using 9.1.4?** Save and export your work, then click the version number to check for updates. On Mac, this updates only the workbench.

| 平台 · Platform | 首装包 · Full package |
| --- | --- |
| Windows x64 | [RoutePilot_v9.1.5_Windows_x64.zip](https://github.com/Zyc0328/routepilot-updates/releases/download/v9.1.5/RoutePilot_v9.1.5_Windows_x64.zip) |
| macOS 14+ · Apple 芯片 / Apple silicon & Intel | [RoutePilot-9.1.5-macOS-universal.zip](https://github.com/Zyc0328/routepilot-updates/releases/download/v9.1.5/RoutePilot-9.1.5-macOS-universal.zip) |

**SHA-256 · 9.1.5 ZIP**

- Windows x64: `5f164a1fb26e8283868e96e9f2eb02e3abc849fe25bd8c8ff14db944c740b4a3`
- macOS: `defede0854001a2c9f95a3efab968aa666a1f95c486f89426ed0f8a97ed2f53a`

## 首次安装

在发布页 **Assets** 中选对应 ZIP。解压前按上方摘要核对 SHA-256。单独的 EXE、HTML 和 JSON 供应用更新使用。**Source code** 是 GitHub 自动生成的公开说明仓库归档，无需下载。

- **Windows** 需要 Microsoft Edge WebView2 Runtime。完整解压到可写的本地文件夹，保留所有 DLL 及原文件名，打开 `RoutePilot.exe`。如果存放资料的 D 盘暂时离线，请在首次使用提示中选“否”，接回原盘再打开。
- **macOS** 退出旧应用，解压通用包，将完整的 `RoutePilot.app` 放入“应用程序”。
- **9.0 用户** 先导出结果，退出旧版，保留原文件和本机资料，手动换装一次。

为兼容已有资料和更新通道，标题保留“工作台开发版”字样，请核对版本号。Windows 程序无发布者签名。Mac 应用仅有临时签名，未经 Apple 公证。应用内更新会验证清单签名和文件摘要。若校验失败或系统拦截，请停止并联系维护者。

## 9.1.5 新功能：车队自动规划

- 在「车队方案」设置工时、收入和装载条件，即可自动配车排线，无需预填车数。系统在本轮搜索中最多列出 3 套满足条件且比现状省钱的方案。
- 若历史站序缺失且月台受限，或原车型当前无可用车，历史重演可能不完整。即使部分费用可推定，也可能仅供试算。请核对同范围实际应付与人数后校准，无需放宽限制或编造站序。
- 逐人核对收入和行程后可应用到规划。请在修改、重算、撤销或离开「路线规划」和「车队方案」前下载路线与核算 CSV。

## 从 9.1.4 升级到 9.1.5

1. 先完成或取消任务，保存修改并导出结果。重启会结束当前会话，未保存的修改和试算会丢失。
2. 点版本号或 **事项进度 → 系统更新 → 检查更新**。核对 **v9.1.5**，选 **立即更新**。如曾切换来源，可在 **更新来源** 选 **恢复公开源**。下载时如有 **取消下载**，可取消后再检查。
3. 如出现保存确认，请先保存或导出，勾选“我已保存或导出需要保留的内容。”后点 **安装并重启**。安装时保持应用打开，等待自动重启。
4. **Windows** 若未自动重启，请等安装和退出完成，确认程序已关闭后再打开一次，核对版本。仍是旧版时从 **系统更新** 重试。请勿强制退出、重复启动、单独替换 EXE 或删除资料。
5. **Mac** 应用内更新只替换工作台。工作台显示 9.1.5 时，原生应用仍可为旧版本。如需同步更新原生应用，请退出后用完整通用包换装整个 `RoutePilot.app`。

更新后首次进入 **数据中心** 时会展开 **本次更新**。点 **知道了** 收起，点 **回看** 重新打开。如出现临时工作提示，按需选择 **恢复数据**。无法连接 GitHub 时可使用核验过的完整 ZIP，或将同一版本的 `latest.json` 与 Windows 更新 EXE 或 Mac 工作台 HTML 放在受信本地目录中，在 **更新来源** 填写该目录的完整路径。

## 数据与联网

导入资料留在本机。公开查新和下载会访问 GitHub，无需登录，不上传业务文件，服务端可见出口 IP。本版仅用随包离线地图，不请求在线图块。请勿将业务文件或敏感截图发到公开仓库。9.1.0 可手动启用在线底图，地图服务可见 IP 和浏览区域。

## First installation

Under **Assets**, choose the full ZIP for your platform from the table above. Verify its SHA-256 against the value above before extracting. The separate EXE, HTML and JSON files are for in-app updates. Skip **Source code**, GitHub’s archive of the public documentation repository.

- **Windows x64** requires Microsoft Edge WebView2 Runtime. Extract the entire ZIP into a writable local folder. Keep all DLLs and original file names together, then open `RoutePilot.exe`. If the D drive holding your data is offline, choose **No** at the first-use prompt and reconnect the drive before reopening.
- **macOS 14 or later** supports Apple silicon and Intel. Quit the old app, extract the universal ZIP and move the complete `RoutePilot.app` to Applications.
- **9.0 users** should export results, quit the old app and install manually once. Keep the original files and local data.

The title may show **Workbench development build** or **工作台开发版** for compatibility with existing data and the update channel. Check the version number. The Windows executable has no publisher signature. The Mac app is ad hoc signed without Apple notarization. RoutePilot verifies the update manifest signature and file digest. If verification fails or your system blocks the app, stop and contact the maintainer.

## New in 9.1.5: Fleet auto planning

- In Fleet scenarios, set hours, pay and load limits to assign vehicles and plan routes automatically without a target vehicle count. The search shows up to three qualifying plans that cost less than the current dispatch.
- If stop order is missing and dock capacity is limited, or the original vehicle type is unavailable, an incomplete replay may allow estimates only. Verify the actual payment and driver count for the same scope before calibrating. Keep limits intact and leave unknown stop orders blank.
- Check each driver’s pay and trips before applying a plan. Download Routes & costs CSV before editing, recalculating, undoing a change or leaving Route planning and Fleet scenarios.

## Updating from 9.1.4 to 9.1.5

1. Finish or cancel active tasks, save changes and export your results. Restarting ends the session and discards unsaved edits and estimates.
2. Click the version or open **Progress → System updates → Check for updates**. Verify **v9.1.5** and choose **Update now**. If you changed sources, use **Update source → Restore public source**. When available, **Cancel download** lets you stop and check again later.
3. If prompted, save or export first, then check “I have saved or exported the work I need.” and choose **Install and restart**. Leave the app open while it installs and wait for the automatic restart.
4. **On Windows**, if there is no restart, wait for installation and shutdown to finish. Once the app has closed, reopen it once and check the version. Retry through **System updates** if necessary. Avoid forced exits, extra launches, replacing the EXE alone or deleting data.
5. **On Mac**, in-app updates replace only the workbench. The native app can still be an earlier version when the workbench shows 9.1.5. To update the native app too, quit and replace the entire `RoutePilot.app` using the full universal ZIP.

**What’s new** opens on your first visit to **Data center** after the update. Choose **Got it** to collapse it and **Review** to reopen it. If prompted, choose **Restore data** to resume temporary work. If GitHub is unreachable, use the verified full ZIP. Alternatively, put `latest.json` and the Windows update EXE or Mac workbench HTML from the same release in a trusted local folder and enter its absolute path under **Update source**.

## Data and connections

Imported data stays on your device. Update checks and downloads contact GitHub, which can see your public IP. No sign-in is required and no business files are uploaded. This version uses bundled offline maps without requesting online tiles. Keep business files and sensitive screenshots out of the public repository. In 9.1.0, enabling optional online maps reveals your IP and viewing area to the map provider.
