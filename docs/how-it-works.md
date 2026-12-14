# How Aperture Studio works

[← Back](../README.md)

## A project is just a folder
Each shoot becomes a project: a folder holding the checked copies, the AV1 masters, the sorting results and your
exports. Projects can live on any drive.

## 1. Import
Pick a camera card, a phone, a cloud folder or any folder. Files from cards, phones and the cloud are copied into the
project and checked with SHA-256, so the copy is proven identical to the original. Files already on your drives can
be used where they are. **Nothing is ever deleted** from the source.

## 2. Process
One button runs every step, with a progress bar per step and an estimate of the time left:

| Step | What happens |
|---|---|
| Check | Every file is read end to end. Damaged files (for example a card that cut out) are flagged, and the usable part is kept. |
| AV1 master | A smaller, high-quality copy for editing and archiving, with keyframes at every cut so clips can be split without re-encoding. |
| Verify | The master is decoded in full, its length and frames are counted, and a quality sample (VMAF) is measured against the original. |
| Listen | Speech is transcribed and sounds such as music or tools are recognised, all on your PC. |
| Sort | Each clip is split into segments and labelled: to camera, narration, B-roll, time-lapse, set-up, flub, discard or unsure. |

Two sorting modes: **Thorough** (local AI models look at the picture and read the transcript; most accurate) and
**Flash** (fast rules from motion, sound and speech).

**Masters only** runs just the check and the AV1 master: good for clearing a backlog to save space now and sorting it
later.

## 3. Review
Play any clip, jump between segments, change a category with the number keys, split or join segments, add notes, and
mark each segment Keep, Maybe or Drop. Your edits are never overwritten by a re-sort.

## 4. Export
- **Folders** per category, cut losslessly from the master where possible (or as HEVC/H.264 for editors that can't
  read AV1).
- **Timelines** (`.otio`) for DaVinci Resolve and Kdenlive, with markers per segment.
- **Trimmed masters**: one file per clip with the segments marked Drop removed, with a chapter per kept segment.
- **Reports**: what was imported, checked, encoded and verified.

## Hardware
- Windows 11, 64-bit, 16 GB RAM.
- AV1 encoding on NVIDIA (RTX 40 series and newer), AMD (RX 7000 / Radeon 780M and newer) or Intel (Arc, Core Ultra)
  graphics, or on the processor (slower). The app picks one that works by itself.
- For Thorough sorting: an NVIDIA graphics card with 8 GB is recommended; the AI models (about 9 GB) download once, on
  first use.
