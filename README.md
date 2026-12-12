# ClearMark — Remove Gemini & Google Flow (Veo) Watermarks Locally

**Remove visible Gemini sparkle image watermarks (PNG, JPG, WebP) and Google Flow / Veo MP4 video watermarks — 100% locally in Chrome. Works with Google Gemini, Google AI Studio, Google Flow (GG Flow), and Google Labs Flow. Zero uploads, zero blur.**

> **What does ClearMark remove?**
> - ✅ **Google Gemini** image watermark (the four-point sparkle on Gemini / Nano Banana output)
> - ✅ **Google AI Studio** image watermark (Imagen output)
> - ✅ **Google Flow** video watermark (GG Flow / Google Labs Flow)
> - ✅ **Google Veo** video watermark (the Veo wordmark burned into Flow-generated MP4s)
> - ✅ **Google Labs** Flow FX media

Works on any AI-generated **PNG, JPG, WebP** image and **MP4 (H.264)** video — up to 4K / 60fps.

[![Website](https://img.shields.io/badge/Website-clearmark.ggff.net-564ee6?style=for-the-badge)](https://clearmark.ggff.net)
[![Version](https://img.shields.io/badge/Version-1.0.0-4238c2?style=for-the-badge)](../../releases)
[![Manifest](https://img.shields.io/badge/Manifest-V3-1f9c4d?style=for-the-badge)](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3)
[![Privacy](https://img.shields.io/badge/Processing-100%25%20Local-0f766e?style=for-the-badge)](https://clearmark.ggff.net/privacy)

![ClearMark Studio](marquee-promo-1400x560.png)

---

## Table of Contents

- [What ClearMark does](#what-clearmark-does)
- [Supported watermarks](#supported-watermarks)
- [Key features](#key-features)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Installation (Load Unpacked)](#installation-load-unpacked)
- [Supported sites](#supported-sites)
- [Plans & daily quotas](#plans--daily-quotas)
- [ClearMark vs. upload-based watermark removers](#clearmark-vs-upload-based-watermark-removers)
- [Privacy & permissions](#privacy--permissions)
- [Tech stack](#tech-stack)
- [FAQ](#faq)
- [Official links](#official-links)
- [Disclaimer](#disclaimer)

---

## What ClearMark does

**ClearMark Studio** is a Chrome Extension (Manifest V3) plus an optional cloud account layer that removes **visible corner overlays** from media *you generated yourself* — the four-point **Gemini sparkle** on Google Gemini / AI Studio images (PNG, JPG, WebP) and the **Veo / GG Flow wordmark** burned into **Google Flow (Google Labs Flow)** MP4 videos.

Unlike online watermark removers, ClearMark never uploads your media anywhere. Every decode, detection and pixel rebuild happens inside your own browser tab using **Reverse Alpha Blending** mathematics and the native **WebCodecs** API. Your files and filenames never leave your device.

The result is a **faithful restoration of the original pixels underneath the overlay** — not an AI-inpainted guess, not a blur smudge, not a cloned texture patch.

> ClearMark targets *visible cosmetic overlays* on media you own or have lawful rights to edit. It does not remove or alter invisible/cryptographic provenance signals such as SynthID.

---

## Supported watermarks

| Platform / product | Website | Watermark removed | Format handled |
| --- | --- | --- | --- |
| **Google Gemini** (incl. Nano Banana images) | `gemini.google.com` | Four-point Gemini **sparkle** (semi-transparent corner mark) | PNG, JPG / JPEG, WebP — any resolution |
| **Google AI Studio** (Imagen) | `aistudio.google.com` | Google **sparkle** image watermark | PNG, JPG / JPEG, WebP — any resolution |
| **Google Flow** (GG Flow / Google Labs Flow) | `flow.google.com`, `labs.google` | **Veo / GG Flow wordmark** burned into the rendered video | MP4 (H.264) up to 4K / 60fps, original AAC audio preserved |
| **Google Veo** video output | via Google Flow | **Veo** wordmark overlay | MP4 (H.264) up to 4K / 60fps |

> Also works on local files you drag into the Studio — you are not required to open those sites.

### Watermark → tool mapping (short version)

- **Remove Gemini watermark** → images from `gemini.google.com` (+ Gemini in AI Studio)
- **Remove Google Flow watermark** → MP4 videos from `flow.google.com` / `labs.google`
- **Remove Veo watermark** → the Veo wordmark on Google Flow / Labs rendered MP4s

---

## Key features

- **100% local processing** — media is decoded and cleaned in the browser. Zero media uploads, zero server round-trips.
- **Reverse Alpha Blending** — measures the exact alpha and colour of the overlay, then mathematically inverts the blend to recover true pixels. No blur, no cloning, no generative inpainting.
- **Sub-pixel NCC detection with gain-drift correction** — locates the watermark precisely even after re-compression or slight colour shifts.
- **WebCodecs video pipeline** — decodes MP4 locally, cleans frame by frame at up to 4K / 60fps, re-encodes and remuxes your **original AAC audio untouched** (bit-for-bit, not re-encoded).
- **Interactive Side Panel Studio** — Before / After slider, 3× corner zoom, manual mask calibration, and fine-tuning controls.
- **Batch processing + ZIP export** — queue multiple images or videos and download the whole cleaned set in one archive.
- **Bilingual interface** — full English and Vietnamese (VN / EN) UI.
- **Keeps original formats** — images stay in their original container; MP4 output keeps original resolution and audio track.

---

## Screenshots

### 1. Before / After Studio with 3× corner zoom

![Before & After Studio](screenshot-1-before-after-1280x800.png)

### 2. MP4 video restoration (WebCodecs, original AAC audio preserved)

![MP4 Video Restoration](screenshot-2-video-mp4-1280x800.png)

### 3. Batch processing, quota and privacy controls

![Batch Processing & Privacy](screenshot-3-batch-privacy-1280x800.png)

---

## How it works

```
1. Add media        ->  Drop a Gemini image or Google Flow MP4 into the Studio side panel
2. Local analysis   ->  The engine detects the overlay geometry, alpha and colour
3. Reverse blend    ->  Each pixel is un-blended mathematically to restore the original
4. Review & export  ->  Confirm with the Before/After slider, then save (or export a ZIP batch)
```

**For images:** the sparkle is treated as a known semi-transparent layer. ClearMark solves for the underlying colour per channel and restores the original values, with gain-drift compensation so the cleaned corner matches surrounding pixels.

**For videos:** WebCodecs decodes frames on-device, the same reverse-blend engine runs per frame, frames are re-encoded, and the original audio track is remuxed straight through with no re-encode.

---

## Installation (Load Unpacked)

The extension is distributed in this repository as a ready-to-install ZIP (`clearmark-extension-store-v1.0.0.zip`), also attached to the [Releases](../../releases) page.

1. **Download** `clearmark-extension-store-v1.0.0.zip` from this repository or the Releases page.
2. **Extract** the ZIP into a permanent folder on your computer.
3. Open **`chrome://extensions/`** in Chrome, Edge, Brave or another Chromium browser.
4. Turn on **Developer mode** (top-right toggle).
5. Click **Load unpacked** and select the extracted folder.
6. Pin the **ClearMark** icon in the toolbar, then click it to open the **Side Panel Studio**.

> Requires a Chromium browser with WebCodecs support (Chrome/Edge 94+ recommended). Video processing additionally needs the WebCodecs `VideoEncoder` path available in your browser build.

---

## Supported sites

ClearMark's content bridges activate on:

- `https://gemini.google.com/*` — Gemini images
- `https://aistudio.google.com/*` — AI Studio images
- `https://flow.google.com/*` — Google Flow videos
- `https://labs.google/*` — Google Labs / Flow FX tools
- Media hosts: `*.googleusercontent.com`, `*.usercontent.google.com`, `*.flow-content.google`

You can also drag local files directly into the Studio without visiting those sites.

---

## Plans & daily quotas

| Plan | Price | Daily allowance | Limits |
| --- | --- | --- | --- |
| **Guest** | Free | 5 images + 1 video / day | Video up to 15s / 30MB |
| **Free** (Google sign-in) | Free | 10 images + 5 videos / day | Video up to 15s / 30MB, batch trial up to 3 files |
| **Pro Monthly** | **$2.99 / month** | Unlimited images & videos | Unlimited duration, Batch + ZIP, 1 device |
| **Pro Yearly** | **$19.99 / year** (~$1.66/mo, save 44%) | Unlimited images & videos | Unlimited duration, Batch + ZIP, up to 2 devices |
| **Pro Lifetime** (Early Bird) | **$29.99 once** | Unlimited images & videos | Unlimited duration, Batch + ZIP, up to 2 devices |

Quotas reset daily at 00:00 UTC. Pro unlocks unlimited duration, unlimited cleans and ZIP batch export.

---

## ClearMark vs. upload-based watermark removers

| Criteria | **ClearMark Studio** | Upload-based sites |
| --- | --- | --- |
| Your media uploads | **Zero — 100% local** | Required |
| Video quality | **Up to 4K / 60fps, original bitrate** | Re-compressed |
| Original audio | **AAC remuxed, untouched** | Re-encoded / stripped |
| Batch + ZIP export | **Yes, built in** | Rarely / paid |
| Daily free allowance | **10 images + 5 videos** | 1–2 watermarked previews |
| Watermark removal method | **Mathematical reverse blend** | Blur, clone or AI inpaint |
| Works offline | **Yes, after the tab loads** | No |

---

## Privacy & permissions

ClearMark is built privacy-first. **Your images and videos are never uploaded.**

| Permission | Why it is needed |
| --- | --- |
| `storage` | Stores your preferences, calibrated masks, an anonymous random `device_id`, and your session locally. |
| `sidePanel` | Hosts the interactive Before/After Studio alongside your active tab. |
| Host permissions on Gemini / AI Studio / Flow / Labs / Google media CDNs | Reads media bytes **in the browser**, on your own user action, so pixels can be restored locally instead of sending files to a server. |
| Host permission `https://clearmark.ggff.net/*` | Authenticates your account, tracks daily free quota using one-way SHA-256 media key hashes and anonymous device IDs, and verifies Pro licenses. |

Only an anonymous device identifier and a one-way SHA-256 hash (used to de-duplicate daily quota) ever reach the ClearMark API. **Media files, file contents and filenames never leave your device.**

- Privacy Policy: https://clearmark.ggff.net/privacy
- Terms of Service: https://clearmark.ggff.net/terms

---

## Tech stack

- **Chrome Extension Manifest V3** — service worker, content scripts, Side Panel API
- **Reverse Alpha Blending** engine — sub-pixel NCC detection, gain-drift correction, mask calibration
- **WebCodecs** (`VideoDecoder` / `VideoEncoder`) for local MP4 processing
- **mp4box.js** for demuxing and **mp4-muxer** for remuxing, preserving the original AAC audio track
- **Cloudflare Workers + D1** backend for accounts, Google OAuth sessions, quota tracking and Pro license verification
- **Creem.io** for checkout and license webhooks

---

## FAQ

**How does ClearMark remove Gemini watermarks without blurring the image?**
ClearMark measures the exact alpha and colour of the Gemini sparkle overlay, then mathematically inverts the blend (Reverse Alpha Blending) to restore the original pixels underneath. Nothing is painted, cloned or AI-inpainted, so there is no smudge or loss of detail.

**Can ClearMark remove Google Flow (GG Flow / Veo) MP4 video watermarks?**
Yes. WebCodecs decodes the MP4 locally, cleans each frame with the same reverse-blend engine at up to 4K / 60fps H.264, then re-encodes and remuxes your original AAC audio track without re-encoding it.

**Are my images or videos uploaded to any server?**
Never. All decoding, detection and cleaning runs inside your browser tab. Only an anonymous device identifier and a one-way SHA-256 hash (for daily quota de-duplication) ever reach the server — your media files and filenames stay on your device.

**Is ClearMark free to use?**
Yes. Guests get 5 images + 1 video per day; signing in with Google gives 10 images + 5 videos per day with videos up to 15s (30MB) and batch trials of 3 files. Pro unlocks unlimited duration, cleans and ZIP exports.

**Is ClearMark affiliated with Google, Gemini, Veo or Google Flow?**
No. ClearMark is an independent local post-processing tool. It is not affiliated with, endorsed by or sponsored by Google. Use it only on media you own or have lawful rights to edit.

**Does it work offline?**
After the extension and Studio are loaded, image processing runs fully offline. Account, quota and license checks require the ClearMark API, and free plans need a periodic connection to sync daily usage.

**Which browsers are supported?**
Chrome, Edge, Brave and other Chromium browsers with Manifest V3 and WebCodecs support. Firefox and Safari are not currently supported.

---

## Official links

- **Website:** https://clearmark.ggff.net
- **Gemini image guide:** https://clearmark.ggff.net/remove-gemini-watermark
- **Google Flow / Veo video guide:** https://clearmark.ggff.net/remove-google-flow-watermark
- **Account dashboard:** https://clearmark.ggff.net/dashboard
- **Privacy policy:** https://clearmark.ggff.net/privacy
- **Terms of service:** https://clearmark.ggff.net/terms
- **Support:** vodang272@gmail.com

---

## Disclaimer

ClearMark is an **independent utility tool** and is **not affiliated with, endorsed by, sponsored by, or connected to Google**, Gemini, Veo, Google Flow or any of their subsidiaries.

The extension is provided for cleaning visible cosmetic overlays on media **you generated yourself** or hold lawful rights to edit. You are responsible for complying with the terms of service of any platform you use and with applicable law. Reverse-blending a visible overlay does not remove invisible provenance or cryptographic watermarks (such as SynthID).

---

<p align="center">
  <strong>ClearMark Studio</strong> — clean your own media, locally.<br/>
  <a href="https://clearmark.ggff.net">clearmark.ggff.net</a>
</p>
