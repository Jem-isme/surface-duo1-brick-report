# Surface Duo 1 (128GB) 救砖全程实录 — 给社区的警告 / 方法 / 信息 / 故障

> **🌐 English version: [README.en.md](./README.en.md)**

> 作者：一位因操作失误而"软砖"Duo 1 的用户
> 目标：让后来者**不要重蹈覆辙**，并在遇到同样状态时有完整的参考信息
> 相关机型参数全程实测：与你（GreemGreem/KYH）的 #770、#84 完全一致
> 本文由 AI 协助整理撰写。

---

## ⚠️ 第一条警告：永远别动 bootloader 链，除非你有 100% 把握和完整备份

我这次的设备被刷成"卡 Surface logo"，根因是**动作了最不该动的分区**：

- ❌ **xbl / xbl_config / abl**（Microsoft bootloader 链）——这是最底层、最危险的分区
- ❌ **AB 双槽全部乱写**（boot/vbmeta/dtbo 写入 a+b 两槽，但槽位与 super 内容对不上）
- ❌ **在没有"可恢复入口"（fastboot/TWRP 完好）且没留完整 dump 的情况下反复重启**

**三条铁律，请刻进脑子：**
1. **刷机前必须有完整分区备份 + 一条确保能进 fastboot 的退路**
2. **永远不要动 xbl/abl/xbl_config（除非你 100% 有把握）**——这是把"能恢复的软砖"变"只能换机的死砖"的分界线
3. **每一步危险操作前，务必让有经验的"人"审一遍后果和风险**

---

## 🧱 设备当前状态（软砖/卡 logo，已被社区验证）

- **型号**：Microsoft Surface Duo 1 (128GB)
- **芯片**：Qualcomm SM8150 (Snapdragon 855)
- **HWID**：`000A50E100450036`
- **OEM_ID**：`0x0045 (Microsoft)` / **MODEL_ID**：`0x0036`
- **PK_HASH**：`9671F3D6922201ED2E8EAF18B66067650595594E06B4147D31C943B417585DAB202CC0C384D724FB02A80DA37CFBE3A1`
- **症状**：开机卡微软 logo → 反复重启 → 可进 EDL（9008）；无法进 fastboot/recovery
- **EDL 状态**：`QUSB_BULK_CID:0404_SN:F16E3338` / `05C6:9008`，硬件（SoC/UFS/USB）完好

---

## 🚫 第二条警告：EDL 无 loader，等于死路（别再指望）

我做了全网多语言搜索（中/英/日），结论一致：

1. **微软不提供、也未公开 Surface Duo 1 的 firehose loader**（Microsoft 官方只要求"授权内部工具"）
2. **bkerler/edl Loaders 库里没有 match 此 PK_HASH 的 loader**（#770 已确认，3 年无泄漏）
3. **5 个公开 loader 均因 PK_HASH mismatch 被拒**；`reset` 等 Sahara 命令全被 Microsoft PBL 拒绝（只回 HWID/PK_HASH，其它超时）
4. **无 loader ⇒ EDL 什么都做不了**（闪/reset 都不能）
5. 同病相怜用户 #770 的 `iverbovoy` 最终**买新机**解决；另一用户仍在找 loader

**结论**：你的 128GB Duo 一旦进入"无法 fastboot"的软砖状态，**社区目前无 loader 可救**（除非 loader 未来泄漏）。**务必在还能进 fastboot 时备份，别让它滑到这一步。**

---

## ✅ 唯一有成功先例的自救法（KYH 已在 2 台 128GB 验证）

**前提**：还能进 fastboot（或 `fastboot boot` 临时 TWRP）。流程（摘自 GreemGreem / KYH，XDA #4786160，Issue #84）：

```
1. fastboot boot twrp_duo1.img        # 临时进 TWRP（omni_cepheus 基）
2. TWRP 里用 dd 把【官方 OTA 解包】的镜像写回【正确的那一槽】（别双槽乱写）
   # 关键：UFS 第 4 LUN 在 Android 内核初始化前是只读的，
   #       bootloader 无法把 slot active 状态写入 UFS => 槽位必须在 Android 内用 bootctl 修
3. 确保 partition size 正确 → reboot 到 stock recovery
4. adb sideload 官方 OTA（oem 2022.902.48）
5. 切到正确的 slot b → 自启动成功
```

- 如果你的 TWRP **触摸失效**：用 **USB-C OTG + 键盘**（方向键导航 + Enter 当电源键）——这是绕过坏触摸的正解
- 若只有"tethered boot"（`fastboot set_active other; fastboot set_active other; fastboot continue`），用 **rooted Android 里的 `bootctl mark-boot-successful` + `set-active-boot-slot`**，从内核侧把槽位真正写进 UFS（#84 @SilverEzhik 的方法 + gus33000 的解释）

> 注意：KBH 也明确 — **改 slot A 极易出问题，除救机外永不碰 slot A**；他的 256GB 因 Phase 5 误操作进入 Load Error，且「原 oem vbmeta 恢复」导致不可逆 — **不要重刷原始 vbmeta / 不要反过来刷回原版锁**。

---

## 📦 我给社区的"可用信息/资源清单"

- **官方 OTA**：`ota_b1-12-customer_gen_2022.902.48.zip`（AB 完整包）、`payload.bin` 解出的全套分区镜像（boot/xbl/xbl_config/abl/vbmeta/vbmeta_system/dtbo/system/vendor/product/system_ext/odm…）+ lpmake 重建 super 参数见 #84
- **TWRP**：`twrp_duo1.img`（slot b 可引导）；`surfaceduo1-twrp.img` 报 `BootImage is Incomplete` 不可用
- **FFU（Windows）**：`OEMEP_128GB_HalfSplit.ffu` 仅 Windows 半区，**不是**完整安卓双槽镜像
- **EDL 触发**（日文社区+实测）：`电源 + 音量上/下同时按住 + 插 USB`，或 `USB 连接下长按`，可尝试转 fastboot
- **关键参考**：
  - WOA-Project#84：`github.com/WOA-Project/SurfaceDuo-Guides/issues/84`
  - bkerler/edl loaders 请求：#770
  - KYH 完整流程：`XDA Thread 4786160`、`Archfx duo-de Discussion #262`
  - postmarketOS Duo flash mode：`音量下按住 + 插 USB`

---

## 🧭 故障树（遇到哪种，做哪种）

| 症状 | 能救吗 | 该怎么办 |
|---|---|---|
| 卡 logo，**能进 fastboot** | ✅ 能 | 上面 KYH 的 TWRP+OTA 法 |
| 只能 tethered boot（`set_active other + continue`） | ✅ 能 | bootctl 修槽位（#84） |
| TWRP 触摸坏 | ✅ 能 | OTG 键盘 |
| **能进 EDL，无 fastboot** | ❌ 当前不能 | EDL 无 loader，等泄漏/换机 |
| Load Error（Phase 5 误操作） | ❌ 社区无解 | 等 loader |

---

## 🙏 结语 / 请社区帮忙

**为所有卡在 EDL / Load Error 的 Duo 1 用户：**
- 请有 **Microsoft-signed Duo 1 firehose loader** 的朋友共享（PK_HASH 见上）
- 愿意逆向 SM8150 PBL 的开发者，这是最有价值的贡献
- 如果你也"卡 logo 但还能 fastboot"，**立刻备份，别拖到 EDL**

> 硬件没坏（EDL 能枚举、logo 能亮）。缺的只是一个 loader，或一次"在还能进 fastboot 时的正确备份"。别让无知和侥幸，把有救的砖变成只能当摆件的砖。

——记录完毕。祝大家刷机安全。
