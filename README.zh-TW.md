# RH850 CAN FD Device Boot

[繁體中文](README.zh-TW.md) | [English](README.md)

R7F701684（RH850／F1KM-S1、1 MiB Code Flash）的 Boot 韌體，配對 `Sample_Project_RH850_S1_Boot_loader_CAN_FD_app`。

## 板級與記憶體配置

| 項目 | 設定 |
| --- | --- |
| Clock | X1 16 MHz、CPU 120 MHz、CAN communication clock 40 MHz |
| EVM CAN | CAN1 P10_7／P10_6、CAN4 P0_10／P0_9，500 kbit/s nominal、2 Mbit/s data、BRS |
| CAN IDs | Standard control 700／701，64-byte blocks 使用 raw 720、FD64 |
| Boot／App | Boot 00000..0FFFF，App 10000..FFFFF |
| Metadata | App＋100h、256 bytes（core 128、reserved 128 FF） |
| App EBASE／INTBP | 10200／10400，512 個一般 interrupt entries |
| Flash | App erase 32 KiB，program 256-byte aligned pages |
| RX／tick | FIFO1／4 共用 EIINT23，各 port 16-slot queues（15 usable），OSTM0 EIINT84、1 ms |
| 診斷 UART | UART0 TX P0_2、115200，選用 logic-level output |

## EVM ports 與 buffer 配置

- EVM target 為 R7F701684（100 pins、1 MiB Code Flash），X1=16 MHz。預設啟用 MCU CAN1 與 CAN4。
- 在 `can_port_config.h` 將各 ENABLE_PORT_CAN0..5 flag 設為 0 或 1，至少一個須為 1。每個工程擁有本地 `can_port_config.h`。
- 同時安裝的 Boot／App 須使用相容 port 與 communication settings。

| MCU port | TX／RX routing | EVM connector |
| --- | --- | --- |
| CAN1 | P10_7 Alt4／P10_6 Alt4 | Board CAN0、CN6 |
| CAN4 | P0_10 Alt5／P0_9 Alt5 | Board CAN1、CN8 |

- Board connector 標籤不等於 MCU channel 編號。
- BLDC V2：S7_6／5 ON，S7_4／2 ON，S7_3／1 OFF。
- ASK V3：J20 1-2／3-4 對應 CAN1，5-6／7-8 對應 CAN4。
- 終端電阻依 board manual 的 S4 設定。獨立 buses 維持 S4_3／4 OFF。
- 一次只將受測 bus 接到 host，再對另一 bus 重複測試。Tool bridge-port selector 選的是 Host port，不是 Device port。

- 每個啟用 MCU channel 擁有 RX FIFO[channel] 與 16-slot RAM queue（15 usable），counter 獨立，reply 送回來源 channel。
- TX 使用各 channel 的 buffer0，status index 為 channel*32。不使用 RX Message Buffers 或 common TX／RX FIFOs。
- FD RX allocation 含硬體 message headers，每 port 1216 bytes。預設兩 ports 為 2432 bytes，全部六 ports 為 7296 bytes，未超過 21504-byte 共用 RX／FIFO budget（hardware manual 24.10.1.5）。Classical 每 port 使用 320 bytes。
- CPU RAM queues 與 CAN message RAM 分開。停用 ports 不配置 queues 或 active filters。
- CAN0／2／3／5 需要板級 routing 及相容的外部 transceivers。

