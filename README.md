<p align="center">
  <img src="assets/lantern-hero.svg" alt="Lantern — Every screen. Every computer. Free. Brightness control for Windows and Mac." width="100%">
</p>

<p align="center">
  Control brightness across your Macs and Windows PCs for free.
  <br>
  No account required. Try Lantern Pro for 7 days, then keep Free or upgrade for $4.99 once.
</p>

<p align="center">
  <a href="https://khaosstudio.com/lantern/#experience">Try the interactive demo</a> &nbsp; · &nbsp;
  <a href="https://github.com/snacbot/lantern-releases/releases">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/snacbot/lantern-releases/issues">Get help</a> &nbsp; · &nbsp;
  <a href="https://buymeacoffee.com/khaosstudios">Buy Me a Coffee</a>
</p>

Matching two screens? [Compare them in your browser for free](https://khaosstudio.com/lantern/monitor-brightness-test/). Open the test on each monitor, then adjust one screen until the shades look alike. No account or installation needed.

## Find your Lantern

| Windows | Mac · Public preview |
| :--- | :--- |
| **[Download for Windows ↗](https://github.com/snacbot/lantern-releases/releases/latest/download/Lantern-setup.exe)** | **[Download for Mac ↗](https://github.com/snacbot/lantern-releases/releases/download/mac-v3.16.3/Lantern.dmg)** |
| Windows 10 or later · x64 | macOS 13 or later · Apple Silicon & Intel |
| Run setup, then find Lantern in your system tray. | Open the DMG, drag Lantern to Applications, then open it. |
| [Windows release notes](https://github.com/snacbot/lantern-releases/releases/latest) | [Mac preview notes](https://github.com/snacbot/lantern-releases/releases/tag/mac-v3.16.3) |

Usage analytics have been on by default since 0.3.16. Existing opt-outs are preserved. Turn off **Share usage analytics** in **Settings → About & Updates**. [Privacy details](https://khaosstudio.com/privacy#lantern).

**The Windows installer is unsigned.** Windows may show an unknown publisher or SmartScreen warning. Lantern verifies in-app updates with a separately signed manifest.

<details>
<summary><strong>Prefer Homebrew?</strong></summary>

```sh
brew install --cask snacbot/tap/lantern
```

Use the full cask name above: `brew install --cask lantern` installs an unrelated app.
Both apps use `Lantern.app`, so they cannot share an applications folder.

</details>

## Free or Pro?

| Lantern Free | Lantern Pro · $4.99 USD once |
| :--- | :--- |
| Adjust one display, a computer or all connected computers | Save groups and presets across computers |
| Pair computers individually on your local network | Create a shared private code and control screens from your phone |
| Use basic brightness shortcuts and restore to 100% | Customize shortcuts, automate changes and use the Stream Deck plugin |
| Use hardware brightness or software dimming where supported | Adjust advanced monitor controls on compatible displays |

## Small setup. Everyday comfort.

1. **Install Lantern** on the computers you want to control.
2. **Open the tray or menu bar icon.** Move one display’s slider a little, then back. If nothing changes, [check your monitor and dock](https://khaosstudio.com/lantern/external-monitor-brightness/).
3. **Want to adjust a second computer?** Update both computers to the latest release. On a trusted local network, pair them individually in **Settings → Network**. With Pro you can also create a private code to share across your computers.

Hardware brightness depends on your monitor, cable and dock. Software dimming darkens the image while Lantern is running; it does not turn off the physical backlight.

## Good to know

<details>
<summary><strong>Compatibility & the Mac preview</strong></summary>

Windows targets Windows 10 or later on x64. Mac targets macOS 13 or later on Apple Silicon and Intel and remains a public preview.

Mac external hardware DDC control requires Apple Silicon and a compatible connection. Intel external displays and DisplayLink can use software dimming. Compatibility varies by display and dock; broader testing of older macOS versions, Intel, sleep/wake, hotplug and fullscreen/Spaces remains in progress.

Experimental display power tests are separate from everyday brightness controls. DisplayLink backlight-off is not a verified feature.

</details>

<details>
<summary><strong>Restore brightness quickly</strong></summary>

| Windows | Mac |
| :--- | :--- |
| **Ctrl + Alt + Home** | **Control + Option + Command + R** |

Both shortcuts restore local screens to 100%. Current Windows and Mac releases also support shaking your pointer to restore brightness. Change this in **Settings → General**.

</details>

<details>
<summary><strong>Automatic updates & upgrading</strong></summary>

Current releases download and verify signed updates, preserve settings and restart Lantern to apply them. Windows and Mac receive their own platform updates.

**Does a computer still show a lock after its trial?** Open **Settings → About & Updates** on that computer and restart Lantern to finish any pending update. Older versions can keep enforcing the previous trial limit until they restart. Manual brightness control is free on the current version.

If Lantern lives in Program Files, run the latest Windows setup interactively once and approve the move to your user folder. Ordinary startup and subsequent automatic updates need no administrator approval. Protected Mac installation folders may require system authorization.

</details>

<details>
<summary><strong>Unattended Windows setup</strong></summary>

Download [Lantern-setup.exe](https://github.com/snacbot/lantern-releases/releases/latest/download/Lantern-setup.exe) and compare its SHA-256 with the corresponding entry in `DOWNLOAD-SHA256SUMS.txt` on the [Windows release](https://github.com/snacbot/lantern-releases/releases/latest). In PowerShell, from the download folder, run the following command to install for the current user and leave Lantern closed.

```powershell
Start-Process .\Lantern-setup.exe -Wait -PassThru -ArgumentList '/SP-', '/VERYSILENT', '/SUPPRESSMSGBOXES', '/NORESTART', '/NoLaunch=1'
```

Windows may still ask about the unsigned installer. Setup preserves the existing startup choice. Without administrator rights, silent setup leaves firewall rules unchanged. Open Lantern from Start and allow network access on your trusted network if Windows asks. Follow the [WinGet submission](https://github.com/microsoft/winget-pkgs/pull/457055) for catalog availability.

</details>

<details>
<summary><strong>Local network connections</strong></summary>

Lantern exchanges computer names, display details and brightness state with peers on your local network. Use native LAN control only on a trusted network and never expose it directly to the internet. LAN defaults differ by release; review **Settings → Network** on each computer. Phone control has a separate opt-in and approves each phone browser individually. Its traffic is unencrypted HTTP on your local network, so use it only on a network you trust.

Automatic updates contact release and download servers. Purchases open in Stripe checkout in your browser (Lemon Squeezy on older Windows releases); Lantern does not handle card details.

</details>

## A little help goes a long way

**Something not quite right?** [Report an issue](https://github.com/snacbot/lantern-releases/issues) with your Lantern and OS versions, monitor model, and cable or dock details. Review screenshots and logs for private computer names, addresses and pairing keys before posting.

**Manual brightness stays free.** New users get a seven-day Pro trial. When it ends, Free continues automatically. Upgrade in **Settings → Account** for $4.99 USD once across your own Macs and Windows PCs. Existing purchases include Pro. [Refund policy](https://khaosstudio.com/refund).

**Enjoying Lantern?** [Buy Me a Coffee](https://buymeacoffee.com/khaosstudios) to support continued development. Tips are always optional.

---

<p align="center">
  Built by <a href="https://khaosstudio.com/"><strong>Khaos Studios</strong></a> · Supported by you.
  <br>
  <sub>This repository hosts public downloads, release notes and support. Source development is maintained separately.</sub>
</p>
