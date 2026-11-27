# 范家豪｜嵌入式人工智慧與底層韌體

我開發嵌入式 Linux 系統與微控制器（MCU）韌體，專注於板級支援套件（BSP）整合與邊緣運算。我為異質多核心平台配置周邊與記憶體，並實作跨核心通訊。例如在 STM32MP1 上，我讓 A7 的 Linux 觸控介面能啟停 M4 的測距工作，並即時顯示距離曲線。

我獨立打造可巡邏避障與 5G 遠端操控的**智慧車**，從元件選型、電源分路與配線，到車載軟體與控制韌體整合。Jetson Orin Nano 的圖形處理器（GPU）在車上執行影像分割。我將推論與網路傳輸拆成獨立行程，以不同執行緒處理雷達與控制通訊，並由 STM32F412 負責油門、轉向及四向測距保護。

在 **BeagleBone AI-64** 上，我用 Hailo-8L 找出人物，再依偵測框裁切影像，交由 TI C71 搭配矩陣乘法加速器（MMA）估測人體姿態，並結合 R5F 取得的荷重資料判斷物品放置與移除。在 **STM32N6** 上，我讓量化的語音與視覺模型共用一顆神經網路處理器（NPU）。另在實例分割專案中，我量測板端推論延遲，並以 50 張影像驗證兩種記憶體配置的輸出逐位元組一致。

<details>
<summary>English overview</summary>

I'm **Fan Chia-Hao**. I develop embedded Linux systems and microcontroller firmware, with a focus on board support package (BSP) integration and edge computing. I assign peripherals and memory to individual cores and implement communication between them. On the STM32MP1, my Linux touchscreen application on the Cortex-A7 starts and stops ranging on the Cortex-M4 and plots the measurements as they arrive.

I independently built a **smart car** for autonomous patrol, obstacle avoidance, and 5G teleoperation. My work spanned component selection, power distribution, wiring, onboard software, and control firmware. A Jetson Orin Nano runs image segmentation on its GPU. I separated inference and network streaming into different processes and used dedicated threads for LiDAR and control communication. The STM32F412 handles throttle, steering, and protection based on four-direction ranging.

On the **BeagleBone AI-64**, I use Hailo-8L person detections to crop images for pose estimation on the TI C71 and its matrix multiplication accelerator (MMA). I combine pose results with load-cell readings from the R5F to identify when an object is placed on or removed from the platform. On the **STM32N6**, I deployed quantized speech and vision models that share one neural processing unit. In a separate instance segmentation project, I measured on-board inference latency and verified byte-identical outputs across two memory configurations on 50 images.