- [BLDC V2 手冊](https://www.renesas.com/en/document/mat/rh850f1km-s1-bldc-starter-kit-v2-users-manual)
- [ASK V3 手冊](https://www.renesas.com/en/document/mat/rh850f1km-s1-starter-kit-v3-user-manual-hardware)

## 來源碼職責

| 來源碼 | 用途 |
| --- | --- |
| `image_metadata_config.h` | 中立 format、MCU／Flash 契約、IRQ ABI、Boot identity |
| `hal/image/image_metadata.c/.h` | 獨立可攜式 C90 metadata validation |
| `hal/image/image_metadata_profile.c` | Expected profile 與 compiled App manifest |
| `can_boot_config.h` | CAN protocol、IDs、mode／rate masks |
| `boot_app_handoff.h` | RAM cookie、AA／55 owner、ENTER／update requests |
| `hal/image/device_image.c/.h` | Image CRC、entry／EBASE／512-vector bounds 與 INFO |
| `hal/isp/boot_engine.c/.h` | Staging、version policy、blocks、replay、ABORT／END／VERIFY |
| `hal/flash/device_flash.c`、`hal/flash/flash_geometry.c` | FCL 與嚴格 App-only geometry |
| `hal/device/device_read.c`、`hal/device/device_cpu.asm` | RAM-only unknown-Flash read 與 CPU handoff |
| `hal/can/device_can.c` | Device protocol wrapper，回覆收到 request 的 bus |
| `hal/can/rh850_can_ports.c/.h`、`can_port_config.h` | ISP compatibility API、port selection、source routing 與 completed-reply gate |
| `hal/can/can_service.c/.h`、`rs_canfd*` | 共用 v4 frame queues、TX events、有界 RX service 與 validated register driver |
| `hal/can/can_config.c`、`hal/can/can_board.c` | Exact ISP filters 與 R7F701684 EVM clock／pin／INTC adapter |
| `tools/device_build.ps1` | C-header generation、CS+ preparation、actual-MOT／map guards 與封裝 |

- 一個 bus 以 RESET0A 取得 metadata staging 所有權。其他 buses 可 discovery／讀 INFO，但不能改變該 session 或提供 raw blocks。
- START 前閒置 30 秒會釋放 staging RAM。START 後所有權持續到 owner ABORT 或 reset，不允許並行 Flash 更新或自動接管。

### CAN service 與 protocol 職責

`hal/can` 的 service 與 register-driver sources 與 standalone MultiCHv4 core 相同。Board／configuration adapters 保留此 EVM 的 R7F701684／16 MHz、CAN1＋CAN4 設定及 exact control／raw-data filters，不使用 standalone demo console、accept-all rules、startup 或 vectors。

- `CanPorts_Read()` 先處理 foreground TX／status，再以 round-robin 讀取完整 RAM frames。僅 EIINT23 drain hardware RX FIFOs，reply 使用 frame 的來源 channel。
- `CanPorts_Send()` 等待相符 `CAN_TX_DONE` event，queue admission 不能觸發 END／ENTER reset。
- TX timeout 要求一次 abort 並等待確認。TX 未確認時鎖住該 bus 的 TX fault，不自動 recovery 或 protocol replay，其他 buses 保持獨立。

- v4 foreground APIs 提供自訂 App 的 channel stop／recover 與 tag cancellation，不是新的 Tool／wire commands。
- 僅在 protocol transaction 結束並保存 diagnostics 後使用。這些 API 不釋放 Boot update owner，也不跳過 Flash／metadata／CRC／version 規則。
- Hardware error flags 保持可讀，status queries 與 CLEAR_STATS 不會清除。

- START 在任何 erase 前驗證 sealed metadata 與 installed-App version floor。各 32 KiB region 的第一個 accepted CAN block 才觸發 erase。
- 四個 64-byte blocks 組成一個 256-byte Flash page。ACK 代表 session acceptance，未填滿 page 仍留在 RAM。重播最後一個 block 不會再寫 Flash。
- END 在 reset 前要求完整 image CRC 與 vector 契約通過。Flash execution chain 在 FCL RAM 執行，interrupts 保持 masked。

- 存在有效 App 且經 ENTER 進入時，僅在 accepted START 前允許 30 秒 CAN inactivity，之後可 launch。無效 App 留在 Boot。
- ABORT 不還原已擦除資料。有效 installed App 啟用 version control 時，一般更新才限制同版／新版。
- FORCE_START 只對該次 transaction 跳過版本排序。

## 硬體要求與指南

- Linked-image guards 檢查 metadata、vectors 與 RAM bounds。
- 硬體設定取決於所選 board、transceiver 與 bus timing。
- Software models 不代表 Flash／ECC、reset、launch 或中斷更新的故障覆蓋，須針對部署設定執行實板 qualification。

- [工程與操作指南](https://released.github.io/slide_boot_loader_for_RL78/#rh850-can-device)
- [Tool 操作](https://released.github.io/slide_simple_renesas_isp_tool/#tool-operation)
- [Hardware manual](https://www.renesas.com/en/document/mah/rh850f1km-rh850f1kh-users-manual-hardware)
- [Flash hardware interface](https://www.renesas.com/en/document/mah/rh850f1k-users-manual-flash-hardware-interface)

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## 診斷文字輸出

工程本地 `retarget_config.h` 在編譯時選擇 formatter：

```c
#define TINY_PRINTF_FULL 1 /* 1: Full C99-format mode; 0: Current mode. */
```

- Mode 變更後須 Rebuild。Full 為預設，支援 C99 integer、string／character、pointer、`f/F/e/E/g/G/a/A`、`n`、`hh/h/l/ll/j/z/t/L`、flags、numeric／dynamic width 與 precision。
- Current 保留既有 format subset、finite rounding 與 attempted-character counts。
- 兩者均保留 streamed precision 與工程有界的 UART0 等待，ISP data 使用獨立介面。

```c
#include "retarget.h"
/* Foreground, after UART0 initialization. Use types matching each format. */
tiny_printf("counter=%lu status=0x%08lX\r\n", counter, status);
tiny_printf("voltage=%*.*f size=%zu\r\n", 12, 3, voltage, size);
```

- Full 使用固定 C locale 與 nearest／ties-to-even rounding。精確十進位轉換不呼叫 vendor `printf`。
- Double／long-double precision 依所選 CC-RH `-Xdbl_size` 設定，兩種類型須相同。多印小數位不會增加 floating-point precision。
- `%lc`／`%ls` 接受 C-locale ASCII wide characters，無法表示的字元回傳負值。一般 `%s` 複製 encoded bytes。
- `%p` 使用 hexadecimal `0x...`，null 為 `0x0`。C standard 將 pointer notation 定義為 implementation-defined。

- Full 回傳 UART 接受的字元數，format／count／encoding error 或 UART timeout 則回傳負值。這不代表 receiver／wire acknowledgement。
- `SendChar()` 在既有等待上限內回傳接受的 unsigned byte 或 -1。Current mode 忽略 hook error，保留 attempted-output count。
- Formatting 在 foreground 執行，不在 ISR 或 Flash P／E 路徑執行。

Format 範例與 mode table 見 [RH850 Log 指南](https://released.github.io/slide_boot_loader_for_RH850/app-development.html#rh850-runtime-log)。

## 角色與啟動流程

- 角色：Boot。
- [RH850／CAN FD Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RH850/architecture.html#boot-flow-rh850-can-fd)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
