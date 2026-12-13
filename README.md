# NeoCore Kernel for Realme GT Neo 2T (RMX3357 / MT6893)

[![Kernel Version](https://img.shields.io/badge/Linux-4.19.191-blue.svg)](https://kernel.org/)
[![Device](https://img.shields.io/badge/Device-Realme%20GT%20Neo%202T%20(RMX3357)-brightgreen.svg)](https://github.com/realme-kernel-opensource/realme_X7max_GTneo_GTneo2T-AndroidT-kernel-source)
[![SukiSU-Nova](https://img.shields.io/badge/SukiSU--Nova-builtin--new-success.svg)](https://github.com/SukiSU-Ultra/SukiSU-Ultra)
[![SuSFS](https://img.shields.io/badge/SuSFS-v2.1.0-blueviolet.svg)](https://gitlab.com/simonpunk/susfs4ksu)
[![NoMount](https://img.shields.io/badge/NoMount-v2.3.1-informational.svg)]()

[English](#english) | [Русский](#русский)

---

<a name="english"></a>
## English

Custom Linux 4.19.191 kernel for **Realme GT Neo 2T** (`RMX3357` / `RE5469`) on **MediaTek Dimensity 1200 5G** (`MT6893`), targeting stock firmware **`RMX3357_13.1.0.500(CN01)`** (realme UI 4.0 / Android 13).

### Contents

- [Release artifacts](#release-artifacts)
- [Quick start and rollback](#quick-start-and-rollback)
- [Root and hiding (SukiSU-Nova, SuSFS v2.1.0, NoMount, VPNHide)](#root-and-hiding-sukisu-nova-susfs-v210-nomount-vpnhide)
- [Power profiles, scheduler, and thermals](#power-profiles-scheduler-and-thermals)
- [Networking, containers, storage, and peripherals](#networking-containers-storage-and-peripherals)
- [System requirements](#system-requirements)
- [Building from source](#building-from-source)
- [Sources](#sources)

### Release artifacts

| File | Description |
| :--- | :--- |
| `boot-rmx3357-neocore.img` | 32 MiB fastboot boot image for stock ColorOS / realme UI (`kernelsu.force_feature=kernel_umount:1`). |
| `boot-rmx3357-stock-500.img` | Stock `RMX3357_13.1.0.500(CN01)` rollback boot image. |
| `rmx3357-neocore-companion.zip` | Companion module (`service.sh`, `power_sync.sh`, `system.prop`, `/system/bin/neocore-modprobe`). |
| `Image.gz` | Standalone compressed ARM64 kernel image for AnyKernel3 or manual repacking. |

### Quick start and rollback

> [!IMPORTANT]
> Unlock your bootloader and back up your stock `boot.img` before flashing.

1. Reboot to the bootloader and verify fastboot access:
   ```bash
   adb reboot bootloader
   fastboot devices
   ```
2. Flash the NeoCore boot image:
   ```bash
   fastboot flash boot boot-rmx3357-neocore.img
   ```
3. Reboot and install root tools:
   ```bash
   fastboot reboot
   ```
   Install the SukiSU-Nova Manager APK, flash `rmx3357-neocore-companion.zip` inside the manager (module documentation in [`userspace/README.md`](userspace/README.md)), and reboot once more.
4. **Hardware safe mode** — if a module causes a bootloop, press **Volume Down** (`KEY_VOLUMEDOWN`) three times during startup. The input driver (`drivers/input/input.c`) intercepts the sequence and disables module loading for that boot.
5. **Rollback to stock**:
   ```bash
   adb reboot bootloader
   fastboot flash boot boot-rmx3357-stock-500.img
   fastboot reboot
   ```

### Root and hiding (SukiSU-Nova, SuSFS v2.1.0, NoMount, VPNHide)

- **SukiSU-Nova (builtin-new)**: Integrated in-tree (`CONFIG_KSU=y`, `CONFIG_KSU_LSM_SECURITY_HOOKS=y`). `CONFIG_KPM` is disabled because `patch_linux` hangs early boot on MT6893 4.19.
- **SuSFS v2.1.0**: Full inline-hook integration (`CONFIG_KSU_SUSFS=y`, `CONFIG_KSU_SUSFS_INLINE_HOOK=y`) including `SUS_PATH`, `SUS_MOUNT`, `SUS_KSTAT`, `SPOOF_UNAME` (guarded by `static_branch_unlikely`), `HIDE_KSU_SUSFS_SYMBOLS`, `SPOOF_CMDLINE_OR_BOOTCONFIG`, `OPEN_REDIRECT`, and `SUS_MAP`. Uses `ANDROID_KABI_RESERVE(7..8)` in `task_struct` to preserve MediaTek KABI offsets and non-zero SID guards before SELinux policy load.
- **NoMount v2.3.1** (`CONFIG_NOMOUNT=y`): Kernel-level VFS path redirection and systemless overlay subsystem in `fs/nomount/`.
- **VPNHide Next** (`CONFIG_VPNHIDE=y`): Kernel-level VPN interface and socket cloaking in `security/vpnhide/`.
- **SELinux & Companion**: `CONFIG_SECURITY_SELINUX_BOOTPARAM=y` is enabled, and the companion module preserves App Freeze BPF access on boot while applying userspace optimizations.

### Power profiles, scheduler, and thermals

On stock realme UI, MediaTek `schedutil` frequently boosts Cortex-A78 cores into 2.6–3.0 GHz during light UI work, which raises power draw and heat. NeoCore adds lockless per-cluster ceilings (`smp_load_acquire(&sched_power_profile)`) inside `get_next_freq()` in `kernel/sched/cpufreq_schedutil.c` and exposes four profiles via `/proc/sys/kernel/sched_power_profile` (and sysfs `power_profile`, queued asynchronously via `sched_profile_work` to avoid `attr_set->update_lock` re-entry deadlocks).

| ID | Profile | Little (CPUs 0–3) | Mid (CPUs 4–6) | Prime (CPU 7) | Rate limits (up / down L-M-P) | Notes |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `0` | Super Power Saving | 1.625 GHz @ 906 mV | Offline via PPM (1.855 GHz @ 900 mV cap) | 1.998 GHz @ 875 mV | 1000 µs / 20-20-30 ms | Mid cluster gated via `mt_ppm_forcelimit_cpu_core`; 10% GPU margin (`10`/`100`); 180 Hz touch. |
| `1` | Power Saving | 1.625 GHz @ 906 mV | 1.985 GHz @ 950 mV | 2.141 GHz @ 900 mV | 1000 µs / 20-30-30 ms | All 8 cores online; 10% GPU margin (`10`/`100`); 360 Hz touch. |
| `2` | Balanced *(default)* | 1.800 GHz @ 950 mV | 2.354 GHz @ 1000 mV | 2.463 GHz @ 956 mV | 500 µs / 20-20-30 ms | Daily default; 15% GPU margin (`15`/`150`); 360 Hz touch. |
| `3` | GT Mode | 2.000 GHz (uncapped) | 2.600 GHz (uncapped) | 3.000 GHz (uncapped) | 250 µs / 30-30-30 ms | No cluster caps (`0` in table); 15% GPU margin (`15`/`150`); 360 Hz touch. |

Manual profile switching from a root shell:
```bash
cat /proc/sys/kernel/sched_power_profile
su -c sysctl -w kernel.sched_power_profile=2
```

#### Touch boost, harmonic timer, and brownout controls

`drivers/input/input.c` fires a 35 ms EAS boost on `EV_ABS` (`BTN_TOUCH` or `INPUT_PROP_DIRECT`) events with a 60 ms `atomic_long_cmpxchg()` debounce and tracks ownership under `touch_boost_lock` so vendor ORMS boosts are not cleared prematurely. Vendor touchpanel patch `0003-vendor-touchpanel-persist-360hz-on-resume.patch` stores `high_frame_value` under `ts->mutex` and reapplies it on resume (360 Hz in Profiles 1–3, 180 Hz in Profile 0).

With `CONFIG_HZ=360`, the tick interval is 2.777 ms, which divides cleanly into 120 Hz frames (3 ticks) and 60 Hz frames (6 ticks). `kernel/sched/rt.c` sets `sysctl_sched_rr_timeslice = (MSEC_PER_SEC * RR_TIMESLICE) / HZ` (100 ms at 360 Hz).

PMIC MT6359/MT6359P DLPT (`pmic_throttling_dlpt.c`) triggers at `bat_percent_limit=15` to guard against voltage droop below 3.4 V and exits above 18%, on charger attach, or when `bat_percent_limit` is set to `0` (`bat_percent_notify_spinlock` prevents missed `LEVEL_0` wakeups). `mtk_ppm_policy_pwr_thro.c` tracks `bat_per`, `bat_oc`, and `low_bat` budgets separately and applies the lowest non-zero active budget instead of stalling at 600 mW. Vendor charger patches (`0001`, `0002`) report dual-cell 4500 mAh (`4500000` µAh) via `POWER_SUPPLY_PROP_CHARGE_FULL_DESIGN` (bounded to 100–20000 mAh with 4500 mAh fallback) and enable `smart_chg_soh_support`.

In userspace, `power_sync.sh` binds ColorOS power tiles to `sched_power_profile` via Toybox `inotifyd` (`:cy` event filter) and isolates Bluetooth audio threads, MediaTek BT HAL, and dynamically resolved BTIF/BTCVSD IRQs on Little cores 0–3. `service.sh` stops MediaTek/ColorOS debuggers while keeping `oiface` active. See [`userspace/README.md`](userspace/README.md).

### Networking, containers, storage, and peripherals

#### USB CDC NCM, BBRv3, and `nftables`

- **USB CDC NCM**: RNDIS is disabled (`CONFIG_USB_CONFIGFS_RNDIS=n`) in favor of CDC NCM (`CONFIG_USB_CONFIGFS_NCM=y`, `CONFIG_USB_NET_CDC_NCM=y`), aliased to `rndis` in `f_ncm.c`. Includes fixes for `u_ether.c` skb leaks on disconnect, `f_ncm.c` hard-IRQ hrtimer deadlocks, and `xhci-mtk.c` procfs UAF.
- **TCP & Queuing**: Default TCP congestion control is `cubic` with **BBRv3** (`CONFIG_TCP_CONG_BBR=y`) and `westwood` built in, over `fq_codel` (`fq` and `cake` also available).
- **Firewall & Tunneling**: `CONFIG_WIREGUARD=y`, `TPROXY`, `TTL`/`HL` mangle targets, and full `nf_tables` (`CONFIG_NF_TABLES=y`, `NFT_NAT`, `NFT_MASQ`, `NFT_TPROXY`, `NF_FLOW_TABLE`, `NFT_FLOW_OFFLOAD`).
- **Filesystems**: `BTRFS`, `XFS`, `CIFS` (SMB3), `NTFS` (RO), `SQUASHFS` (ZSTD), `EXFAT`, `ISO9660`, `UDF`, `HFS`/`HFS+`, `EROFS` (with inline symlink next-page fix), and `OVERLAY_FS`. `NFS_FS` remains disabled for Android 13 VINTF compatibility.

#### Containers (Droidspaces / Docker / LXC) & Storage

- **Container Support**: Enables `SYSVIPC` (`sysvsem`/`sysvshm` placed below `task_struct.thread` to preserve KABI offset `3168`), `CFS_BANDWIDTH`, `CGROUP_PIDS`, `CGROUP_NET_PRIO`, `TMPFS_POSIX_ACL`, `CGROUP_DEVICE`, `CGROUP_FREEZER`, `DEVTMPFS`, `PID_NS`, `NET_NS`, `IPC_NS`, `UTS_NS`, `USER_NS`, `VETH`, `BRIDGE`, `BRIDGE_NETFILTER`, `MACVLAN`, and `NETFILTER_XT_MATCH_ADDRTYPE`. `CONFIG_SYSVIPC` and `CONFIG_IP6_NF_NAT` are masked in `/proc/config.gz` (`kernel/Makefile`) to satisfy Android 13 VINTF (`compatibility_matrix.7.xml`) while staying active in the kernel.
- **Storage & zRAM**: UFS 3.1 runs with `noop` I/O scheduler (`CONFIG_DEFAULT_NOOP=y`) and `BLK_WBT` (`BLK_WBT_MQ=y`). zRAM uses **LZ4KD** (`CONFIG_CRYPTO_LZ4KD=y`, `CONFIG_ZRAM_DEF_COMP_LZ4KD=y`) by default alongside `LZ4`. VM defaults set `vm_swappiness=100` and `watermark_scale_factor=150`; `CONFIG_ZRAM_WRITEBACK` is disabled.

#### Audio, USB peripherals, and loadable `.ko` modules

UAC1/UAC2 USB audio (`CONFIG_SND_USB_AUDIO=y`), UAC2 gadget (`CONFIG_USB_CONFIGFS_F_UAC2=y`), USB MIDI, and USB-UART serial drivers (CH341, CP210x, FTDI, PL2303) are built in. Loadable `=m` modules (`mac80211`, `ath9k_htc`, `carl9170`, `rt2800usb`, `rtl8187`, `rtl8xxxu`, `rndis_wlan`, SocketCAN `can`/`vcan`/`slcan`, `dvb_usb_rtl28xxu` SDR, `snd_aloop`, `g_serial`, `option`, `btusb`, `algif_*`, `null_blk`) can be loaded via `su -c neocore-modprobe <module>`.

#### KABI invariants, eBPF, and diagnostics

`build_kernel.sh` enforces `pahole` layout invariants (`net_device.dev_addr == 752`, `task_struct.thread == 3168`). `CONFIG_UPROBES=y` is kept active via `CONFIG_UPROBE_EVENTS=y` (required for the `3168` offset), and `CONFIG_DYNAMIC_DEBUG=y` is kept enabled for prebuilt vendor `.ko` modules (`__dynamic_pr_debug`), alongside `CONFIG_BPF_SYSCALL=y`, `CONFIG_BPF_JIT=y`, `CONFIG_KALLSYMS_ALL=y`, `CONFIG_PSTORE_RAM=y` (Ramoops), and `CONFIG_USB_SERIAL_CONSOLE=y`, while production debug overhead (`KPROBES`, `PRINTK_TIME`, `PM_DEBUG`, `MTK_SCHED_TRACERS`, `MTK_DEBUG_TRACER`) is trimmed.

### System requirements

- Device: Realme GT Neo 2T (`RMX3357` / `RE5469`), MediaTek Dimensity 1200 5G (`MT6893`)
- Firmware: `RMX3357_13.1.0.500(CN01)` (realme UI 4.0 / ColorOS 13.1, Android 13)
- Bootloader: unlocked

### Building from source

- Toolchain: AOSP Clang 12 (`clang-r416183b`), `ld.lld`, LLVM binutils, GNU binutils (`aarch64-linux-gnu-`, `arm-linux-gnueabi-`)
- Config: `arch/arm64/configs/stock.config` merged with `arch/arm64/configs/custom_rmx3357.config` via `scripts/kconfig/merge_config.sh -m`
- Dependencies: `bc`, `bison`, `flex`, `libssl-dev`, `pahole`, `zip`, `binutils-aarch64-linux-gnu`, `binutils-arm-linux-gnueabi`, `libelf-dev`, `ccache` (optional)

```bash
# Clone kernel and pinned vendor tree side by side
git clone --recursive https://github.com/NicosXRus/kernel-realme-gt-neo-2t kernel-4.19
git clone https://github.com/realme-kernel-opensource/realme_X7max_GTneo_GTneo2T-AndroidT-vendor-source vendor_repo
git -C vendor_repo checkout d345e9bed403a56e954104f08407605e82b2181e
mv vendor_repo/vendor ./vendor && rm -rf vendor_repo
ln -sfn "$PWD/kernel-4.19/drivers" ./drivers

# Run build and packaging
cd kernel-4.19
export CLANG_PATH=/path/to/clang-r416183b/bin
./scripts/build/build_kernel.sh
```

### Sources

- [NeoCore Upstream (gimgiwer)](https://github.com/gimgiwer/kernel-realme-gt-neo-2t)
- [Realme Open Source Kernel Base](https://github.com/realme-kernel-opensource/realme_X7max_GTneo_GTneo2T-AndroidT-kernel-source)
- [Realme Open Source Vendor Base](https://github.com/realme-kernel-opensource/realme_X7max_GTneo_GTneo2T-AndroidT-vendor-source)
- [SukiSU-Ultra / SukiSU-Nova](https://github.com/SukiSU-Ultra/SukiSU-Ultra)
- [SuSFS](https://gitlab.com/simonpunk/susfs4ksu)
- [Hybrid Mount](https://github.com/Hybrid-Mount/meta-hybrid_mount)
- [NeoZygisk](https://github.com/JingMatrix/NeoZygisk)

---

<a name="русский"></a>
## Русский

Кастомное ядро Linux 4.19.191 для **Realme GT Neo 2T** (`RMX3357` / `RE5469`) на платформе **MediaTek Dimensity 1200 5G** (`MT6893`) под стоковую прошивку **`RMX3357_13.1.0.500(CN01)`** (realme UI 4.0 / Android 13).

### Содержание

- [Файлы релиза](#файлы-релиза)
- [Быстрая установка и возврат на сток](#быстрая-установка-и-возврат-на-сток)
- [Root и сокрытие (SukiSU-Nova, SuSFS v2.1.0, NoMount, VPNHide)](#root-и-сокрытие-sukisu-nova-susfs-v210-nomount-vpnhide)
- [Профили питания, планировщик и термоконтроль](#профили-питания-планировщик-и-термоконтроль)
- [Сеть, контейнеры, накопитель и периферия](#сеть-контейнеры-накопитель-и-периферия)
- [Системные требования](#системные-требования)
- [Сборка из исходников](#сборка-из-исходников)
- [Источники](#источники)

### Файлы релиза

| Файл | Назначение |
| :--- | :--- |
| `boot-rmx3357-neocore.img` | Образ `boot` (32 МБ) для стоковой ColorOS / realme UI (`kernelsu.force_feature=kernel_umount:1`). |
| `boot-rmx3357-stock-500.img` | Стоковый образ `RMX3357_13.1.0.500(CN01)` для отката. |
| `rmx3357-neocore-companion.zip` | Модуль-компаньон (`service.sh`, `power_sync.sh`, `system.prop`, `/system/bin/neocore-modprobe`). |
| `Image.gz` | Сжатый образ ядра ARM64 для AnyKernel3 или ручной перепаковки. |

### Быстрая установка и возврат на сток

> [!IMPORTANT]
> Перед прошивкой разблокируйте загрузчик и сохраните резервную копию родного `boot.img`.

1. Перезагрузите устройство в загрузчик и проверьте `fastboot`:
   ```bash
   adb reboot bootloader
   fastboot devices
   ```
2. Прошейте образ NeoCore:
   ```bash
   fastboot flash boot boot-rmx3357-neocore.img
   ```
3. Перезагрузитесь и установите root-инструменты:
   ```bash
   fastboot reboot
   ```
   Установите менеджер SukiSU-Nova, прошейте через него `rmx3357-neocore-companion.zip` (документация модуля в [`userspace/README.md`](userspace/README.md)) и ещё раз перезагрузитесь.
4. **Аппаратный безопасный режим** — если модуль вызвал бутлуп, нажмите **Громкость вниз** (`KEY_VOLUMEDOWN`) три раза подряд во время старта устройства. Драйвер ввода (`drivers/input/input.c`) перехватит серию нажатий и отключит загрузку модулей на этот запуск.
5. **Откат на сток**:
   ```bash
   adb reboot bootloader
   fastboot flash boot boot-rmx3357-stock-500.img
   fastboot reboot
   ```

### Root и сокрытие (SukiSU-Nova, SuSFS v2.1.0, NoMount, VPNHide)

- **SukiSU-Nova (builtin-new)**: Встроен в дерево ядра (`CONFIG_KSU=y`, `CONFIG_KSU_LSM_SECURITY_HOOKS=y`). `CONFIG_KPM` отключён, так как бинарный патчер `patch_linux` вешает ранний старт на MT6893 4.19.
- **SuSFS v2.1.0**: Полная интеграция через inline-хуки (`CONFIG_KSU_SUSFS=y`, `CONFIG_KSU_SUSFS_INLINE_HOOK=y`): `SUS_PATH`, `SUS_MOUNT`, `SUS_KSTAT`, `SPOOF_UNAME` (с проверкой `static_branch_unlikely`), `HIDE_KSU_SUSFS_SYMBOLS`, `SPOOF_CMDLINE_OR_BOOTCONFIG`, `OPEN_REDIRECT`, `SUS_MAP`. Использует `ANDROID_KABI_RESERVE(7..8)` в `task_struct` для сохранения смещений MediaTek KABI и защиту от нулевых SID до загрузки SELinux-политики.
- **NoMount v2.3.1** (`CONFIG_NOMOUNT=y`): Подсистема перенаправления VFS-путей и бессистемного монтирования на уровне ядра (`fs/nomount/`).
- **VPNHide Next** (`CONFIG_VPNHIDE=y`): Сокрытие VPN-интерфейсов и сокетов на уровне ядра (`security/vpnhide/`).
- **SELinux и компаньон**: Включён `CONFIG_SECURITY_SELINUX_BOOTPARAM=y`, а модуль-компаньон сохраняет доступ App Freeze к BPF при загрузке и применяет userspace-оптимизации.

### Профили питания, планировщик и термоконтроль

На стоковой realme UI планировщик `schedutil` часто задирает частоты ядер Cortex-A78 до 2.6–3.0 ГГц при обычной прокрутке интерфейса, что повышает нагрев и расход батареи. NeoCore добавляет lockless-ограничения частот по кластерам (`smp_load_acquire(&sched_power_profile)`) внутри `get_next_freq()` (`kernel/sched/cpufreq_schedutil.c`) и предоставляет четыре профиля через `/proc/sys/kernel/sched_power_profile` (а также sysfs `power_profile` с асинхронной записью через `sched_profile_work` во избежание deadlock-ов на `attr_set->update_lock`).

| ID | Профиль | Little (CPU 0–3) | Mid (CPU 4–6) | Prime (CPU 7) | Задержки (up / down L-M-P) | Примечание |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `0` | Суперэнергосбережение | 1.625 ГГц @ 906 мВ | Отключён через PPM (лимит 1.855 ГГц @ 900 мВ) | 1.998 ГГц @ 875 мВ | 1000 мкс / 20-20-30 мс | Mid-кластер отключается через `mt_ppm_forcelimit_cpu_core`; запас GPU 10%; тач 180 Гц. |
| `1` | Энергосбережение | 1.625 ГГц @ 906 мВ | 1.985 ГГц @ 950 мВ | 2.141 ГГц @ 900 мВ | 1000 мкс / 20-30-30 мс | Все 8 ядер активны; запас GPU 10%; тач 360 Гц. |
| `2` | Сбалансированный *(по умолчанию)* | 1.800 ГГц @ 950 мВ | 2.354 ГГц @ 1000 мВ | 2.463 ГГц @ 956 мВ | 500 мкс / 20-20-30 мс | Профиль по умолчанию; запас GPU 15%; тач 360 Гц. |
| `3` | GT-режим | 2.000 ГГц (без лимита) | 2.600 ГГц (без лимита) | 3.000 ГГц (без лимита) | 250 мкс / 30-30-30 мс | Без искусственных ограничений частот; запас GPU 15%; тач 360 Гц. |

Ручное переключение профиля из root-терминала:
```bash
cat /proc/sys/kernel/sched_power_profile
su -c sysctl -w kernel.sched_power_profile=2
```

#### Touch Boost, таймер 360 Гц и защита от просадок напряжения

`drivers/input/input.c` выдает 35 мс EAS-буст при событиях `EV_ABS` (`BTN_TOUCH` или `INPUT_PROP_DIRECT`) с защитой от дребезга 60 мс (`atomic_long_cmpxchg()`) и отслеживанием владельца под `touch_boost_lock`, чтобы не сбрасывать штатный ORMS-буст раньше времени. Вендорный патч `0003-vendor-touchpanel-persist-360hz-on-resume.patch` сохраняет `high_frame_value` под `ts->mutex` и восстанавливает 360 Гц после пробуждения экрана (180 Гц в профиле `0`).

С `CONFIG_HZ=360` длительность тика составляет 2.777 мс — это кратно и 120 Гц кадрам (3 тика), и 60 Гц кадрам (6 тиков). В `kernel/sched/rt.c` квант RT вычисляется как `(MSEC_PER_SEC * RR_TIMESLICE) / HZ` (100 мс при 360 Гц).

Контроллер PMIC MT6359/MT6359P DLPT (`pmic_throttling_dlpt.c`) активируется при `bat_percent_limit=15` для защиты от просадок ниже 3.4 В и отключается выше 18%, при подключении зарядки или при `bat_percent_limit=0` (`bat_percent_notify_spinlock` исключает потерю уведомлений `LEVEL_0`). `mtk_ppm_policy_pwr_thro.c` раздельно учитывает лимиты `bat_per`, `bat_oc` и `low_bat` и применяет минимальный ненулевой лимит. Патчи зарядки (`0001`, `0002`) передают корректную ёмкость 4500 мА·ч (`4500000` мкА·ч) и включают `smart_chg_soh_support`.

В userspace скрипт `power_sync.sh` связывает переключатели питания ColorOS с `sched_power_profile` через Toybox `inotifyd` (`:cy`) и изолирует потоки Bluetooth-аудио, BT HAL и динамически найденные IRQ BTIF/BTCVSD на энергоэффективных ядрах 0–3. См. [`userspace/README.md`](userspace/README.md).

### Сеть, контейнеры, накопитель и периферия

#### USB CDC NCM, BBRv3 и `nftables`

- **USB CDC NCM**: RNDIS заменён на CDC NCM (`CONFIG_USB_CONFIGFS_NCM=y`, `CONFIG_USB_NET_CDC_NCM=y`) с алиасом `rndis` в `f_ncm.c`. Включены исправления утечки skb в `u_ether.c`, deadlock-а hrtimer в `f_ncm.c` и UAF в `xhci-mtk.c`.
- **TCP и планировщики очередей**: По умолчанию используется `cubic` + вкомпилированы **BBRv3** (`CONFIG_TCP_CONG_BBR=y`) и `westwood`, поверх `fq_codel` (также доступны `fq` и `cake`).
- **Сеть и туннели**: `CONFIG_WIREGUARD=y`, `TPROXY`, `TTL`/`HL` mangle, полный стек `nf_tables` (`CONFIG_NF_TABLES=y`, `NFT_NAT`, `NFT_MASQ`, `NFT_TPROXY`, `NF_FLOW_TABLE`, `NFT_FLOW_OFFLOAD`).
- **Файловые системы**: `BTRFS`, `XFS`, `CIFS` (SMB3), `NTFS` (RO), `SQUASHFS` (ZSTD), `EXFAT`, `ISO9660`, `UDF`, `HFS`/`HFS+`, `EROFS` (с фиксом чтения inline-симлинков на следующей странице метаданных) и `OVERLAY_FS`. `NFS_FS` отключён для совместимости с VINTF Android 13.

#### Контейнеры (Droidspaces / Docker / LXC) и накопитель

- **Контейнеризация**: Включены `SYSVIPC` (`sysvsem`/`sysvshm` вынесены ниже `task_struct.thread` для сохранения смещения KABI `3168`), `CFS_BANDWIDTH`, `CGROUP_PIDS`, `CGROUP_NET_PRIO`, `TMPFS_POSIX_ACL`, `CGROUP_DEVICE`, `CGROUP_FREEZER`, `DEVTMPFS`, пространства имён (`PID_NS`, `NET_NS`, `IPC_NS`, `UTS_NS`, `USER_NS`), `VETH`, `BRIDGE`, `BRIDGE_NETFILTER`, `MACVLAN`, `NETFILTER_XT_MATCH_ADDRTYPE`. `CONFIG_SYSVIPC` и `CONFIG_IP6_NF_NAT` маскируются в `/proc/config.gz` (`kernel/Makefile`) для прохождения Android 13 VINTF (`compatibility_matrix.7.xml`), оставаясь активными в ядре.
- **Накопитель и zRAM**: UFS 3.1 работает с планировщиком `noop` (`CONFIG_DEFAULT_NOOP=y`) и `BLK_WBT` (`BLK_WBT_MQ=y`). Для zRAM по умолчанию используется **LZ4KD** (`CONFIG_CRYPTO_LZ4KD=y`, `CONFIG_ZRAM_DEF_COMP_LZ4KD=y`) наряду с `LZ4`. Настройки VM: `vm_swappiness=100`, `watermark_scale_factor=150`; `CONFIG_ZRAM_WRITEBACK` отключён.

#### Аудио, USB-периферия и загружаемые модули `.ko`

Встроенная поддержка UAC1/UAC2 USB-аудио (`CONFIG_SND_USB_AUDIO=y`), UAC2 gadget, USB MIDI и USB-UART (CH341, CP210x, FTDI, PL2303). Внешние модули `=m` (Wi-Fi-адаптеры `mac80211`/`ath9k_htc`/`rt2800usb`/`rtl8187`/`rtl8xxxu`, SocketCAN, `dvb_usb_rtl28xxu` SDR, `snd_aloop`, `g_serial`, `option`, `btusb`, `algif_*`, `null_blk`) можно загружать через `su -c neocore-modprobe <модуль>`.

#### Инварианты KABI, eBPF и диагностика

`build_kernel.sh` проверяет смещения структур через `pahole` (`net_device.dev_addr == 752`, `task_struct.thread == 3168`). `CONFIG_UPROBES=y` удерживается активным через `CONFIG_UPROBE_EVENTS=y` (необходимо для смещения `3168`), а `CONFIG_DYNAMIC_DEBUG=y` оставлен включённым для предсобранных вендорных `.ko`-модулей (`__dynamic_pr_debug`), вместе с `CONFIG_BPF_SYSCALL=y`, `CONFIG_BPF_JIT=y`, `CONFIG_KALLSYMS_ALL=y`, `CONFIG_PSTORE_RAM=y` (Ramoops) и `CONFIG_USB_SERIAL_CONSOLE=y`, при этом лишние отладочные опции (`KPROBES`, `PRINTK_TIME`, `PM_DEBUG`, `MTK_SCHED_TRACERS`, `MTK_DEBUG_TRACER`) отключены.

### Системные требования

- Устройство: Realme GT Neo 2T (`RMX3357` / `RE5469`), MediaTek Dimensity 1200 5G (`MT6893`)
- Прошивка: `RMX3357_13.1.0.500(CN01)` (realme UI 4.0 / ColorOS 13.1, Android 13)
- Загрузчик: разблокирован

### Сборка из исходников

- Инструментарий: AOSP Clang 12 (`clang-r416183b`), `ld.lld`, LLVM binutils, GNU binutils (`aarch64-linux-gnu-`, `arm-linux-gnueabi-`)
- Конфигурация: `arch/arm64/configs/stock.config` + `arch/arm64/configs/custom_rmx3357.config` через `scripts/kconfig/merge_config.sh -m`
- Зависимости: `bc`, `bison`, `flex`, `libssl-dev`, `pahole`, `zip`, `binutils-aarch64-linux-gnu`, `binutils-arm-linux-gnueabi`, `libelf-dev`, `ccache` (опционально)

```bash
# Клонирование ядра и вендорного дерева рядом друг с другом
git clone --recursive https://github.com/NicosXRus/kernel-realme-gt-neo-2t kernel-4.19
git clone https://github.com/realme-kernel-opensource/realme_X7max_GTneo_GTneo2T-AndroidT-vendor-source vendor_repo
git -C vendor_repo checkout d345e9bed403a56e954104f08407605e82b2181e
mv vendor_repo/vendor ./vendor && rm -rf vendor_repo
ln -sfn "$PWD/kernel-4.19/drivers" ./drivers

# Сборка и упаковка
cd kernel-4.19
export CLANG_PATH=/path/to/clang-r416183b/bin
./scripts/build/build_kernel.sh
```

### Источники

- [NeoCore Upstream (gimgiwer)](https://github.com/gimgiwer/kernel-realme-gt-neo-2t)
- [Realme Open Source Kernel Base](https://github.com/realme-kernel-opensource/realme_X7max_GTneo_GTneo2T-AndroidT-kernel-source)
- [Realme Open Source Vendor Base](https://github.com/realme-kernel-opensource/realme_X7max_GTneo_GTneo2T-AndroidT-vendor-source)
- [SukiSU-Ultra / SukiSU-Nova](https://github.com/SukiSU-Ultra/SukiSU-Ultra)
- [SuSFS](https://gitlab.com/simonpunk/susfs4ksu)
- [Hybrid Mount](https://github.com/Hybrid-Mount/meta-hybrid_mount)
- [NeoZygisk](https://github.com/JingMatrix/NeoZygisk)
