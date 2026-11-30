# JiLife Mac desktop prerelease — release notes template

存档用途：每次 Mac 桌面版 dmg 发布到本站时复用的说明文案模板。改版本号/sha256/日期即可。
线上页面见 `../desktop.html`（中英双语同步，改文案要两边一起改）。

## Current release: 0.1.0-prerelease (2026-11-29)

- dmg: `JiLife-0.1.0-prerelease.dmg`（本站 `downloads/` 目录，文件名不含日期戳——URL 稳定）
- sha256: `066a0349d12df5daa6b2be4a6bfe358168c751e5af982b21d246beb25bd11309`
- size: 50.5 MB (52,907,926 bytes)
- 签名: Developer ID signed + Apple notarized（ stapler validated ）
- 系统要求: macOS 13+, **Apple Silicon only**（arm64-only build，非 universal——Intel 不支持）
- 验收报告: `~/DS Bot/jilife-notes/dmg-1346-acceptance-2026-11-29.md`
- 制品原始位置: `~/DS Bot/jilife-notes/build-artifacts/JiLife-0.1.0-prerelease-2026-11-29-signed.dmg`

## EN copy template

> A preview build of the JiLife desktop companion: browse and manage the
> timeline data your phone has been recording — same files, same device,
> nothing uploaded.
>
> System requirements: macOS 13 or later, Apple silicon.
> Install: open the dmg, drag JiLife into Applications, launch normally —
> signed and notarized, no warnings.
> Prerelease: expect rough edges; reads/writes the same on-device files as
> the phone app, nothing is sent anywhere.

## ZH copy template

> JiLife 桌面伴随应用的预览构建：在 Mac 上浏览、管理手机一直在记录的时间线数据——
> 同一批文件，同一台设备，不上传任何东西。
>
> 系统要求：macOS 13 或更高版本，Apple 芯片。
> 安装：打开 dmg，把 JiLife 拖进「应用程序」，正常启动——已签名并公证，无警告。
> 预览版：棱角还在；读写与手机应用相同的设备本地文件，不发送数据。

## Release checklist (下次发布)

1. 新 dmg 制品 sha256/size 与验收报告对账一致
2. 拷贝为 `downloads/JiLife-<version>.dmg`（稳定文件名；若旧版本保留则改名归档）
3. 更新 `desktop.html` 双语的版本号、文件名、size、sha256
4. 若架构变化（例如出 universal），同步改系统要求文案
5. 线上 curl 下载后 sha256 逐字节对账（防 CDN corruption）
6. 更新本文件的 Current release 段
