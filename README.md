# HW3：Linux 掛載 — 透過 SD 卡開機（PetaLinux 2018.3）

> 學號：f115112130　姓名：蔡孟廷

開發板：ego-xz7（Zynq-7000 xc7z020clg484-1，腳位與 ZedBoard 相容）
工具：Vivado 2018.3、PetaLinux 2018.3、Ubuntu 18.04.6（VirtualBox 7.2.22 虛擬機）

## 作業要求
- **基本要求**：透過 SD 卡開機，需要 ① kernel image ② FS
- **Bonus**：自己從原始碼 build ① Bootloader ② Kernel ③ FS（附 source URL），設定 bootloader 後開機進到 Linux 畫面

## 開機流程

```
上電 → BootROM 讀 SD 卡 BOOT.BIN
         ├─ FSBL         初始化 DDR / 時脈 / MIO（來自 Vivado 的 ps7_init）
         ├─ bitstream    設定 PL（本作業只有 Zynq PS，PL 沒有自訂電路）
         └─ U-Boot       bootloader
U-Boot 讀 image.ub（FIT image）
         ├─ ① kernel image（Linux 4.14.0-xilinx-v2018.3, zImage）
         ├─ device tree（system.dtb）
         └─ ② rootfs（initramfs）
Linux 開機 → ttyPS0 (115200) → login: root
```

| SD 卡檔案 | 大小 | 內容 |
|---|---|---|
| `BOOT.BIN` | 約 4.4 MB | FSBL + bitstream + U-Boot |
| `image.ub` | 約 9.5 MB | **① kernel image** + device tree + **② FS（initramfs）** |

## 硬體（Vivado Block Design）
HW3 只要求開機，所以 Block Design **只放一顆 Zynq PS**，`FCLK_CLK0` 接回 `M_AXI_GP0_ACLK`，不放任何自訂 IP（HW2 的 btnled_ip 留給 HW4）。

![HW3 Block Design：只有 Zynq PS](docs/block_design.png)

PS 設定必須和 ego-xz7 板子一致，否則 FSBL 會在 `ps7_init` 就失敗（見問題 #16）：

| 設定 | 值 |
|---|---|
| Bank 0 I/O Voltage | LVCMOS 3.3V |
| Bank 1 I/O Voltage | **LVCMOS 1.8V** |
| DDR | DDR3，**MT41K256M16 RE-125**，32 bit（1 GB） |
| UART 1 | MIO 48 .. 49，115200（Linux 的 ttyPS0） |
| SD 0 | **MIO 40 .. 45**，Card Detect = MIO 47 |
| Ethernet 0 | MIO 16 .. 27，MDIO = MIO 52 .. 53 |
| 晶振 | 33.333333 MHz |

Vivado 的設定截圖（ZYNQ7 Processing System → MIO Configuration / DDR Configuration）：

| Bank 電壓 | DDR 型號 |
|---|---|
| ![Bank 0 3.3V、Bank 1 1.8V](docs/ps_config/bank_voltage.png) | ![MT41K256M16 RE-125](docs/ps_config/ddr_part.png) |

| SD 0（MIO 40..45） | UART 1（MIO 48..49） |
|---|---|
| ![SD 0](docs/ps_config/sd0.png) | ![UART 1](docs/ps_config/uart1.png) |

| Ethernet 0（MIO 16..27） | Ethernet 0 MDIO（MIO 52..53） |
|---|---|
| ![Enet0](docs/ps_config/enet0_mio.png) | ![MDIO](docs/ps_config/enet0_mdio.png) |

## 環境準備
1. VirtualBox 建立 Ubuntu 18.04.6 64-bit 虛擬機（8 CPU、8GB RAM、硬碟 ≥150GB）
   - PetaLinux 2018.3 只支援 Ubuntu 16.04 / 18.04，安裝後跳出升級 20.04 一律選 **Don't Upgrade**
2. 安裝 Guest Additions（剪貼簿、共用資料夾）
3. 安裝相依套件並把 `/bin/sh` 改成 bash：
   ```bash
   sudo dpkg --add-architecture i386 && sudo apt update
   sudo apt install -y tofrodos iproute2 gawk xvfb gcc git make net-tools libncurses5-dev \
     tftpd zlib1g-dev zlib1g:i386 libssl-dev flex bison libselinux1 gnupg wget diffstat \
     chrpath socat xterm autoconf libtool tar unzip texinfo gcc-multilib build-essential \
     libsdl1.2-dev libglib2.0-dev screen pax gzip python
   sudo dpkg-reconfigure dash        # 選 No
   ```
