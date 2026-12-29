# Alexish NetScope

[Русский](README.md) · **English** · [Alexish AI](https://github.com/Alexish-AI)

**[Download installer 0.3.0 (EXE)](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.3.0/Alexish-NetScope-Setup-0.3.0.exe)** · **[Download portable version 0.3.0 (ZIP)](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.3.0/Alexish-NetScope-0.3.0-Windows.zip)**

[Release 0.3.0](https://github.com/Alexish-AI/alexish-netscope-windows/releases/tag/v0.3.0) · [SHA-256 EXE](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.3.0/SHA256-Setup.txt) · [SHA-256 ZIP](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.3.0/SHA256SUMS.txt) · [Discussions](https://github.com/Alexish-AI/alexish-netscope-windows/discussions)

NetScope puts an Internet meter and an optional VPN meter in the Windows tray. Open the strip charts to see when latency rose, how busy each connection was and how long recovery took. With VPN monitoring turned off, you get a single meter and three charts.

![Six synchronized Internet and VPN strip charts showing a simulated hour](docs/panel.png)

*The screenshots use simulated data. A fresh installation starts recording when you run it.*

## 11 languages in the app and installer

Choose **Interface language** in Settings to switch the panel, tray menu, tooltips, settings, journal and help without restarting. On first launch, NetScope uses your Windows display language and falls back to English if needed.

Choose from English, Russian, German, French, Spanish, Brazilian Portuguese, Simplified Chinese, Japanese, Arabic, Hindi and Bengali.

- Press **F1** on the panel or in Settings for help. You can also open **QuickStart.html** from the app folder before running NetScope. All translations work offline.
- Press **Ctrl+J** on the panel and choose **Report language** in the journal. You can keep your interface in one language and copy or save an HTML or TXT report in another.

## Getting started

**Windows 10 or 11 · .NET Framework 4.8 · App and installer in 11 languages**

Choose one download. If NetScope is already running, select **Exit** from its tray menu before starting the new copy.

- **Installer (EXE)**. Run **Alexish-NetScope-Setup-0.3.0.exe**, choose a language and folder, then select **Install**. You’ll find Alexish NetScope in the Start menu. A desktop shortcut is optional. The default folder requires no administrator rights. To uninstall, go to Windows **Settings → Apps** or run the installer again.
- **Portable (ZIP)**. Extract **Alexish-NetScope-0.3.0-Windows.zip** to a separate folder and open **Alexish-NetScope.exe**. No installation is required.

Both downloads contain the same app and share the settings and history for your Windows account. When you upgrade from 0.2.0, NetScope keeps your recordings, imports the last seven days of events and leaves the original journal intact. Uninstalling NetScope keeps your settings and history.

The installer and app are unsigned. In PowerShell, run `Get-FileHash .\Alexish-NetScope-Setup-0.3.0.exe -Algorithm SHA256` or `Get-FileHash .\Alexish-NetScope-0.3.0-Windows.zip -Algorithm SHA256` and compare the result with the matching SHA-256 checksum above.

### Configuration

1. Choose your Internet adapter. Enable **Monitor VPN** if your VPN has its own network adapter. A browser proxy without an adapter cannot be monitored separately.
2. Set the download rate for five green bars on each meter. Each chart has its own scale. Review **Ping** and **Bandwidth tests**, then click **Start**.

> **External checks are on by default.** Direct probes use the physical IPv4 adapter even when VPN monitoring is enabled. Test servers see the source address. For passive monitoring, turn off both **Check latency** and **Test bandwidth when idle** in their respective tabs before starting.

## Reading the charts

| Chart | Reading |
| --- | --- |
| Bandwidth | **TARGET** is the initial reference. **ESTIMATE** is a lower bound observed during actual use. Both carry an ≈ sign. **TEST** is the result of the last short HTTPS download. |
| Traffic | Blue shows downloads and red shows uploads. The label under each chart identifies its data source. |
| Ping | HTTPS response time or TCP connection time on port 443. The target and method affect results, which can differ from ICMP and speed tests. |

Hover over the tray icon for details and the time of the last measurement. Click to show or hide the panel. Recording continues while the panel is hidden. Pin the window, scroll through history or step one second at a time with the arrow keys. Press **Home** to return to live data. Adjust both bandwidth pens from 1 to 5 pixels under **Panel**.

**Traffic accounting.** For Happ, NetScope reads local Xray counters at `127.0.0.1:11111` by default. The left chart shows `direct` and the right chart shows `proxy`. Only traffic routed through Happ is included. Missing counters leave gaps. With other VPNs the physical adapter total on the left can already include the VPN traffic shown on the right. Do not add these readings.

## Investigating an interruption

Press **Ctrl+J** on the panel or choose **Event journal** from the tray menu. Select an event to inspect both connections at the time. Double-click to open the corresponding second on the charts.

![Example VPN interruption and recovery in the event journal](docs/journal.png)

In this example, VPN latency rose from 84 to 320 ms while the direct connection remained stable. Two minutes later the VPN stopped responding, then recovered. The VPN route and the test server are both worth checking. Each suggested cause is a hypothesis based on the recorded evidence.

The journal keeps up to 2,000 events for seven days. Copy a report or save the last hour, day or week as offline HTML or UTF-8 text. Reports omit IP addresses, adapter names, hostnames and URLs. They include activity times and network readings. Review the report before sharing. NetScope does not send reports automatically.

## Network and storage use

- Latency is checked every 10 seconds by default, including under load. The default target is `1.1.1.1` with `8.8.8.8` as a backup. Set the targets and methods separately for the Internet and VPN.
- After 30 seconds of inactivity on both connections, NetScope can download up to 2 MiB per channel from Cloudflare. At the default 15-minute interval this can use up to 384 MiB of payload per day with two channels. Overhead, manual checks and restarts can increase usage. Sustained activity can leave an older measurement on screen.
- Windows handles DNS. VPN routing rules still apply. The program does not verify exit IP addresses. The journal uses existing readings. Settings and one-second samples are stored locally under `%LOCALAPPDATA%\Alexish\NetScope`.

## Feedback

[Discussions and ideas](https://github.com/Alexish-AI/alexish-netscope-windows/discussions) · [Report a bug](https://github.com/Alexish-AI/alexish-netscope-windows/issues/new) · [contact@alexish.ru](mailto:contact@alexish.ru)

This repository distributes Windows builds and documentation. GitHub’s automatic *Source code* archives contain the documentation and screenshots. Use the EXE installer or the portable ZIP linked at the top of this page.
