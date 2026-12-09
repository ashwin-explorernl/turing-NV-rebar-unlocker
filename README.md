# nv-uefi-unlocker (Turing-only fork)

Unlocks the Tensor Core rate limit (FP16/BF16/TF32, up to ~2×) on Turing GPUs
(RTX 20-series, GTX 16-series) and optionally expands BAR1 (ReBAR) in the
same boot. Runs from a USB stick before the OS loads; nothing is flashed,
nothing survives a power cycle.

## 1. Prerequisites

- **GSP-RM must be enabled first**, or Windows will throw TDR/Code 43.
  In an admin PowerShell on the target machine:

.\enable-turing-unlock.ps1

Then a full **restart** (not sleep/hibernate — it won't reinitialize the driver).
Linux: GSP-RM is default on driver 545+, but check it isn't disabled via
`NVreg_EnableGpuFirmware=0`.
- BIOS: **Secure Boot off** (or your own signed EFI), **CSM off** (pure UEFI boot).
- For ReBAR specifically: **Above 4G Decoding = Enabled** is mandatory.
- Linux users: check RTD3 / `NVreg_DynamicPowerManagement` — idle GPUs can drop
into D3cold and silently clear the unlock without a reboot.

## 2. Build the USB stick

On the target machine, from the extracted release folder:

.\make-usbroot.ps1 -Family 20 # Windows
bash make-usbroot.sh --family 20 # Linux/WSL

`-Family 20` covers both RTX 20-series and GTX 16-series (both are Turing).
Copy the *contents* of the generated `usbroot/` folder to the root of a FAT32
USB stick (don't nest it under `usbroot\`).

## 3. tx.ini (this is the part that differs from the generic README)

Edit `\tx.ini` on the stick root:

**Compute unlock only:**
```ini
i_know_what_i_am_doing = 5
output = normal
chain_target = \EFI\Microsoft\Boot\bootmgfw.efi
```

**Compute unlock + ReBAR, same boot:**
```ini
i_know_what_i_am_doing = 5
rebar = 9/9
rebar_then_tx
reconnect = off
output = normal
chain_target = \EFI\Microsoft\Boot\bootmgfw.efi
```

Notes specific to Turing:
- `rebar = <select>/<advertise>` — the loader will **refuse the write** (not
  hang) if your card's current BAR1 base isn't aligned to the requested size.
  Check `loader.log` for `BAR1 64-bit mem base 0x...`; the largest
  power-of-two factor of that address is your ceiling. `9/9` (512 MiB) is a
  safe starting point on most 2070/2070S boards; try bumping the left value
  up and re-check the log if you want more.
- `reconnect = off` is the automatic default whenever `rebar` is set — the
  screen stays **black on purpose** until the Windows/Linux driver
  initializes the card. Don't power off thinking it's hung.
- Don't duplicate an arm in both `tx.ini` and a marker file (e.g.
  `tx-select-bdf.txt`) — the loader refuses the whole boot if it finds both.

## 4. Boot and confirm

1. One-time boot menu → select the USB stick.
2. At the version screen, press **Space or Enter** within 30s (or let the
   `i_know_what_i_am_doing` countdown auto-run — any key during it aborts).
3. Log is written to `\loader.log` on the stick root.
4. It chains back to your normal OS loader automatically.

## 5. Verify

- Windows: `ssdiag-x86_64-windows.exe` (ships separately from the release
  zip, not bundled — AV false-positives otherwise). Look for
  `UNLOCKED`, `SS0=0x88888888`, `canary intact`.
- Linux: `sudo python3 tools/diag-unlock.py`
- ReBAR: `nvidia-smi --query-gpu=... | findstr BAR1` or Device Manager →
  no Code 12.

## 6. If it goes wrong

**Do not retry in the same session.** Full power off (unplug/battery pull on
laptops), remove the stick, boot normally, then check `loader.log`.
Everything here is volatile — a cold boot without the stick returns to
stock behavior.

## Turing-specific internals (for your own reference / contributors)

- FEAT block lives at `0x4096xx`; selectors are `SS0`/`SS1` at `0x409664`/`0x409668`.
- Turing **skips FLR** — the FEAT PLM doesn't survive it, so the unlock ships
  as-is and relies on the booter's own sanitize step for cleanup.
- The SEC2 scrubber step is skipped entirely on Turing (not part of the
  proven chain); only the BSI handoff state matters.
- `0x89` booter status = upstream PCI bridge Bus Master not enabled (fixed
  automatically by the loader; see `bridge-bme-root-cause.md` if forking that logic out).
- `0x91` = DMA staging address/size issue — check actual usable FB vs the
  `LOCAL_MEMORY_RANGE`-decoded value in the log, not the card's nameplate VRAM.

  <img width="672" height="586" alt="image" src="https://github.com/user-attachments/assets/34807464-dd9f-4903-bab8-5df65989bb0c" />
<img width="771" height="1033" alt="image" src="https://github.com/user-attachments/assets/ca6f95f4-2ec2-4ace-b8f2-3357adda264b" />
<img width="865" height="1035" alt="image" src="https://github.com/user-attachments/assets/20ce1a78-050f-48d3-b73e-a9752d160f03" />