4. 下載 `petalinux-v2018.3-final-installer.run`（MD5 `254217dcb6969d4be4ffcc0278ac58bd`）並安裝到 `~/petalinux/2018.3`（見問題 #6，需暫時使用 bash 4.3）

## 建置步驟
硬體檔：上面那個只有 Zynq PS 的 Block Design，Vivado Export Hardware（勾 Include bitstream）產生的 `design_1_wrapper.hdf`，放在 `~/hw_pure/`。

```bash
source ~/petalinux/2018.3/settings.sh
petalinux-create -t project --template zynq -n hw3_pure
cd hw3_pure
petalinux-config --get-hw-description=~/hw_pure --oldconfig
petalinux-build
petalinux-package --boot --fsbl images/linux/zynq_fsbl.elf \
    --fpga images/linux/system.bit --u-boot --force
```
也可以直接執行 [`scripts/build.sh`](scripts/build.sh)。

## SD 卡準備
1. 16GB SDHC，原本是樹莓派開機卡（Windows 只看到 256MB boot 分割區）
2. 用 `diskpart` 清除並重新格式化：
   ```
   list disk
   select disk 3          ← 確認是 14GB 的 SDHC Card
   detail disk
   clean
   create partition primary
   format fs=fat32 quick label=BOOT
   assign
   ```
3. 把 `BOOT.BIN`、`image.ub` 複製到 SD 卡根目錄
4. 板子 Boot 跳線切到 SD 模式，UART 115200 連線，上電

## 結果
### QEMU 模擬開機（`petalinux-boot --qemu --kernel`）
完整 log 見 [`docs/qemu_boot_log.txt`](docs/qemu_boot_log.txt)。
```
Linux version 4.14.0-xilinx-v2018.3 ... #2 SMP PREEMPT Wed Nov 25 08:45:27 UTC 2026
OF: fdt: Machine model: xlnx,zynq-7000
smp: Brought up 1 node, 2 CPUs
PetaLinux 2018.3 hw3_linux /dev/ttyPS0
hw3_linux login: root
root@hw3_linux:~# uname -a
Linux hw3_linux 4.14.0-xilinx-v2018.3 #2 SMP PREEMPT Wed Nov 25 08:45:27 UTC 2026 armv7l GNU/Linux
```
- `cat /proc/cpuinfo`：2 顆 ARMv7（Cortex-A9），Hardware: Xilinx Zynq Platform
- `df -h`：rootfs 為 initramfs，掛在 RAM（devtmpfs 488M、tmpfs 503M）

### 實機 SD 卡開機（2026/12/03）
板子 SW8 撥成 SD 模式（上上下下上上），UART 接 J1，PuTTY COM6 115200。DONE 燈亮，開到 login：
```
PetaLinux 2018.3 hw3_pure /dev/ttyPS0
hw3_pure login: root
root@hw3_pure:~# mount /dev/mmcblk0p1 /mnt
root@hw3_pure:~# grep -a -o "U-Boot 20[0-9.]* ([^)]*)" /mnt/BOOT.BIN
U-Boot 2018.01 (Dec 03 2026 - 07:42:51 +0000)
root@hw3_pure:~# uname -a
Linux hw3_pure 4.14.0-xilinx-v2018.3 #1 SMP PREEMPT Thu Dec 3 07:46:43 UTC 2026 armv7l GNU/Linux
root@hw3_pure:~# cat /proc/version
Linux version 4.14.0-xilinx-v2018.3 (oe-user@oe-host) (gcc version 7.3.0 (GCC)) #1 SMP PREEMPT Thu Dec 3 07:46:43 UTC 2026
root@hw3_pure:~# cat /etc/issue
PetaLinux 2018.3 \n \l
```
| 項目 | 版本 |
|---|---|
| Bootloader | U-Boot 2018.01（xilinx-v2018.3） |
| ① Kernel | Linux 4.14.0-xilinx-v2018.3，armv7l，GCC 7.3.0 |
| ② FS | PetaLinux 2018.3 rootfs（initramfs） |


## 遇到的問題與解決方法

