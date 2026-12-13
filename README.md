<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://lodos.royalteknoloji.com/img/lodos-wordmark.svg">
    <img src="https://lodos.royalteknoloji.com/img/lodos-wordmark-light.svg" alt="LODOS" height="84">
  </picture>
</p>

<h3 align="center">The native AI operating system</h3>

<p align="center"><b>Tell your computer, and it does it.</b> A free desktop operating system designed from the ground up for AI and run by voice.</p>

<p align="center">
  <b>English</b> · <a href="README.tr.md">Türkçe</a>
</p>

<p align="center">
  <a href="https://lodos.royalteknoloji.com/en/"><b>lodos.royalteknoloji.com</b></a> ·
  <a href="#which-download-is-right-for-me">Download</a> ·
  <a href="https://lodos.royalteknoloji.com/indir/lodos-android.apk">Android app</a> ·
  <a href="mailto:info@royalteknoloji.com">info@royalteknoloji.com</a>
</p>

<p align="center"><img src="https://lodos.royalteknoloji.com/img/asistan-en.png" alt="LODOS desktop and assistant" width="900"></p>

---

## What is LODOS?

In LODOS, AI is not an app added on top: **it is the system itself**. On Windows and macOS the assistant is an app that tries to read the screen and asks for permission; in LODOS the AI reaches apps, files, windows, settings and drivers **directly**.

