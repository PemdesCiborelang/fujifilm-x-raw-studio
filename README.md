<div align="center">

# 🎞️ Fujifilm X Raw Studio — Camera-Powered RAW Converter & Media Editor

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://PemdesCiborelang.github.io/fujifilm-x-raw-studio/)

[![release](https://img.shields.io/badge/RELEASE-VERIFIED-2ea44f?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-246K-06b6d4?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-SCRIPT-22d3ee?style=social&labelColor=0d1117)]()

</div>

---

Fujifilm X Raw Studio turns a tethered Fujifilm body into the rendering engine behind your Windows desktop, pushing exposure, film simulation and sharpness decisions through the camera's own image processor instead of a software approximation. Every adjustment happens visually on screen, yet the final JPEG or TIFF inherits the exact color science baked into the hardware. Photographers and studio retouchers can queue batches, compare before-and-after proofs, and keep parameter sets in sidecar profiles that leave the original RAF untouched. It is an openly accessible tool built for repeatable, camera-faithful output across a bench workflow.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Camera-as-Engine Rendering** — every conversion is handed to the attached Fujifilm body, so exposure, film simulation, white balance and sharpness land exactly as the camera's own processor sees them, not as a desktop approximation.

- **Sidecar Parameter Editing** — tweak the look of a shot without rewriting the original RAF; adjustments live in a companion profile you can revisit, re-copy or discard at any point.

- **Full Film Simulation Palette** — the simulation list mirrors whatever the connected body supports, from Provia and Velvia through Classic Chrome, ACROS and beyond, shown as live swatches rather than a dropdown of names.

- **Bulk Queue with a Responsive Face** — drop an entire shoot into the queue and keep scrolling thumbnails while the helper service chews through conversions in the background.

- **JPEG and 16-bit TIFF Output** — pick fast 8-bit JPEG for proofs and client deliverables or 16-bit TIFF when the frame is headed for retouching or print.

- **Replayable Job Files** — capture a parameter recipe once and fire it across folders on a schedule, giving every batch in a series the same visual signature.

- **Before/After Proof Window** — pin a reference JPEG beside the live conversion at 100 percent and let the two sit side by side while you dial in the match.

- **Profile Round-Trip to Camera** — push custom profiles from the PC store into a camera slot, or pull them back, so a look travels with the body instead of a folder.

## How It Works

Think of Fujifilm X Raw Studio as a bridge rather than a blender. Your RAF file stays untouched on disk; the software reads its metadata, paints the adjustment panel with exposure, film simulation, white balance, sharpness and tone controls, then hands the recipe to the camera over USB. The body does the actual rendering with its own image processor, so what lands back on your PC carries the exact color science your sensor was tuned for.

The exchange happens in three visual beats:

1. **Load** — drag RAF files or a whole folder into the session strip. Thumbnails build from the embedded preview, giving you a fast contact sheet before any conversion begins.
2. **Tune** — every slider you move is a parameter, not a pixel edit. The preview refreshes against the camera's live response, so the histogram you see is the histogram you'll get. Both before and after frames sit side by side, one click apart.
3. **Render** — hit convert and the queue hands each file to the helper service, which streams the parameter set to the body, receives the finished JPEG or TIFF, and writes it to your destination folder. Progress is per-file, so a single stubborn frame never freezes the rest of the batch.

Because profiles are stored as sidecars, you can dial in a look once and replay it across an entire shoot. The same recipe travels between sessions, between folders, and — with profile sync enabled — between the PC and the camera's own custom slots.

For hands-off pipelines, the helper runs headless: point it at a folder, give it a profile name and a format, and it quietly converts new arrivals while you're elsewhere. The GUI stays a window into the same engine, so nothing you set by hand is lost when automation takes the wheel.

## Workflow

Plug the camera in, open Fujifilm X Raw Studio, and the whole editing loop tightens into a single visual lane: your RAF files on the left, the camera's native color engine quietly doing the heavy lifting on the other end of the USB cable. Here's how that loop actually flows.

1. **Tether the body** — Connect your Fujifilm camera over USB, set it to the tethering protocol in its connection menu, and let the studio panel light up with the detected model. Every conversion runs through that live link, so the tether is the ignition switch.

2. **Load the shoot** — Drag a folder of RAFs into the filmstrip or point the session importer at a directory. Thumbnails render quickly, and each frame keeps its original RAW untouched on disk while a sidecar profile carries your edits.

3. **Shape the look** — Slide exposure, white balance, highlight and shadow tone, sharpness and noise reduction while watching the preview repaint. Film simulation lives in a dedicated dropdown, cycling through every stock the attached body exposes, from Provia and Velvia through ACROS and Classic Neg. Nothing is baked in until you commit.

4. **Compare against the proof** — Flip the before/after toggle to hold the current conversion next to a reference JPEG at 100 percent, so retouchers can keep proofs and RAW edits walking in lockstep.

5. **Batch the queue** — Select a run of frames, copy the current parameters across the selection, and push the whole set through the helper service. The GUI stays responsive while the camera grinds through the queue in the background.

6. **Export with intent** — Choose quality-tuned JPEG for client previews or 16-bit TIFF for archival masters, pick the destination folder, and let the camera write the results back to disk.

7. **Save the recipe** — Store the parameter set as a named profile, replay it across future folders, or sync it back to a camera slot when you want the look to travel with the body.

The rhythm is deliberately short: tether, load, tune, compare, queue, export, save. Once a profile settles, the mid-steps collapse into a single batch gesture — select, assign, convert — and the camera does the rest while your attention stays on the next frame.

## FAQ

### Why does output color shift slightly between two camera bodies?

Each body carries its own processor firmware and calibration tables, so the same profile can render with a subtle drift across models. Treat profiles as body-specific drafts: validate them on the exact camera you plan to shoot with, then save a separate copy per body in the Profiles folder so your proofs stay consistent.

### Can I convert files with no camera attached?

No — Fujifilm X Raw Studio delegates every render to the tethered body, so the camera is the engine. If you are scripting, treat exit code 2 as a hard stop and surface the missing device to the operator before the run continues.

### Does the helper keep polling after I close the window?

Yes, when scheduled jobs or watched folders are configured. Stop it from the tray icon, or set the service to manual startup in Windows Services, to quiet background USB polling when the bench is idle.

### What is the fastest way to preview a film simulation before committing a batch?

Load a single RAF, cycle simulations with `F` while the before/after proof view is active (`Ctrl+B`), then copy the winning parameters across the selection with `Ctrl+Shift+C` and `Ctrl+Shift+V`. This keeps the camera doing one small render instead of a full-queue pass just to audition a look.

### Why do my TIFF exports feel slower than JPEG?

16-bit TIFF serializes larger transfers from the body, so it will always trail JPEG on the same link. Confirm the status panel reports USB 3.0 speed, use an AC adapter to avoid battery throttling, and turn off the proof view during bulk runs to cut preview traffic.

### How should I organize projects so profiles stay reusable?

Keep one session folder per shoot, store sidecar profiles alongside it, and mirror the winning look into the Profiles store under a descriptive name like `StudioPortrait_ACROS`. When a profile needs to travel to another body, copy it there and re-validate rather than assuming identical output.

### Can I hand off a conversion run to a colleague without the GUI?

Yes — save the parameter set as a job file and let the helper service replay it. The recipient just needs the same body model tethered and the job folder watched; the helper picks it up and writes results to the destination you specified.

## License

Fujifilm X Raw Studio is released under the MIT License, giving you room to shape it around your studio's workflow. You are welcome to read the source, fold it into your own projects, and adapt the conversion queue, profile handling and helper service to fit the way your bench actually runs. The only ask is that you keep the original copyright notice attached to any copies or substantial portions you redistribute, so the line of authorship stays visible as the code travels.

In plain terms: use it commercially, tweak it privately, ship it inside your toolchain — just carry the notice along and understand the software arrives as-is, without warranty for conversion accuracy, camera compatibility or fitness for a particular shoot. In practice that means verify output against your body before committing a delivery, exactly as you would with any render pipeline.

Because the app leans on the camera's own processor rather than a desktop approximation, the license covers the PC-side software only. Camera firmware, bundled profiles and in-body rendering behavior remain governed by their own terms and are outside the scope of this grant.