| # | 問題 | 原因 | 解決方法 |
|---|---|---|---|
| 1 | 不知道從哪開始、沒有 Linux 環境 | PetaLinux 與 kernel 只能在 Linux 主機上編譯 | VirtualBox 安裝 Ubuntu 18.04.6 |
| 2 | VirtualBox 建立後選了「無人值守安裝」、OS 版本顯示 18.10 | 精靈預設值 | 取消勾選無人值守安裝；OS 版本改為 Ubuntu 18.04 LTS (64-bit) |
| 3 | 滑鼠被鎖在虛擬機、不能複製貼上 | 沒裝 Guest Additions；第一次安裝失敗 `make: not found` | `sudo apt install build-essential gcc make perl dkms linux-headers-$(uname -r)` → `sudo /sbin/rcvboxadd quicksetup all`；開啟「共用剪貼簿：雙向」；Guest Additions 光碟沒掛載時 `sudo mount /dev/cdrom /mnt/cdrom` |
| 4 | 終端機 Ctrl+Shift+V 沒反應；按 Ctrl+C 結果把安裝程式中斷 | Windows 的 Ctrl+Shift 被輸入法切換攔截；終端機 Ctrl+C = 中斷程式 | 貼上用右鍵 Paste 或 Shift+Insert；複製用右鍵 Copy |
| 5 | PetaLinux 下載頁找不到（舊 Xilinx 網址被導到 AMD 文件搜尋） | Xilinx 併入 AMD | 直接連結 `https://www.xilinx.com/member/forms/download/xef.html?filename=petalinux-v2018.3-final-installer.run`，下載後用 `md5sum` 驗證 |
| 6 | 安裝時 `locked_signs: bad array subscript`，`Installing  Yocto SDK` 架構名稱空白，arm SDK 裝到錯的位置 | Ubuntu 18.04 的 bash 4.4 與 2018.x 安裝程式不相容（改英文語系無效） | 編譯 bash 4.3.30，安裝期間暫時替換 `/bin/bash`，裝完換回 4.4；成功時會看到 `Installing arm Yocto SDK ...` |
| 7 | 安裝失敗 `No space left on device` | 虛擬硬碟停在預設 25GB | VirtualBox 媒體管理員把 vdi 放大，Ubuntu 內 `sudo growpart /dev/sda 1` + `sudo resize2fs /dev/sda1` |
| 8 | 安裝目錄 `is not empty` | `rm -rf dir/*` 不會刪隱藏檔 | 直接 `rm -rf ~/petalinux/2018.3 && mkdir -p ~/petalinux/2018.3` |
| 9 | `petalinux-config` 失敗：`Your display is too small to run Menuconfig!` | 終端機小於 80×19 | 加 `--oldconfig` 跳過選單，或放大視窗 / Ctrl+- 縮小字體 |
| 10 | 找不到 `pl.dtsi` | 2018.3 在 `petalinux-build` 時才產生 device tree | build 後再看；或用 `unzip -p system.hdf design_1.hwh \| grep btnled` 確認硬體檔內容 |
| 11 | Ubuntu 一直自動上鎖 | GNOME 預設 | `gsettings set org.gnome.desktop.screensaver lock-enabled false` 等（自動睡眠會中斷編譯，一併關閉） |
| 12 | 從 Ubuntu 拖檔案到 Windows 失敗 | VirtualBox 拖放不穩定 | 改用共用資料夾 `D:\vmshare` ↔ `/media/sf_vmshare`（`sudo usermod -aG vboxsf tim` 後免 sudo） |
| 13 | SD 卡 16GB 只顯示 250MB | 舊樹莓派卡，ext4 分割區 Windows 看不到 | `diskpart clean` 後重建單一 FAT32 分割區 |
| 14 | 用了哪一個 hdf？ | USB 隨身碟有多個舊專案 | 用修改日期（2026/11/19 15:32）與內容（含 `btnled_ip_0`）確認是 HW2 新版硬體 |
| 15 | 實機開機 DONE 燈不亮、UART 完全沒輸出 | Zynq PS 沒開 **SD 0**，FSBL 讀不到 SD 卡（XSCT 讀到開機模式 = 5（SD）、BootROM 錯誤碼 0、pc 停在 OCM `0x485c`，代表卡在 FSBL） | Vivado ZYNQ7 → Peripheral I/O Pins 勾 SD 0（MIO 40..45、CD = MIO 47），重新 Export Hardware、petalinux-build、petalinux-package |
| 16 | 開了 SD 0 還是不行，XSCT 只看得到 `xc7z020`（ARM 核心消失）、`FPGA is not configured` | PS 設定跟板子不符（**Bank 1 設成 3.3V**，板子是 1.8V；DDR 型號也要對），FSBL 在 `ps7_init` 就失敗，晶片進入 lockdown | 用 `unzip -p xxx.hdf '*.hwh' \| grep PCW_...` 讀出 PS 設定比對；改成 Bank 1 = LVCMOS 1.8V、DDR = MT41K256M16 RE-125；另開只有 Zynq PS 的乾淨專案 `hw3_pure` 驗證成功 |
| 17 | 不確定是板子壞還是自己的檔案壞 | — | 先用同學能開機的 BOOT.BIN 測試，確認板子、SD 卡、COM 埠都正常，再縮小範圍到自己的 FSBL；FSBL 加 `YAML_COMPILER_FLAGS_append = " -DFSBL_DEBUG_INFO"` 可印出除錯訊息 |
| 18 | PuTTY 畫面出現一堆 `command not found` | PuTTY 按右鍵 = 貼上，不小心把剪貼簿內容送出 | PuTTY 只用左鍵拖曳選取（自動複製），貼上才按右鍵 |

