# RoutePilot

[下载最新版 · Download the latest release](https://github.com/Zyc0328/routepilot-updates/releases/latest)

## 首次安装

在 **Assets** 中下载对应平台的 ZIP，核对发布说明中的 SHA-256。单独的 EXE、HTML 和 JSON 供应用内更新使用。**Source code** 是 GitHub 自动生成的公开说明仓库归档，无需下载。

- **Windows x64** 需要 Microsoft Edge WebView2 Runtime。完整解压到可写的本地文件夹，保留所有 DLL 和原文件名，双击 `RoutePilot.exe`。如果曾使用的 D 盘暂时离线，首次使用提示请选择“否”，接回原盘再打开。
- **macOS 14 或更高版本** 选择通用 ZIP，支持 Apple 芯片和 Intel。解压后将 `RoutePilot.app` 拖到“应用程序”，再打开。

为兼容已有资料和更新通道，标题保留了「工作台开发版」字样。打开后，核对版本号为 **v9.1.1** 即可。

9.1.1 Windows 首装程序未做发布者签名，Mac 应用仅有临时签名，未经 Apple 公证。应用内更新会验证清单签名和文件摘要，系统仍会独立检查应用。如果校验失败或系统阻止打开，请停止并联系维护者。

## 更新与数据

- **9.0** 先导出要保留的结果，退出旧版，手动安装一次新版。保留原文件和本机资料。
- **9.1.0 及以上版本** 启动后自动检查，恢复联网后重试。启动提醒可选“明天提醒”。也可点击版本号或“事项进度 → 系统更新”。如果曾切换过更新来源，先点“更新来源 → 恢复公开源”。点“检查更新”后可选“稍后”或“立即更新”。完成任务并保存结果，再点“安装并重启”。遇到限流请稍后再试。9.1.1 新版应用会显示下次可检查时间。
- 如果公司网络无法直连 GitHub，请使用已核验的完整 ZIP 安装，或在“更新来源”中选择受信任的本地更新目录。无需登录或更改安全设置。
- **Mac** 应用内只更新工作台。使用 9.1.0 的用户如需新版原生功能，请换装完整的 macOS 应用。
- 导入数据留在本机。公开查新会联网访问 GitHub，无需登录，不上传业务文件。服务端能看到请求的出口 IP。**9.1.1 公开版** 只使用随包离线地图，不请求在线地图图块。旧版 9.1.0 可手动启用在线底图，启用后地图服务可看到 IP 和浏览区域。请妥善保管导出文件，勿将业务资料或敏感截图发到公开仓库。

## First installation

Under **Assets**, download the ZIP for your platform and compare its SHA-256 with the release notes. The separate EXE, HTML and JSON files are for in-app updates. Skip **Source code**. GitHub generates these archives from the public documentation repository.

- **Windows x64** requires Microsoft Edge WebView2 Runtime. Extract the entire ZIP into a writable local folder. Keep all DLLs and original file names together, then open `RoutePilot.exe`. If a previously used D drive is offline, select **No** at the first-use prompt and reconnect it.
- **macOS 14 or later** supports Apple silicon and Intel through the universal ZIP. Extract it, drag `RoutePilot.app` to Applications and open it.

The title may show **Workbench development build** or **工作台开发版**. We kept this label for compatibility with existing data and the update channel. Check that the version reads **v9.1.1**.

The 9.1.1 Windows executable has no publisher signature. The Mac app is ad hoc signed and has no Apple notarization. RoutePilot verifies update manifest signatures and file digests. Your system runs its own trust checks. If verification fails or your system blocks the app, stop and contact the maintainer.

## Updates and data

- **9.0** users should export their work, quit the old app and install the new package manually once. Keep the original files and local data.
- **RoutePilot 9.1.0 and later** checks for updates at startup and retries when the connection returns. The startup prompt offers **Remind me tomorrow**. Click the version number or open **Progress → System updates**. If you previously changed the update source, select **Update source → Restore public source**. Select **Check for updates**, then **Later** or **Update now**. Finish tasks and save your work before selecting **Install and restart**. If rate limited, try again later. The 9.1.1 app shows when you can retry.
- If your workplace network cannot connect directly to GitHub, install from a verified full ZIP or select a trusted local update folder under **Update source**. No sign-in or changes to security settings are required.
- **Mac** in-app updates cover the workbench only. If you use 9.1.0, install the full 9.1.1 app to get native updates.
- Imported data stays on your device. Public update checks contact GitHub without signing in or uploading business files. The service can see your public IP. **Public version 9.1.1** uses bundled offline maps only and makes no online tile requests. Version 9.1.0 lets you opt into online maps, which reveal your IP and viewing area to the map provider. Protect exported files and keep business data and sensitive screenshots out of the public repository.
