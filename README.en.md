# Alexish NetScope

[Русский](README.md) · **English** · [Alexish AI](https://github.com/Alexish-AI)

**[Download for Windows · ZIP](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.2.0/Alexish-NetScope-0.2.0-Windows.zip)** · [Release 0.2.0](https://github.com/Alexish-AI/alexish-netscope-windows/releases/tag/v0.2.0) · [SHA-256](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.2.0/SHA256SUMS.txt) · [Discussions](https://github.com/Alexish-AI/alexish-netscope-windows/discussions)

NetScope puts an Internet meter and an optional VPN meter in the Windows tray. Open the strip charts to see when latency rose, how busy each connection was and how long recovery took. With VPN monitoring turned off, you get a single meter and three charts.

![Six synchronized Internet and VPN strip charts showing a simulated hour](docs/panel.png)

*The screenshots use simulated data. A fresh installation starts recording when you run it.*

## Getting started

**Windows 10 or 11 · .NET Framework 4.8 · Russian interface**. The app runs without an installer or administrator privileges. The executable is unsigned.

1. Download `Alexish-NetScope-0.2.0-Windows.zip`. In PowerShell, open the download folder and run `Get-FileHash .\Alexish-NetScope-0.2.0-Windows.zip -Algorithm SHA256`. Compare the result with the [published checksum](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.2.0/SHA256SUMS.txt).
2. If you have an older version running, right-click its tray icon and choose **Выход** (Exit). Extract the ZIP to a new folder and run `Alexish-NetScope.exe`. Existing recordings are preserved.
3. Choose your Internet adapter. Enable **Отслеживать VPN** (Monitor VPN) if your VPN has its own network adapter. A browser proxy without an adapter cannot be monitored separately.
4. Set the download rate for five green bars on each meter. Each chart has its own scale. Review **Пинг** (Latency) and **Замеры канала** (Bandwidth checks), then click **Запустить** (Start).

> **External checks are on by default.** Direct probes use the physical IPv4 adapter even when VPN monitoring is enabled. Test servers see the source address. For passive monitoring, turn off both **Проверять пинг** and **Проверять ширину канала в простое** in their respective tabs before starting.

## Reading the charts

| Chart | Reading |
| --- | --- |
| Ширина канала · Download bandwidth | **Порог** is the initial reference. **Оценка** is a lower bound observed during actual use. Both carry an ≈ sign. **Замер** is the result of the last short HTTPS download. |
| Трафик · Traffic | Blue shows downloads and red shows uploads. The label under each chart identifies its data source. |
| Пинг · Latency | HTTPS response time or TCP connection time on port 443. The target and method affect results, which can differ from ICMP and speed tests. |

Hover over the tray icon for details and the time of the last measurement. Click to show or hide the panel. Recording continues while the panel is hidden. Pin the window, scroll through history or step one second at a time with the arrow keys. Press **Home** to return to live data. Adjust both bandwidth pens from 1 to 5 pixels under **Панель**.

**Traffic accounting.** For Happ, NetScope reads local Xray counters at `127.0.0.1:11111` by default. The left chart shows `direct` and the right chart shows `proxy`. Only traffic routed through Happ is included. Missing counters leave gaps. With other VPNs the physical adapter total on the left can already include the VPN traffic shown on the right. Do not add these readings.

## Investigating an interruption

Press **Ctrl+J** on the panel or choose **Журнал событий** (Event journal) from the tray menu. Select an event to inspect both connections at the time. Double-click to open the corresponding second on the charts.

![Example VPN interruption and recovery in the event journal](docs/journal.png)

In this example, VPN latency rose from 84 to 320 ms while the direct connection remained stable. Two minutes later the VPN stopped responding, then recovered. The VPN route and the test server are both worth checking. Each suggested cause is a hypothesis based on the recorded evidence.

The journal keeps up to 2,000 events for seven days. Copy a report or save the last hour, day or week as offline HTML or UTF-8 text. Reports omit IP addresses, adapter names, hostnames and URLs. They include activity times and network readings. Review the report before sharing. NetScope does not send reports automatically.

## Network and storage use

- Latency is checked every 10 seconds by default, including under load. The default target is `1.1.1.1` with `8.8.8.8` as a backup. Set the targets and methods separately for the Internet and VPN.
- After 30 seconds of inactivity on both connections, NetScope can download up to 2 MiB per channel from Cloudflare. At the default 15-minute interval this can use up to 384 MiB of payload per day with two channels. Overhead, manual checks and restarts can increase usage. Sustained activity can leave an older measurement on screen.
- Windows handles DNS. VPN routing rules still apply. The program does not verify exit IP addresses. The journal uses existing readings. Settings and one-second samples are stored locally under `%LOCALAPPDATA%\Alexish\NetScope`.

## Feedback

[Discussions and ideas](https://github.com/Alexish-AI/alexish-netscope-windows/discussions) · [Report a bug](https://github.com/Alexish-AI/alexish-netscope-windows/issues/new) · [contact@alexish.ru](mailto:contact@alexish.ru)

This repository distributes Windows builds and documentation. GitHub’s automatic *Source code* archives contain the documentation and screenshots. Use the [Windows ZIP](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.2.0/Alexish-NetScope-0.2.0-Windows.zip) to get the app.