可忽略的警告：`This is not a supported OS`、`syntax error in expression (10#15~1)`、`No tftp server found`、`sysvinit-inittab scriptlet failed`、`Failed to copy built images to tftp dir`。

## Bonus：自己從原始碼 build Bootloader / Kernel / FS

不使用 PetaLinux 的一鍵打包，三個元件分別從原始碼編譯，再手動設定 U-Boot 開機。
完整指令見 [`bonus/build_bonus.sh`](bonus/build_bonus.sh)。

### Source URL
| 元件 | Source URL | 版本 / 設定 |
|---|---|---|
| ① Bootloader（U-Boot） | https://github.com/Xilinx/u-boot-xlnx | tag `xilinx-v2018.3`，`zynq_zed_defconfig` |
| ② Kernel | https://github.com/Xilinx/linux-xlnx | tag `xilinx-v2018.3`，`xilinx_zynq_defconfig`，`uImage`（LOADADDR 0x8000）+ `zynq-zed.dtb` |
| ③ FS（Buildroot） | https://buildroot.org/downloads/buildroot-2019.02.11.tar.gz | `zynq_zed_defconfig`，關閉 kernel / U-Boot，輸出 ext4 |

交叉編譯器：PetaLinux 2018.3 內附 Linaro GCC 7.3（`arm-linux-gnueabihf-`）。

### 產出
| 檔案 | 大小 | 說明 |
|---|---|---|
| `BOOT.bin` | 4.5 MB | FSBL + bitstream + **自己 build 的 U-Boot**（[`bonus/boot.bif`](bonus/boot.bif)） |
| `uImage` | 3.8 MB | **自己 build 的 kernel**（Linux-4.14.0-xilinx，Load Address 0x8000） |
| `devicetree.dtb` | 9.7 KB | zynq-zed device tree |
| `boot.scr` | 313 B | U-Boot 開機腳本（[`bonus/boot.cmd`](bonus/boot.cmd)） |
| `rootfs.ext4` | 128 MB | **自己 build 的 FS**（Buildroot，`rootfs.ext4 -> rootfs.ext2`，格式為 ext4） |

### Bootloader 設定開機
[`bonus/boot.cmd`](bonus/boot.cmd) 經 `mkimage -T script` 轉成 `boot.scr`，U-Boot 開機時自動執行；也可在 `Zynq>` 提示字元手動輸入：
```
setenv bootargs console=ttyPS0,115200 root=/dev/mmcblk0p2 rw rootwait
fatload mmc 0 0x3000000 uImage
fatload mmc 0 0x2A00000 devicetree.dtb
bootm 0x3000000 - 0x2A00000
```
| 指令 | 意思 |
|---|---|
| `bootargs` | console 用 UART（ttyPS0, 115200）；rootfs 在 SD 卡第 2 分割區（ext4），可讀寫，等待 SD 卡就緒 |
| `fatload ... uImage` | 從 SD 卡 FAT 分割區把 kernel 載入記憶體 0x3000000 |
| `fatload ... devicetree.dtb` | 把 device tree 載入 0x2A00000 |
| `bootm 0x3000000 - 0x2A00000` | 啟動 kernel；`-` 表示不使用 initramfs，rootfs 從 SD 卡掛載 |

