# DualAudio for Windows

DualAudio lets two people listen to the same Windows audio on different devices. Keep your game on a headset, add a second pair of headphones, or send a copy to a display. The original app keeps playing directly to its chosen output.

![DualAudio signal flow: Windows audio plays directly on the primary device while DualAudio mirrors the same mix to additional playback devices.](assets/53ef9ada-4a0d-423a-a004-7e71e3f29148.png)

> [!IMPORTANT]
> **Unsigned application — Microsoft Defender SmartScreen warning**
>
> DualAudio is currently not digitally signed. Windows may display a Microsoft Defender SmartScreen warning ("Windows protected your PC") when you launch the downloaded application. Download only from the official GitHub Releases page and verify the published SHA-256 checksum before running it. The checksum verifies file integrity, not publisher identity.

## Download DualAudio v0.2.0 for Windows 10 and 11 (x64)

| [⬇ Download DualAudio.exe][exe] | [⬇ Download portable ZIP][zip] | [⬇ SHA-256 checksums][sha] |
| :---: | :---: | :---: |
| App only | App and documentation | Verify your download |

**DualAudio is completely free to download and use. No payment is required.**

DualAudio contains no advertisements, subscriptions, or telemetry.

[Releases and changelog](https://github.com/Danielify96/Windows-DualAudio/releases) · [Privacy](#privacy) · [Test results](#test-results) · [Report an issue](https://github.com/Danielify96/Windows-DualAudio/issues)

## Get started

DualAudio targets **Windows 10 and Windows 11 x64**. You need two working Windows playback endpoints with shared-mode WASAPI support. No separate runtime, virtual cable, custom driver or administrator account is required for normal use.

1. Choose the EXE or ZIP above. Both include the same app. GitHub’s automatic **Source code** archives contain only this README. Use one of the downloads above to get the app.
2. Compare your file's SHA-256 with the matching line in `SHA256SUMS.txt` from the same release. In PowerShell, run `Get-FileHash .\DualAudio.exe -Algorithm SHA256` or substitute the ZIP name. The app is unsigned. The checksum verifies the file against the published value. It cannot prove the publisher’s identity.
3. Extract the ZIP into a folder you control, or put the single executable there. Run `DualAudio.exe`. Quit the previous version using its tray menu before switching builds.
4. Start playback in a game, browser or music player. Set **Primary source** to the device where you can already hear that app, or choose **Follow Windows default**.
5. Choose **Add output**, select a different playback device and click **Start mirroring**. Start at a comfortable volume. Use **Test sound** to check the selected mirror.

### What gets mirrored?

The **primary** is the playback endpoint DualAudio listens to using Windows loopback. It still plays audio directly. A **mirror** is an independent copy of that mix. You can configure up to eight mirrors, subject to driver and system limits. Use the numbered selector to switch between them. Each slot keeps its volume, mute and extra delay when you swap devices.

DualAudio leaves the Windows default device alone. **Changing the primary changes what DualAudio listens to.** If your apps still play through the old device, change their output in the app or in the Windows volume mixer. An app with a separate communications output may use a different endpoint.

Every connected output appears in both pickers. Gray entries tell you which role a device has. Select one to swap roles. Adding the primary as a new mirror uses an available alternative primary, preferring the free Windows default. With no suitable replacement the previous setup stays in place. Removing a mirror frees its device immediately.

## Synchronization and playback

| Control | When to use it |
| --- | --- |
| Low Latency | Try this with reliable devices when a small software buffer matters most. |
| Balanced | Start here for normal listening. |
| Stable | Try this if you hear clicks or short gaps. A larger buffer adds delay. |
| Added delay | Delay an early mirror by 0–1000 ms. Start at zero and increase in small steps. |
| Auto reconnect | Retry unavailable streams and respond to device and format changes. |

**Bluetooth tip.** For better synchronization between Bluetooth and non-Bluetooth devices, try using the Bluetooth device as your primary output. This may reduce the perceived audio delay between devices.

When DualAudio detects a Bluetooth mirror and a known non-Bluetooth primary, **Use Bluetooth as primary** swaps the roles. Then send playback to the Bluetooth device. For the lowest gaming latency, direct playback to your gaming headset may work better. Compare both arrangements with the same audio.

The queue reading measures buffered audio. Estimated software latency includes the queued audio and render padding. Wireless encoding, device electronics and acoustic delay can add time that Windows cannot measure here. The primary cannot be advanced or delayed by DualAudio.

## Language, controls and startup

- A new profile starts in English regardless of Windows language or region. Use the globe at the top right or **Settings → Language** to choose **English (EN)** or **Norsk (NO)**. Both selectors change together during playback. Factory reset requires confirmation, stops mirroring and restores English.
- The first run after v0.1.0 imports a valid saved language and routing profile. The old format stored a single language value, so an old default and a deliberate selection look identical. A saved Norwegian profile stays Norwegian.
- Choose system, light or dark appearance. Use Tab and Shift+Tab to navigate, Space or Enter to activate a button and Esc to return from settings. Arrow keys adjust volume or delay. Shift changes the step to ten. Home and End go to the limits.
- With **Minimize to tray** enabled, closing or minimizing hides the window. Open it from the tray or right-click to start, stop or quit. **Start with Windows** is optional and starts a saved route at sign-in. Toggle it off and back on if you move the executable.

## Devices and limits

DualAudio uses endpoints exposed by Windows. Potential outputs include USB headsets, 2.4 GHz receivers, DACs, internal and external sound cards, speakers, analog jacks, HDMI, DisplayPort, S/PDIF and existing virtual devices. Bluetooth Classic and LE Audio depend on the endpoint, Windows version and driver. The connection label reflects available Windows properties. A wireless USB receiver can appear as USB. Unknown transports are labeled as such.

- For tested configurations, see [Test results](#test-results). Compatibility and latency vary across devices. Display audio alone does not identify the cable standard.
- Loopback captures the shared playback mix. Protected content, exclusive playback, apps routed elsewhere or unsupported driver formats may prevent mirroring.
- Mirrors carry stereo. Multichannel inputs are folded down and Windows adapts the stream to the target format. There is no discrete surround passthrough.
- Opening a headset microphone may switch Bluetooth profiles and lower fidelity. Device or profile changes may briefly interrupt a stream. A new endpoint with ambiguous identity may require manual selection.
- Avoid external mixer routes that send a mirror back to the primary. Distinct endpoint IDs cannot rule out feedback in another program.

## Updates

**Settings → Updates** shows the installed version, last check and release information. Automatic checks are enabled at launch and then every 24 hours. Turn them off there or choose **Check for updates** manually. Audio works offline.

Review the release notes and choose **Update and restart** to approve installation, or **Later** to defer it. DualAudio verifies the official portable ZIP, saves preferences and replaces the executable. It tries to resume active mirroring. It keeps the previous executable alongside the new one for recovery. Download the ZIP again if you want updated local documentation.

For a read-only folder, download and verify the new build manually, quit from the tray and extract it to a writable folder. Keep your existing settings. If an update fails to launch, see `SECURITY.md` in the portable ZIP for recovery steps.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Test sound works but music is silent | Match the primary to the output used by the music player. Check per-app routing and shared mode. |
| A device is missing or busy | Reconnect it in Windows, close exclusive-mode apps and check the device format. Re-select it if its identity has changed. |
| Echo or uneven sync | Start with zero added delay, compare both primary choices and delay the earlier mirror. Check for another active mixer route. |
| Bluetooth quality drops during a call | Try another microphone or a stereo playback profile if Windows offers one. |
| Update check fails | Continue listening. Retry later or open the official Releases page. A GitHub rate limit can affect multiple users on one network. |

For support, use [GitHub Issues](https://github.com/Danielify96/Windows-DualAudio/issues) with a minimal reproduction and anonymized device types.

## Privacy

DualAudio processes audio locally. It sends no audio, device inventory or usage statistics to the developer. Device names and IDs, playback settings and error logs stay in `%LOCALAPPDATA%\DualAudio`. Check screenshots and logs for personal information before sharing them.

Automatic update checks contact GitHub. You can disable them in **Settings → Updates**. The portable ZIP includes the full privacy notice and security guidance.

## Test results

Testing on Windows 11 included Bluetooth earbuds, USB wireless headsets, digital and display outputs, and virtual endpoints. Two muted mirrors ran for four hours without recorded buffer underruns or dropped frames. We also tested 500 start/stop cycles, live language changes and recovery from an interrupted upgrade. Windows 10 and Bluetooth LE Audio remain unverified. The full test report is in the portable ZIP.

Developed by [Danielify96](https://github.com/Danielify96/Windows-DualAudio)

[exe]: https://github.com/Danielify96/Windows-DualAudio/releases/download/v0.2.0/DualAudio.exe
[zip]: https://github.com/Danielify96/Windows-DualAudio/releases/download/v0.2.0/DualAudio-v0.2.0-win-x64.zip
[sha]: https://github.com/Danielify96/Windows-DualAudio/releases/download/v0.2.0/SHA256SUMS.txt
