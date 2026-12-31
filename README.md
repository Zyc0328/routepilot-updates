# RoutePilot

[下载最新版 · Download the latest release](https://github.com/Zyc0328/routepilot-updates/releases/latest)

## 首次安装

在发布页 **Assets** 中选对应 ZIP。解压前按同页说明核对 SHA-256。单独的 EXE、HTML 和 JSON 供应用更新使用。**Source code** 是 GitHub 自动生成的公开说明仓库归档，无需下载。

| 平台 · Platform | 首装包 · Full package |
| --- | --- |
| Windows x64 | `RoutePilot_v9.1.4_Windows_x64.zip` |
| macOS 14+ · Apple 芯片 / Apple silicon & Intel | `RoutePilot-9.1.4-macOS-universal.zip` |

- **Windows** 需要 Microsoft Edge WebView2 Runtime。完整解压到可写的本地文件夹，保留所有 DLL 及原文件名，打开 `RoutePilot.exe`。如果存放资料的 D 盘暂时离线，请在首次使用提示中选“否”，接回原盘再打开。
- **macOS** 退出旧应用，解压通用包，将完整的 `RoutePilot.app` 放入“应用程序”。
- **9.0 用户** 先导出结果，退出旧版，保留原文件和本机资料，手动换装一次。

为兼容已有资料和更新通道，标题保留“工作台开发版”字样，请核对版本号。Windows 程序无发布者签名。Mac 应用仅有临时签名，未经 Apple 公证。应用内更新会验证清单签名和文件摘要。若校验失败或系统拦截，请停止并联系维护者。

## 9.1.4 如何暂时剔除历史分组

1. 在 **路线规划** 选作业仓和历史业务日，打开 **核对历史匹配 → 待核**。暂时无法确认门店时，可在该组点 **暂时剔除**，无需填写 ID。该组不参与本次规划。原包裹、历史总量、匹配依据和计费保持不变，已纳入的件量不会再扣一次。
2. 可以跨页勾选。批量操作只处理当前筛选内选中的分组，请先核对按钮上的组数和件数。**当前筛选内没有勾选时，批量操作覆盖筛选结果的所有页**。暂时剔除和恢复都遵循此规则。确认前可取消。
3. 在 **已暂时剔除** 中点 **恢复** 可将该组退回待核，正式导出会再次受限。已查到门店时，也可直接在该行填入本仓唯一的门店 ID，核对后点 **确认选择**。如需更新原始资料，请补齐源文件的 ID 后重新导入并核对匹配结果。
4. 暂时剔除只对本次会话的当前仓和业务日有效。包裹换批、门店资料更新或重新打开应用后会重新计算。导出前请核对历史、纳入、暂时剔除和实排件数。仍有待核或匹配到已排除门店的件量时，不能正式导出。
5. 使用历史件量时，纳入或实排为零都不能优化或正式导出。没有纳入量时，先核对匹配和门店筛选。在表内确认门店 ID 后，手动设置的 0 件仍会保留。若已匹配门店被手调为 0，点 **查看门店件量**，在对应门店点 **恢复历史件量** 或填写正数。

## 从 9.1.3 直接更新

1. 先完成或取消任务，保存修改并导出结果。重启会结束当前会话，未保存的修改和试算会丢失。
2. 点版本号或 **事项进度 → 系统更新 → 检查更新**。核对 **v9.1.4**，选 **立即更新**。如曾切换来源，可在 **更新来源** 选 **恢复公开源**。下载时如有 **取消下载**，可取消后再检查。
3. 如出现保存确认，请先保存或导出，勾选“我已保存或导出需要保留的内容。”后点 **安装并重启**。安装时保持应用打开，等待自动重启。
4. **Windows** 若未自动重启，请等安装和退出完成，确认程序已关闭后再打开一次，核对版本。仍是旧版时从 **系统更新** 重试。请勿强制退出、重复启动、单独替换 EXE 或删除资料。
5. **Mac** 应用内更新只替换工作台。工作台显示 9.1.4 时，原生应用仍可为旧版本。如需同步更新原生应用，请退出后用完整通用包换装整个 `RoutePilot.app`。

更新后首次进入 **数据中心** 时会展开 **本次更新**。点 **知道了** 收起，点 **回看** 重新打开。如出现临时工作提示，按需选择 **恢复数据**。无法连接 GitHub 时可使用核验过的完整 ZIP，或将同一版本的 `latest.json` 与 Windows 更新 EXE 或 Mac 工作台 HTML 放在受信本地目录中，在 **更新来源** 填写该目录的完整路径。

## 数据与联网

导入资料留在本机。公开查新和下载会访问 GitHub，无需登录，不上传业务文件，服务端可见出口 IP。本版仅用随包离线地图，不请求在线图块。请勿将业务文件或敏感截图发到公开仓库。9.1.0 可手动启用在线底图，地图服务可见 IP 和浏览区域。

## First installation

Under **Assets**, choose the full ZIP for your platform from the table above. Verify its SHA-256 on the same release page before extracting. The separate EXE, HTML and JSON files are for in-app updates. Skip **Source code**, GitHub’s archive of the public documentation repository.

- **Windows x64** requires Microsoft Edge WebView2 Runtime. Extract the entire ZIP into a writable local folder. Keep all DLLs and original file names together, then open `RoutePilot.exe`. If the D drive holding your data is offline, choose **No** at the first-use prompt and reconnect the drive before reopening.
- **macOS 14 or later** supports Apple silicon and Intel. Quit the old app, extract the universal ZIP and move the complete `RoutePilot.app` to Applications.
- **9.0 users** should export results, quit the old app and install manually once. Keep the original files and local data.

The title may show **Workbench development build** or **工作台开发版** for compatibility with existing data and the update channel. Check the version number. The Windows executable has no publisher signature. The Mac app is ad hoc signed without Apple notarization. RoutePilot verifies the update manifest signature and file digest. If verification fails or your system blocks the app, stop and contact the maintainer.

## Setting aside history groups in 9.1.4

1. In **Route planning**, choose the warehouse and historical service day, then open **Review matches → Pending**. If you cannot identify a store yet, choose **Set aside** on its row. No ID is required. The group stays out of this plan. Original parcels, historical totals, match evidence and billing stay unchanged. Setting aside a pending group does not subtract its pieces again from the included total.
2. Check the group and piece counts on the batch button. You can select across pages. Only eligible groups checked within the current filter are affected. **If nothing is checked within that filter, the action covers every page of filtered results.** This applies to both **Set aside** and **Restore**. You can cancel before confirming.
3. Under **Set aside**, choose **Restore** to return a group to **Pending** and block final exports again. If you know the store, you can instead enter its unique ID for this warehouse directly on the row, review the match and choose **Confirm**. To correct the source data, add the missing IDs to the file, reimport it and check the matches again.
4. Decisions apply only to this session, warehouse and service day. Replacing the parcel batch, changing store records or reopening the app triggers a fresh calculation. Check history, included, set-aside and planned quantities before exporting. Pending groups and pieces at excluded stores still block final exports.
5. With historical volume, zero included or planned pieces block optimization and final exports. If nothing is included, review matches and store filters. Assigning a store ID preserves a manual zero. For a matched store set to zero, choose **Review store volume**, then **Restore history** on that row or enter a positive quantity.

## Updating directly from 9.1.3

1. Finish or cancel active tasks, save changes and export your results. Restarting ends the session and discards unsaved edits and estimates.
2. Click the version or open **Progress → System updates → Check for updates**. Verify **v9.1.4** and choose **Update now**. If you changed sources, use **Update source → Restore public source**. When available, **Cancel download** lets you stop and check again later.
3. If prompted, save or export first, then check “I have saved or exported the work I need.” and choose **Install and restart**. Leave the app open while it installs and wait for the automatic restart.
4. **On Windows**, if there is no restart, wait for installation and shutdown to finish. Once the app has closed, reopen it once and check the version. Retry through **System updates** if necessary. Avoid forced exits, extra launches, replacing the EXE alone or deleting data.
5. **On Mac**, in-app updates replace only the workbench. The native app can still be an earlier version when the workbench shows 9.1.4. To update the native app too, quit and replace the entire `RoutePilot.app` using the full universal ZIP.

**What’s new** opens on your first visit to **Data center** after the update. Choose **Got it** to collapse it and **Review** to reopen it. If prompted, choose **Restore data** to resume temporary work. If GitHub is unreachable, use the verified full ZIP. Alternatively, put `latest.json` and the Windows update EXE or Mac workbench HTML from the same release in a trusted local folder and enter its absolute path under **Update source**.

## Data and connections

Imported data stays on your device. Update checks and downloads contact GitHub, which can see your public IP. No sign-in is required and no business files are uploaded. This version uses bundled offline maps without requesting online tiles. Keep business files and sensitive screenshots out of the public repository. In 9.1.0, enabling optional online maps reveals your IP and viewing area to the map provider.