### SD 卡配置
在 Ubuntu 用 loop device 做出完整的 SD 卡映像檔 `sdcard.img`（300 MB），再用 balenaEtcher 燒進 SD 卡：
```bash
dd if=/dev/zero of=sdcard.img bs=1M count=300
printf 'label: dos\n1M,100M,c,*\n,,83\n' | sfdisk sdcard.img
LOOP=$(sudo losetup -fP --show sdcard.img)
sudo mkfs.vfat -F 32 -n BOOT ${LOOP}p1
sudo mount ${LOOP}p1 /mnt/sd1
sudo cp BOOT.bin uImage devicetree.dtb boot.scr /mnt/sd1/ && sudo umount /mnt/sd1
sudo dd if=buildroot-2019.02.11/output/images/rootfs.ext4 of=${LOOP}p2 bs=1M
sudo losetup -d $LOOP
```
結果：
```
Device      Boot  Start    End Sectors  Size Id Type
sdcard.img1 *      2048 206847  204800  100M  c W95 FAT32 (LBA)
sdcard.img2      206848 614399  407552  199M 83 Linux

/mnt/sd1:
-rwxr-xr-x 1 root root 4638664 BOOT.bin
-rwxr-xr-x 1 root root     313 boot.scr
-rwxr-xr-x 1 root root    9866 devicetree.dtb
-rwxr-xr-x 1 root root 3965608 uImage
```
| 分割區 | 格式 | 內容 |
|---|---|---|
| p1（100 MB，boot flag） | FAT32 | `BOOT.bin`、`uImage`、`devicetree.dtb`、`boot.scr` |
| p2（199 MB） | ext4 | `rootfs.ext4`（`dd` 寫入），kernel 以 `root=/dev/mmcblk0p2` 掛載 |

Bonus 的 `BOOT.bin` 與基本要求的 `BOOT.BIN` 同名（FAT 不分大小寫），兩套需分開放（建議第二張 SD 卡）。

### Bonus 遇到的問題
| 問題 | 原因 | 解法 |
|---|---|---|
| 裝了 `gcc-arm-linux-gnueabihf` 後，`settings.sh` 出現 `missing ... gcc-multilib` | Ubuntu 上兩者互斥，apt 自動移除了 gcc-multilib | 重裝 `gcc-multilib`，改用 PetaLinux 內附的 Linaro 交叉編譯器 |
| kernel 原始碼被 clone 到 `~/linux-xlnx` | 下載時 `~/bonus` 尚未建立 | `mv ~/linux-xlnx ~/bonus/` |
| Buildroot 設定誤貼到 kernel 終端機，kernel `.config` 多出 `BR2_*` | 多個終端機同時開著 | `sed -i '/^BR2_/d' .config`（kernel 的 olddefconfig 也會自動丟掉）；之後指令改用絕對路徑 |
| USB 讀卡機接不進虛擬機，無法直接分割 SD 卡 | VirtualBox USB 直通不穩定 | 在 Ubuntu 用 loop device 做 `sdcard.img`，經共用資料夾交給 Windows，用 balenaEtcher 燒錄 |
| Buildroot 不能在 source PetaLinux 的終端機執行 | PetaLinux 修改 PATH 等環境變數，Buildroot 會檢查並拒絕 | Buildroot 使用全新的終端機 |
| `zynq_zed_defconfig` 會連 kernel、U-Boot 一起編 | 預設設定 | 關閉 `BR2_LINUX_KERNEL`、`BR2_TARGET_UBOOT`、`BR2_ROOTFS_POST_IMAGE_SCRIPT`，只產生 ext4 |

### 結果
三個元件與 SD 卡映像檔皆已完成（見上方產出與 SD 卡配置）。

<!-- TODO：實機 U-Boot 手動設定開機、kernel 開機訊息、Buildroot 登入（Welcome to Buildroot）截圖 -->

## 參考資料
- UG1144 PetaLinux Tools Documentation Reference Guide (v2018.3)
- Xilinx Wiki：2018.3 Release、How to format SD card for SD boot
