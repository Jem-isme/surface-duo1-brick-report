# Surface Duo 1 (128GB) Brick Recovery Field Report — Warning / Method / Info / Troubleshooting

> Author: a user who "soft-bricked" a Duo 1 through operator error
> Goal: so the next person **does not repeat the same mistakes**, and has complete reference info when in the same state
> All device parameters below were measured live on-device — identical to GreemGreem/KYH's #770 and #84
> AI-assisted writing: this document was compiled/written with AI assistance.

---

## ⚠️ Warning #1: Never touch the bootloader chain unless you have 100% confidence and a full backup

My device ended up stuck on the Surface logo; the root cause was touching the most dangerous partitions:

- ❌ **xbl / xbl_config / abl** (the Microsoft bootloader chain) — the lowest-level, most dangerous partitions
- ❌ **Blindly writing both A/B slots** (boot/vbmeta/dtbo written to a+b, but slot state did not match the super content)
- ❌ **Repeated reboots with no recoverable entry point (working fastboot/TWRP) and no full dump**

**Three rules to engrave in your memory:**
1. **Before flashing, you MUST have a full partition backup AND a guaranteed path back into fastboot**
2. **NEVER touch xbl/abl/xbl_config (unless you are 100% sure)** — this is the line between a recoverable soft-brick and a dead-brick that can only be replaced
3. **Before every risky operation, have an experienced person review the consequences and risks**

---

## 🧱 Current device state (soft-brick / stuck on logo, verified by community)

- **Model**: Microsoft Surface Duo 1 (128GB)
- **Chip**: Qualcomm SM8150 (Snapdragon 855)
- **HWID**: `000A50E100450036`
- **OEM_ID**: `0x0045 (Microsoft)` / **MODEL_ID**: `0x0036`
- **PK_HASH**: `9671F3D6922201ED2E8EAF18B66067650595594E06B4147D31C943B417585DAB202CC0C384D724FB02A80DA37CFBE3A1`
- **Symptom**: stuck on Microsoft logo at boot → repeated reboot → boots into EDL (9008); cannot reach fastboot/recovery
- **EDL state**: `QUSB_BULK_CID:0404_SN:F16E3338` / `05C6:9008`, hardware (SoC/UFS/USB) fully functional

---

## 🚫 Warning #2: EDL without a loader = dead end (stop hoping)

I performed multi-language search across the web (CN/EN/JP), and the conclusion is consistent:

1. **Microsoft does not provide or publicly release a Surface Duo 1 firehose loader** (official policy requires "authorized internal tools")
2. **bkerler/edl Loaders repo has no loader matching this PK_HASH** (confirmed in #770, no leak in 3+ years)
3. **5 public loaders all rejected due to PK_HASH mismatch**; Sahara commands such as `reset` all rejected by the Microsoft PBL (only HWID/PK_HASH returned, everything else times out)
4. **No loader ⇒ EDL can do nothing** (can't flash or even reset)
5. Fellow user `iverbovoy` in #770 eventually **bought a new phone** as their solution; another user is still hunting for a loader

**Conclusion**: Once your 128GB Duo reaches a "can't reach fastboot" soft-brick state, **the community currently has no loader to rescue it** (unless the loader leaks in the future). **Back up while you can still reach fastboot — don't let it slide down to EDL.**

---

## ✅ The only self-rescue method with a proven success case (verified by KYH on 2x 128GB)

**Prerequisite**: you can still reach fastboot (or `fastboot boot` a temporary TWRP). Flow (from GreemGreem / KYH, XDA #4786160, Issue #84):

```
1. fastboot boot twrp_duo1.img        # temporary TWRP (omni_cepheus based)
2. In TWRP use dd to write the [official OTA-extracted] images back to [the correct slot] (don't blindly write both)
   # Key: UFS LUN 4 is read-only until initialized by the Linux kernel part of the
   #       android boot image => the bootloader cannot persist slot-active state to UFS
   #       => slot state must be fixed from within Android via bootctl
3. Make sure partition sizes are correct → reboot to stock recovery
4. adb sideload the official OTA (OEM 2022.902.48)
5. Switch to the correct slot b → self-boot succeeds
```

- If your TWRP **touch is dead**: use **USB-C OTG + keyboard** (arrow keys to navigate + Enter as the power button) — this is the workaround for a broken touchscreen
- If you only have "tethered boot" (`fastboot set_active other; fastboot set_active other; fastboot continue`), use **`bootctl mark-boot-successful` + `set-active-boot-slot` from a rooted Android** to truly persist slot state into UFS from the kernel side (method by @SilverEzhik in #84 + explanation by gus33000)

> Note: KYH also states clearly — **modifying slot A very easily causes problems; never touch slot A except for device recovery**; his 256GB entered Load Error from a Phase 5 mistake, and its "original oem vbmeta restore" became irreversible — **don't re-flash the original vbmeta / don't try to flip back to the original locked state**.

---

## 📦 Resource inventory for the community

- **Official OTA**: `ota_b1-12-customer_gen_2022.902.48.zip` (AB full package), plus all partition images extracted from `payload.bin` (boot/xbl/xbl_config/abl/vbmeta/vbmeta_system/dtbo/system/vendor/product/system_ext/odm…) and the lpmake rebuild-super parameters in #84
- **TWRP**: `twrp_duo1.img` (bootable from slot b); `surfaceduo1-twrp.img` reports `BootImage is Incomplete` — not usable
- **FFU (Windows)**: `OEMEP_128GB_HalfSplit.ffu` is only the Windows half, **NOT** a full Android dual-slot image
- **EDL trigger** (from JP community + on-device): `power + volume up/down held simultaneously + connect USB`, or long-press with USB connected — may be tried to reach fastboot
- **Key references**:
  - WOA-Project#84: `github.com/WOA-Project/SurfaceDuo-Guides/issues/84`
  - bkerler/edl loaders request: #770
  - KYH full flow: `XDA Thread 4786160`, `Archfx duo-de Discussion #262`
  - postmarketOS Duo flash mode: `hold volume down + connect USB`

---

## 🧭 Troubleshooting tree

| Symptom | Recoverable? | What to do |
|---|---|---|
| Stuck on logo, **can reach fastboot** | ✅ Yes | KYH's TWRP+OTA method above |
| Tethered boot only (`set_active other + continue`) | ✅ Yes | Fix slot via bootctl (#84) |
| TWRP touch dead | ✅ Yes | OTG keyboard |
| **Can reach EDL, no fastboot** | ❌ Currently no | EDL has no loader; wait for leak or replace device |
| Load Error (Phase 5 mistake) | ❌ No community fix | Wait for loader |

---

## 🙏 Closing / Request to the community

**For all Duo 1 users stuck in EDL / Load Error:**
- If you have a **Microsoft-signed Duo 1 firehose loader**, please share it (PK_HASH above)
- For developers willing to reverse-engineer the SM8150 PBL, that is the most valuable contribution
- If you're "stuck on logo but can still reach fastboot", **back up immediately, don't wait until EDL**

> The hardware is not dead (EDL enumerates, the logo lights up). What's missing is only a loader, or one correct backup made while you could still reach fastboot. Don't let ignorance and luck turn a recoverable brick into a paperweight.

— End of report. Safe flashing, everyone.