- [STM32N6 Dual-Model Voice Object Finder](https://github.com/fan-gu-hao/stm32n6-voice-object-finder) runs a custom keyword spotter and a continuously running vision model on one shared accelerator. Voice commands select the object to find.
- [beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference) uses Hailo-8L detections to guide pose estimation on TI C71/MMA, then combines the results with load-cell readings from the R5F.
- [STM32MP1 Heterogeneous-Core Ranging and Visualization Platform](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration) connects a Linux touchscreen application on the Cortex-A7 to a time-of-flight sensor managed by Cortex-M4 firmware.
- [STM32N6 instance segmentation](https://github.com/fan-gu-hao/stm32n6-instance-segmentation) runs an INT8 YOLOv8n-seg model on the board. Fixed-input inference averaged 48.61 ms, and two memory configurations produced byte-identical outputs on 50 images.
- [Smart Car — Embedded AI Patrol, Obstacle Avoidance, and Teleoperation](https://github.com/fan-gu-hao/smart-car) uses a Jetson Orin Nano for onboard image segmentation and patrol decisions. The STM32F412 monitors range in four directions and locks the throttle in neutral when it detects an obstacle or a control command times out. I built the vehicle from power distribution and wiring through firmware and remote operation.

</details>

## 實機作品

| 專案與原始碼 | 實作成果 | 展示與驗證 |
| --- | --- | --- |
| [STM32N6 雙模型語音找物系統](https://github.com/fan-gu-hao/stm32n6-voice-object-finder) | 說出物品的英文名稱，就能切換攝影機正在搜尋的目標。自行訓練的語音模型與持續做實例分割的視覺模型，依序使用同一顆神經網路處理器（NPU）。 | [實機影片](https://youtu.be/m7wET9g5u6k) · [語音測試](https://github.com/fan-gu-hao/stm32n6-voice-object-finder/blob/main/docs/results.md) |
| [beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference) | 由 Hailo-8L 找出人物，依人物框裁切影像，交給 C71 與矩陣乘法加速器（MMA）估算姿態。Linux 再結合手腕位置與 R5F 量到的荷重變化，記錄物品放上或移開秤台的事件。 | [系統架構](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference/blob/main/docs/architecture.md) · [實測紀錄](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference/blob/main/docs/validation.md) |
| [STM32MP1 異質核心測距與視覺化平台](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration) | 在 A7 的 Linux 觸控介面啟停測距。M4 讀取飛時測距感測器（VL53L0X），再經跨核心訊息通道（RPMsg）回傳距離，畫面即時繪出曲線。 | [實機影片](https://www.youtube.com/watch?v=KmpvJKtkULM) · [周邊與通訊](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration/blob/main/docs/tof.md) |
| [STM32N6 即時實例分割](https://github.com/fan-gu-hao/stm32n6-instance-segmentation) | 將 YOLOv8n-seg 量化為 8 位元整數（INT8），在板上辨識物件並疊加分割遮罩。固定輸入下，30 次模型推論平均 **48.61 毫秒**。 | [實機照片](https://github.com/fan-gu-hao/stm32n6-instance-segmentation/blob/main/assets/demo/stm32n6-instance-segmentation.jpg) · [效能量測](https://github.com/fan-gu-hao/stm32n6-instance-segmentation/blob/main/docs/a3_performance_20260918/README.md) |
| [智慧車｜嵌入式人工智慧巡邏避障與遠端操控](https://github.com/fan-gu-hao/smart-car) | 從電源分路、配線到整車軟韌體皆獨立完成。Jetson Orin Nano 負責車載邊緣運算，執行影像分割與巡邏決策。STM32F412 讀取四向距離，遇到障礙或命令逾時便將油門鎖在中立位置。 | [實機影片](https://youtu.be/pAVebk_odPo) · [控制架構](https://github.com/fan-gu-hao/smart-car/blob/main/docs/architecture.md) |

## 工程實作與量測

### 板級支援與跨核心通訊

我在 **STM32MP1** 的 Linux 裝置樹（Device Tree）停用 I²C5 節點，將 I²C5 與 PA11、PA12 留給 M4。追查感測器重置後的首次讀取錯誤時，我把讀取型號延後 5 毫秒。板上隨後能辨識感測器，驗收時連續收到 30 筆測距資料。 [板端除錯與測距驗收](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration/blob/main/docs/tof.md) · [接腳控制驅動（pinctrl）的主機端建置紀錄](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration/blob/main/official-baseline/kernel/results/kernel-validation.txt)

我為 **BeagleBone AI-64** 的 C71 保留額外 128 MiB 外部記憶體，並讓韌體的連結配置對應到該保留區。A72 分塊傳圖，C71 核對影格編號、位移與整張影像的校驗碼（CRC32）後才推論。即時整合時，傳圖約 42～57 毫秒，推論請求往返約 7.8～10 毫秒。 [記憶體配置](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference/blob/main/docs/architecture.md) · [分塊傳圖程式](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference/blob/main/firmware/c71/pdk-overrides/ti/drv/ipc/examples/common/src/bb_pose_transport_v2.inc) · [分段量測與整機展示（每秒 9.7～10.1 幀）](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference/blob/main/docs/validation.md)

### 微控制器上的雙模型與記憶體配置

**STM32N6 雙模型語音找物系統**透過直接記憶體存取（DMA）持續收音。我在即時作業系統（FreeRTOS）中，將影像訊號處理、雙模型推論與顯示分給三個任務。語音工作區預留 256 KiB，連結器顯示一般區段占用為 0。核對產碼報告後，我確認模型以絕對位址配置了 17,440 位元組。 [雙模型記憶體配置](https://github.com/fan-gu-hao/stm32n6-voice-object-finder/blob/main/docs/memory-deployment.md) · [保留音訊離線測試（16 段中正確分類 15 段）](https://github.com/fan-gu-hao/stm32n6-voice-object-finder/blob/main/docs/results.md)

在 **STM32N6 即時實例分割**實驗中，我把記憶體池 `npuRAM6` 的可分配容量從 448 KiB 降至 320 KiB。編譯器回報的實體記憶體池總配置用量減少 **5.6%**，兩種配置各量測 30 次，平均推論時間都約 **48.6 毫秒**。縮減配置跑完 50 張影像後，每張的兩個原始輸出都與先前保存的板端基準逐位元組一致。 [記憶體與推論時間對照實驗](https://github.com/fan-gu-hao/stm32n6-instance-segmentation/blob/main/docs/a4_memory_20260918/README.md)

### 多行程影像處理與即時控制

**智慧車**早期可能在切入故障狀態後，仍送出先前取出的油門命令。我讓命令時效與感測狀態的檢查、串列埠寫入共用同一把鎖。故障切換先完成時，下一次寫入就是中立值。若寫入先開始，則在當次寫完後切換狀態。新增的 19 項同步與資源排他軟體測試涵蓋故障切換順序及等鎖期間資料過期的情況。 [命令派送原始碼](https://github.com/fan-gu-hao/smart-car/blob/main/jetson/minitesla_sensors/control.py#L796) · [同步修正與軟體測試紀錄](https://github.com/fan-gu-hao/smart-car/blob/main/archive/release_notes/04_MiniTesla_Phase4_ConcurrencyFix_v1.md)
