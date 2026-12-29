# RoutePilot

[下载最新版 · Download the latest release](https://github.com/Zyc0328/routepilot-updates/releases/latest)

## 首次安装

在最新版发布页的 **Assets** 中下载对应平台的 ZIP。下表的 `X.Y.Z` 代表该页版本号。解压前按同一发布页的说明核对 ZIP 的 SHA-256。单独的 EXE、HTML 和 JSON 供应用内更新使用。GitHub 自动生成的 **Source code** 是公开说明仓库的归档，无需下载。

| 平台 · Platform | 首装包 · Full package |
| --- | --- |
| Windows x64 | `RoutePilot_vX.Y.Z_Windows_x64.zip` |
| macOS 14+ · Apple 芯片 / Apple silicon & Intel | `RoutePilot-X.Y.Z-macOS-universal.zip` |

- **Windows** 需要 Microsoft Edge WebView2 Runtime。完整解压到可写的本地文件夹，保留所有 DLL 及原文件名，打开 `RoutePilot.exe`。如果原来存放资料的 D 盘暂时离线，在首次使用提示中选“否”，接回原盘再打开。
- **macOS** 退出旧应用，解压通用包，将完整的 `RoutePilot.app` 放入“应用程序”再打开。
- **9.0 用户** 先保存并导出结果，退出旧版，手动换装一次。保留原文件和本机资料。

为兼容已有资料和更新通道，标题保留「工作台开发版」字样。首次安装后请核对版本号与下载页一致。Windows 程序无发布者签名。Mac 应用仅有临时签名，未经 Apple 公证。应用内会验证更新清单签名和文件摘要，系统仍会独立检查应用。若校验失败或系统拦截，请停止并联系维护者。

## 更新与慢网处理

9.1.2 完整应用将 Windows 和 Mac 的大文件下载总时限延长至 300 秒，断流超时仍为 15 秒。**下载本次更新仍受已安装版本限制。**

- **9.1.0 及以上** 启动时自动检查，恢复联网后重试。启动提醒可选“明天提醒”。点击版本号或进入“事项进度 → 系统更新”，选择“检查更新”，再选“稍后”或“立即更新”。如出现保存确认，请先保存或导出，再勾选“我已保存或导出需要保留的内容。”才可安装。完成或取消当前任务，保存结果后点“安装并重启”。遇到限流请稍后重试。
- **Windows 9.1.0 和 9.1.1** 仍可能在大文件下载到 90 秒时中止。请用已核验的完整 ZIP 换装，或使用受信目录。
- **Mac** 应用内更新只更换工作台。即使工作台显示 9.1.2 或“已是最新版本”，旧应用仍须换装完整的 9.1.2 `.app` 才能延长下载时限。
- 网络无法直连 GitHub 时，可用已核验的完整 ZIP，或在“更新来源”填写受信本地目录的完整路径。目录中应有同一发布的 `latest.json` 和对应的 Windows 更新 EXE 或 Mac 工作台 HTML。无需登录或更改安全设置。曾切换来源的用户可点“更新来源 → 恢复公开源”。

## 数据与联网

导入资料留在本机。公开查新和下载会联网访问 GitHub，无需登录，不上传业务文件。服务端可见出口 IP。9.1.1 起的公开版只用随包离线地图，不请求在线图块。旧版 9.1.0 可手动启用在线底图，地图服务可见 IP 和浏览区域。请保管好导出文件，勿将业务资料或敏感截图发到公开仓库。

## First installation

Under **Assets**, choose the full ZIP for your platform from the table above. Replace `X.Y.Z` with the version on that release page. Verify the ZIP’s SHA-256 against the **same release** before extracting it. The separate EXE, HTML and JSON files are for in-app updates. Skip **Source code**, which GitHub generates from the public documentation repository.

- **Windows x64** requires Microsoft Edge WebView2 Runtime. Extract the entire ZIP into a writable local folder. Keep all DLLs and original file names together, then open `RoutePilot.exe`. If the D drive that holds your data is offline, select **No** at the first-use prompt and reconnect it before reopening.
- **macOS 14 or later** supports Apple silicon and Intel. Quit the old app, extract the universal ZIP and move the complete `RoutePilot.app` to Applications.
- **9.0 users** should save and export their results, quit the old app and install manually once. Keep the original files and local data.

The title may show **Workbench development build** or **工作台开发版** for compatibility with existing data and the update channel. After a fresh install, check that the version matches the release page. The Windows executable has no publisher signature. The Mac app is ad hoc signed without Apple notarization. RoutePilot verifies update manifest signatures and file digests. Your system also checks the app. If verification fails or your system blocks it, stop and contact the maintainer.

## Updating on a slow connection

The full 9.1.2 apps for Windows and Mac allow 300 seconds for large downloads. The inactivity timeout remains 15 seconds. **The timeout in your installed version still applies when downloading this update.**

- Starting with version 9.1.0, RoutePilot checks for updates at startup and retries when the connection returns. The startup prompt offers **Remind me tomorrow**. Click the version or open **Progress → System updates**. Select **Check for updates**, then **Later** or **Update now**. If prompted, save or export your work, then enable installation by checking “I have saved or exported the work I need.” Finish or cancel tasks and save your work before choosing **Install and restart**. If rate limited, try again later.
- **Windows 9.1.0 and 9.1.1** can stop large downloads after 90 seconds. Use a verified full ZIP or a trusted local folder if it times out.
- On **Mac**, in-app updates replace only the workbench. Even if it shows 9.1.2 or **Up to date**, install the full 9.1.2 `.app` to get the longer native download timeout.
- If your network cannot reach GitHub directly, use a verified full ZIP or enter the absolute path of a trusted local folder under **Update source**. Include `latest.json` and the Windows update EXE or Mac workbench HTML from the same release. No sign-in or security setting changes are needed. If you previously changed the source, use **Update source → Restore public source** to switch back.

## Data and connections

Imported data stays on your device. Public checks and downloads contact GitHub without signing in or uploading business files. The service can see your public IP. Public releases from 9.1.1 use bundled offline maps only and make no online tile requests. In 9.1.0, enabling optional online maps reveals your IP and viewing area to the map provider. Protect exported files and keep business data and sensitive screenshots out of the public repository.