- **Full voice control.** Run the whole system by talking; no mouse needed. Press `Super + K`, speak, press it again.
- **No knowledge needed.** "Set up my printer", "summarize this PDF and turn it into a Word file", "write a sourced report and a presentation on AI chips": advanced work in a single sentence. Beginners are taught AI step by step.
- **Maximum local AI with minimum resources.** The desktop is light; *AI-only mode* silences background work and leaves memory and the graphics card to the model. LODOS measures your hardware and installs the smartest local model that runs fast on it. It works offline and your data never leaves the device.
- **Run it from a USB stick or install it.** The same download does both: try LODOS from a USB stick without touching your disk, or install it on the disk (alone or next to Windows) and run it from there. [Details below](#run-from-usb-or-install-on-disk).
- **Phone integration.** Notifications, SMS and WhatsApp/Telegram messages from your Android phone arrive on the computer and you reply from there. With the **[LODOS Android app](https://lodos.royalteknoloji.com/indir/lodos-android.apk)** you type or talk to your computer from anywhere, at home or away; the link is end-to-end encrypted and the server in between cannot read it. On iPhone the same works in the browser.
- **Any AI you like.** The local model is free; you can also connect ChatGPT, Claude, Gemini or DeepSeek.
- **Every action is logged and can be undone**; **protected mode** runs commands you don't trust in isolation; **automations** react to events (back up when a USB drive is plugged in, a summary every morning…).
- **Help center** (system scan, 12 languages), **AppMarket** (70+ apps), **12 languages**, **macOS-like, Windows-like or minimal desktop**.

## Run from USB or install on disk

There is **one file per edition**. Write it to a USB stick and choose how you want to use it:

| | **Run from the USB stick (live)** | **Install on the disk** |
|---|---|---|
| How | Boot from the USB stick and pick **LODOS** (Turkish) or **LODOS (English)** in the menu | Pick **Install LODOS to disk (English)** or **LODOS'u diske kur** in the boot menu, or open *Settings → Install to disk* from the live desktop; restart and remove the stick |
| Your disk and Windows | Untouched; nothing is written to the disk | LODOS gets its own space: next to Windows (*Install alongside*) or the whole disk (*Erase disk*) |
| Your changes | Kept if you write the stick with Rufus' *persistent partition*; otherwise every start is fresh | Always kept |
| Speed | Depends on the USB stick (use USB 3); *load into memory* mode (16 GB+ RAM) is faster and frees the stick | Full disk speed |
| Large AI models | Limited by the persistent partition or memory | Downloaded to the disk |
| Best for | Trying LODOS, using it on several computers, a portable AI PC in your pocket | Daily use on one computer |

You can start with the USB stick and install later from the same stick. The small offline model on the stick is copied to the disk during installation, so the installed system also works without internet from the first start.

**Boot menu:** *LODOS* (Turkish) · *LODOS (English)* · *LODOS'u diske kur* · *Install LODOS to disk (English)* · *Load into RAM [T]* · *Basic boot [F1]* (ignores saved changes) · *Safe graphics [G]* (if the screen stays black). In the first-start wizard pick your language; the keyboard layout switches with it, and the previous layout stays one `Super + Space` away.

## Hardware

| | Supported |
|---|---|
| **NVIDIA** | RTX 20 / 30 / 40 / 50, GTX 16, RTX PRO, RTX A series, data-center cards — official driver (620) and CUDA |
| **AMD / Intel** | Radeon, Radeon PRO, Intel Arc and integrated graphics — Vulkan |
| **Several GPUs** | The model is split across the cards; recommendations use their total memory |
| **Unified memory** | NVIDIA DGX Spark and GB10 machines (128 GB) |
| **Workstations** | Workstation-ready: professional GPUs, several GPUs and server network cards |

## Which download is right for me?

**Easiest: [lodos.royalteknoloji.com/en](https://lodos.royalteknoloji.com/en/#indir)** — the page looks at your computer and suggests the right edition.

### 1. Find out your processor and graphics card

- **Windows:** press `Ctrl + Shift + Esc` → *Performance*. The *CPU* entry shows the processor, the *GPU* entries show the graphics cards. (Or: right-click Start → *Device Manager* → *Display adapters*.)
- **Linux:** run `lspci | grep -iE "vga|3d"` in a terminal.
- **Mac:** LODOS does not run on Macs.

### 2. Pick the edition

| Your computer | Download | Why |
|---|---|---|
| **NVIDIA RTX 20 / 30 / 40 / 50, GTX 16, RTX PRO, RTX A, data-center cards** | **LODOS NVIDIA** | The official NVIDIA driver and CUDA are already inside; the AI runs on the graphics card at full speed from the first start |
| **AMD Radeon / Radeon PRO, Intel Arc, Intel or AMD integrated graphics** | **LODOS Standard** | Open drivers; the AI runs on the graphics card through Vulkan |
| **Older NVIDIA: GTX 10 / 900, Quadro P / M** | **LODOS Standard** | The current NVIDIA driver no longer supports these cards; the AI runs on the processor |
| **No graphics card, or a virtual machine** | **LODOS Standard** | |
| **A laptop with NVIDIA *and* Intel/AMD graphics (Optimus)** | **LODOS NVIDIA** | The AI uses the NVIDIA card; the screen stays on the integrated graphics |
| **NVIDIA DGX Spark, ASUS Ascent GX10, Dell Pro Max GB10, HP ZGX (GB10)** | **LODOS Spark** | Not a USB image: a package installed on top of the device's own DGX OS |
| **RTX Spark laptops (N1X), e.g. MSI Prestige N16 Flip AI+** | — | ARM processor; NVIDIA does not support Linux on them yet |
| **Apple Mac, Snapdragon X laptops, 32-bit PCs** | — | Not supported |

### If you pick the wrong one

- **Standard on an NVIDIA RTX computer:** LODOS still starts, but with the open driver the AI runs on the processor and is many times slower. Download the NVIDIA edition instead.
- **NVIDIA edition without an NVIDIA card:** it is not made for that; you would download 2.4 GB of NVIDIA driver and CUDA that your computer cannot use. Download Standard instead.
- **Spark package on an Intel/AMD PC, or an image on a DGX Spark:** it does not work. The Spark package is only for GB10 devices.
- Not sure? Start with **Standard**: in LODOS, *Help → Which LODOS edition suits this computer?* and the system scan tell you which one you need.

### 3. Download

| Edition | Processor | File on [Releases](https://github.com/royalteknoloji/lodos/releases/latest) | Size |
|---|---|---|---|
| **LODOS Standard** | Intel / AMD (x86-64) | `lodos-0.4.3-amd64.iso` — 4 parts (`.001`–`.004`) | 6.6 GB |
| **LODOS NVIDIA** | Intel / AMD (x86-64) | `lodos-0.4.3-nvidia-amd64.iso` — 5 parts (`.001`–`.005`) | 9.0 GB |
| **LODOS Spark** | NVIDIA Grace (ARM64) | `lodos-0.4.3-spark-arm64.tar.gz` | 48 MB |

GitHub accepts at most 2 GB per file, so the images are split into parts. Both USB editions contain a small local model that answers offline on the first start, from the USB stick and after installing.

- **Windows, one click:** on [the website](https://lodos.royalteknoloji.com/en/#indir) download the *one-click downloader* of your edition and run it. It downloads the parts, joins them and checks them. If the browser warns you, choose *Keep*.
- **Linux / macOS:**
  ```sh
  curl -fsSL https://lodos.royalteknoloji.com/indir/lodos-indir.sh | sh -s standart   # or: nvidia
  ```
- **By hand:** download every part of one edition into the same folder. Windows: open the `.001` file with 7-Zip → *Combine files*. Linux/macOS: `cat lodos-0.4.3-amd64.iso.00? > lodos-0.4.3-amd64.iso`. Then compare the result with `SHA256SUMS`.
- **Spark:** on the device, in Terminal: `tar -xzf lodos-0.4.3-spark-arm64.tar.gz && cd lodos-0.4.3-spark-arm64 && sudo bash image/spark/lodos-spark-kur.sh`

### 4. Write it to a USB stick and start

1. Download [Rufus](https://rufus.ie) (the portable version is enough).
2. Choose a USB stick of at least 16 GB (USB 3 recommended); **everything on it is erased**. Select the `.iso` file. To keep your changes when running from the stick, move the *persistent partition* slider to the right (4 GB or more).
3. Restart the computer and press the boot menu key (usually F12; F8 or Esc on ASUS, F9 on HP), then choose the USB stick (UEFI).
4. Pick **LODOS (English)** in the menu to try it, or **Install LODOS to disk (English)** to install right away. **Secure Boot can stay on.**
5. Installing: in the installer choose language, time zone and keyboard, then *Install alongside* (keeps Windows) or *Erase disk*. Back up important files first. From the live desktop the installer is also under *Settings → Install to disk*.

**NVIDIA edition with Secure Boot on:** the NVIDIA driver needs a one-time key approval. LODOS shows the steps and a short password; on the next start a blue *MOK management* screen appears: *Enroll MOK → Continue → Yes →* password *→ Reboot*. Until then the open driver is used.

**Requirements:** 64-bit Intel or AMD processor, UEFI, 4 GB memory (8 GB or more recommended for local AI), 16 GB USB 3 stick; at least 30 GB free disk space to install.

## Screenshots

<p>
  <img src="https://lodos.royalteknoloji.com/img/sohbet-en.png" alt="Request, steps and result" width="440">
  <img src="https://lodos.royalteknoloji.com/img/yardim-en.png" alt="Help center and system scan" width="440">
  <img src="https://lodos.royalteknoloji.com/img/magaza-en.png" alt="AppMarket" width="440">
  <img src="https://lodos.royalteknoloji.com/img/windows-duzeni-en.png" alt="Windows-like layout" width="440">
</p>

## License

LODOS is **free to use** and **closed source**; this repository hosts information and downloads only. The Debian GNU/Linux base and the free software inside come with their own licenses, which are kept inside the image. Debian is a registered trademark of Software in the Public Interest, Inc.

---

© 2026 **Royal Teknoloji** · [royalteknoloji.com](https://royalteknoloji.com) · [info@royalteknoloji.com](mailto:info@royalteknoloji.com)
