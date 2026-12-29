# MT7921AU (0e8d:7961) Bluetooth firmware crashes on every cold start over USB3

**Hardware:** ALFA AWUS036AXML, MediaTek MT7921AU, USB ID `0e8d:7961`, enumerating at
SuperSpeed (USB3).
**Driver:** `btusb` + `btmtk` (in-tree), kernel 7.0.0 (`btmtk_usb_setup`, controller id 0x7961).
**Firmware:** reproduced on both `BT_RAM_CODE_MT7961_1_2_hdr.bin` build **20240219** (Ubuntu
`linux-firmware` 20240318) **and** build **20261207** (current upstream linux-firmware).

## Symptom

On **every cold enumeration** (physical plug, or an `authorized` 0→1 toggle, 15/15 observed),
the BT controller firmware crashes during device setup and only recovers after `btusb` issues a
full USB reset:

```
Bluetooth: hci1: HW/SW Version: 0x008a008a, Build Time: 20240219111427
Bluetooth: hci1: command 0xfd98 tx timeout
Bluetooth: hci1: Failed to apply iso setting (-110)
Bluetooth: hci1: Device setup in 2204387 usecs
Bluetooth: hci1: Opcode 0x0c03 failed: -110          # HCI_Reset times out
Bluetooth: hci1: Failed to read MSFT supported features (-110)
Bluetooth: hci1: AOSP get vendor capabilities (-110)
usb 7-1: reset SuperSpeed USB device number 8 using xhci_hcd
Bluetooth: hci1: HW/SW Version: 0x008a008a, Build Time: 20240219111427
Bluetooth: hci1: Device setup in 2479672 usecs       # second attempt succeeds
Bluetooth: hci1: AOSP extensions version v1.00
```

Cost per cold start: ~8 s, kernel error-level log spam, and a firmware devcoredump. After the
automatic USB reset the controller works normally (LE scan and classic inquiry both succeed).

## Root cause (from the devcoredump)

The pending dump in `/sys/class/devcoredump` shows the **BT firmware itself takes a data-abort
exception**, not merely a slow command:

```
;<EXCEPTION> , BGF0, id=0x1 BT , ... ipc=0x921672, eva=0x921672, swid=0x7310,
              p1=0xB0, itype=0x731000E2 ...
; exception type: ABT
```

See `coredump-exception.txt` for the full PC-log backtrace.

Sequence in `btmtk_usb_setup()` (for dev_id 0x7961):
1. firmware download succeeds (`HW/SW Version` reads back fine);
2. `btmtk_usb_isointf_init()` sends vendor cmd `0xfd98` (`MTK_ISO_THRESHOLD`) → **tx timeout**,
   because the firmware has already faulted. This is logged non-fatally, so setup returns 0;
3. the HCI core's `HCI_Reset` (`0x0c03`) then times out, as do the MSFT (`0xFD30`) and AOSP
   capability reads;
4. the firmware coredump notifier drives `btmtk_reset_sync()` → `usb_queue_reset_device()`;
5. after re-enumeration the firmware is re-downloaded and the controller is healthy.

The exception address region (`0x8xxxxx` / `0x92xxxx`) is **identical across both firmware
builds**, so this is triggered by the host-side setup sequence / USB3 timing, not by a specific
firmware image. This is consistent with the long-standing observation that USB3 mt7921au
adapters ship with BT that is marginal over SuperSpeed
(morrownr/USB-WiFi#107), here pinned to a concrete, reproducible firmware fault.

## Deterministic software reproduction (no physical replug)

```sh
D=/sys/bus/usb/devices/7-1          # the mt7921au composite device
sudo sh -c "echo 0 > $D/authorized; sleep 2; echo 1 > $D/authorized"
dmesg -w                            # watch the setup → 0c03 -110 → reset → recover cycle
```

This reproduces the full cold-start path in software, which should help anyone trying to fix
the driver reset/sequencing without having to physically unplug the adapter each time.

## Firmware A/B result

| Firmware build | 0xfd98 iso | 0x0c03 HCI_Reset | MSFT/AOSP | USB reset | recovers |
|----------------|-----------|------------------|-----------|-----------|----------|
| 20240219 (Ubuntu) | timeout | -110 | -110 | yes | yes |
| 20261207 (upstream) | timeout | -110 | -110 | yes | yes |

Updating BT firmware does **not** help → this is not a `linux-firmware` packaging-lag bug.

## Files
- `logs/fw-20240219.log`, `logs/fw-20261207.log` — kernel logs of the two A/B toggles.
- `coredump-exception.txt` — decoded firmware exception + PC-log backtrace.
- `experiment/subsys-reset-before-download.patch` — the tested-and-rejected driver change (negative result).

## The ISO command (`0xfd98`) is not the trigger

Across all cold starts in the kernel log, **18 of 20** `0x0c03` (HCI_Reset) `-110` failures
occurred with **no** preceding `0xfd98` / "Failed to apply iso setting" line at all (the ISO
path only runs when `btmtk_usb_isointf_init()` is reached). So the firmware fault happens with or
without the recent `btmtk` ISO support — the `0xfd98` timeout, when present, is just another
victim of an already-faulted controller, not the cause.

## Attempted driver fix — negative result

The only thing that recovers the controller is `btusb_mtk_reset()`, which does a
`btmtk_usb_subsys_reset()` **followed by a full `usb_queue_reset_device()`** (the device
re-enumerates and the firmware is re-downloaded). The obvious hypothesis is therefore "do the
subsystem reset before the *first* firmware download on cold plug".

I built `btmtk.ko` from matching source with that change (call `btmtk_usb_subsys_reset()` at the
top of the `0x7961` case, before `btmtk_setup_firmware_79xx()`) and tested it across 4 cold-plug
toggles:

| | cold starts | 0x0c03 `-110` crash | setup time |
|---|---|---|---|
| stock | 15/15 | every time | ~2.7 s |
| subsys-reset-before-download | 4/4 | **still every time** | **~13.6 s** (reset itself times out) |

So the pre-download reset does **not** avoid the firmware fault — it only adds ~11 s because the
UHW reset times out on the cold chip. This empirically re-confirms, on this exact unit, the lesson
of the reverted regression commit `ccfc8948d7e4` ("Bluetooth: btusb: mediatek: reset the
controller before downloading the fw"): a host-side reset before firmware download is the wrong
direction for MT7921. **No patch is proposed** — the firmware faults on cold USB3 init regardless
of host-side resets, and the driver's existing `usb_queue_reset_device()` recovery is the only
mechanism that clears it.

## Open questions / for maintainers
- Is the SuperSpeed (USB3) link itself implicated (the long-standing USB3-vs-2.4 GHz desense
  point)? Forcing the device to USB2 (e.g. via a USB2 hub) would be the test; it needs hardware
  not available here.
- Could the driver downgrade the cold-start error spam + devcoredump to debug level for this
  known, auto-recovered MediaTek case, rather than suppress a genuine firmware crash? (Cosmetic;
  open to maintainer preference.)

## Not a finding: BLE receive sensitivity

A simultaneous BLE-scan A/B against the internal controller was **inconclusive** — three 20–25 s
windows gave wildly inconsistent counts (ALFA worse, then better, then worse), i.e. short-window
advertising variance, not a systematic receive deficit. No claim is made about RX sensitivity.

Reproduced and analysed on an ALFA AWUS036AXML, kernel 7.0.0-56, December 2026.
