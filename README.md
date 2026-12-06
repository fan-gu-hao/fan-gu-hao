# 范家豪｜嵌入式人工智慧與底層韌體

我開發嵌入式 Linux 系統與微控制器（MCU）韌體，專注於板級支援套件（BSP）整合與邊緣運算。我為異質多核心平台配置周邊與記憶體，並實作跨核心通訊。例如在 STM32MP1 上，我讓 A7 的 Linux 觸控介面能啟停 M4 的測距工作，並即時顯示距離曲線。

我用 **STM32N6** 開發了兩套**微控制器級邊緣人工智慧（Edge AI）系統**。在**雙模型語音找物系統**中，我自行設計並訓練語音關鍵字辨識模型，將音訊特徵擷取從 Python 移植到 C，再把語音與視覺模型量化為 8 位元整數（INT8）。我為兩個模型分配各自的記憶體工作區，讓它們在即時作業系統（FreeRTOS）中依序使用同一顆神經網路加速器（NPU）。說出「cup」即可指定搜尋杯子，攝影機持續辨識，找到時便在螢幕上標出目標。

在另一個 **STM32N6 即時實例分割**專案中，我調整 80 類物件分割模型（YOLOv8n-seg）的匯出設定，將量化模型與韌體燒錄到外部快閃記憶體，讓開發板上電後即可獨立辨識物件。我以硬體雙緩衝讓相機在推論期間擷取下一張影像，並只重繪需要更新的物件框與遮罩區域。另一次記憶體配置實驗中，我縮減加速器的記憶體池，並用 50 張影像驗證兩種配置的板端輸出逐位元組一致。

我獨立打造可巡邏避障與 5G 遠端操控的**智慧車**，從元件選型、電源分路與配線，到車載軟體與控制韌體整合。Jetson Orin Nano 的圖形處理器（GPU）在車上執行影像分割。我將推論與網路傳輸拆成獨立行程，以不同執行緒處理雷達與控制通訊，並由 STM32F412 負責油門、轉向及四向測距保護。

在 **BeagleBone AI-64** 上，我整合外接的 Hailo-8L 與板載的 TI 矩陣乘法加速器（MMA），讓兩個模型在板端接續推論，完成**雙人工智慧（AI）加速器協作的邊緣運算**。Hailo-8L 先從整張影像偵測人物與物品，A72 依人物框裁切影像，再交給 C71 搭配 MMA 估測人體姿態。系統利用秤重變化判斷物品何時被移走，再由手腕位置判斷當時是否有人伸手靠近秤台。

<details>
<summary>English overview</summary>

I'm **Fan Chia-Hao**. I develop embedded Linux systems and microcontroller firmware, with a focus on board support package (BSP) integration and edge computing. I assign peripherals and memory to individual cores and implement communication between them. On the STM32MP1, my Linux touchscreen application on the Cortex-A7 starts and stops ranging on the Cortex-M4 and plots the measurements as they arrive.

I built two **microcontroller-level edge AI systems on the STM32N6**. For the voice object finder, I designed and trained a keyword spotting model, ported audio feature extraction from Python to C, and quantized the speech and vision models to 8-bit integers (INT8). I gave each model its own workspace and scheduled them under FreeRTOS to share one on-chip neural processing unit (NPU) in sequence. Saying “cup” selects the search target while vision continues running. The display highlights the cup when the system finds it.

In a separate **STM32N6 instance segmentation** project, I revised the export settings for the 80-class YOLOv8n-seg model and programmed the quantized model and firmware into external flash so the board could boot and run segmentation on its own. I used hardware double buffering to capture the next image during inference and limited redraws to the regions where boxes and masks needed updating. In a separate memory experiment, I reduced an accelerator memory pool and verified that both configurations produced byte-identical on-board outputs for all 50 test images.

I independently built a **smart car** for autonomous patrol, obstacle avoidance, and 5G teleoperation. My work spanned component selection, power distribution, wiring, onboard software, and control firmware. A Jetson Orin Nano runs image segmentation on its GPU. I separated inference and network streaming into different processes and used dedicated threads for LiDAR and control communication. The STM32F412 handles throttle, steering, and protection based on four-direction ranging.

On the **BeagleBone AI-64**, I integrated two AI accelerators for edge inference. The external Hailo-8L detects people and objects in the full image. The A72 crops the image around the selected person for pose estimation on the C71 DSP using TI’s on-chip matrix multiplication accelerator (MMA). Load-cell readings from the R5F indicate when an object is placed or removed. Wrist positions show whether a hand was near the platform at the time.

- [STM32N6 Dual-Model Voice Object Finder](https://github.com/fan-gu-hao/stm32n6-voice-object-finder) runs a custom keyword spotter and a continuously running vision model on one shared accelerator. Saying “cup,” “bottle,” or “phone” selects the search target.
- [beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference) uses Hailo-8L detections to guide pose estimation on TI C71/MMA, then uses wrist positions to add context to placements and removals detected by the load cell. [Hardware demo](https://youtu.be/t1ruN_BUJVg)
- [STM32MP1 Heterogeneous-Core Ranging and Visualization Platform](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration) connects a Linux touchscreen application on the Cortex-A7 to a time-of-flight sensor managed by Cortex-M4 firmware.
- [STM32N6 instance segmentation](https://github.com/fan-gu-hao/stm32n6-instance-segmentation) runs an INT8 YOLOv8n-seg model on the board. On the same board and input image, mean inference time fell from 48.84 to 31.52 ms. In a separate 30.1-minute run, bounding boxes and masks updated 26.0 times per second on average. [Measurements](https://github.com/fan-gu-hao/stm32n6-instance-segmentation/blob/main/docs/performance-update/README.md)
- [Smart Car — Embedded AI Patrol, Obstacle Avoidance, and Teleoperation](https://github.com/fan-gu-hao/smart-car) uses a Jetson Orin Nano for onboard image segmentation and patrol decisions. I retrained YOLOv8s-seg with a vacant-parking-space class and deployed the 81-class model on the vehicle. The STM32F412 monitors range in four directions and locks the throttle in neutral when it detects an obstacle or a control command times out. I built the vehicle from power distribution and wiring through firmware and remote operation.

</details>

## 實機作品

| 專案與原始碼 | 實作成果 | 展示與驗證 |
| --- | --- | --- |
| [STM32N6 雙模型語音找物系統](https://github.com/fan-gu-hao/stm32n6-voice-object-finder) | 說出杯子（cup）、水瓶（bottle）或手機（phone）的英文名稱，就能切換攝影機搜尋的目標。自行訓練的語音模型與持續做實例分割的視覺模型，依序使用同一顆神經網路處理器（NPU）。 | [實機影片](https://youtu.be/m7wET9g5u6k) · [語音測試](https://github.com/fan-gu-hao/stm32n6-voice-object-finder/blob/main/docs/results.md) |
| [beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference) | Hailo-8L 找出人物後，C71 與矩陣乘法加速器（MMA）根據裁切的人物影像估算姿態。R5F 回傳荷重資料，Linux 據此記錄物品放置與移除的時間，並以手腕位置判斷當時是否有人伸手靠近秤台。 | [實機影片](https://youtu.be/t1ruN_BUJVg) · [實測紀錄](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference/blob/main/docs/validation.md) |
| [STM32MP1 異質核心測距與視覺化平台](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration) | 在 A7 的 Linux 觸控介面啟停測距。M4 讀取飛時測距感測器（VL53L0X），再經跨核心訊息通道（RPMsg）回傳距離，畫面即時繪出曲線。 | [實機影片](https://www.youtube.com/watch?v=KmpvJKtkULM) · [周邊與通訊](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration/blob/main/docs/tof.md) |
| [STM32N6 即時實例分割](https://github.com/fan-gu-hao/stm32n6-instance-segmentation) | 將 YOLOv8n-seg 量化為 8 位元整數（INT8），在板上辨識物件並疊加分割遮罩。展示版對同一張影像推論 30 次，平均 **31.52 毫秒**。另一次 30.1 分鐘連續測試中，物件框與遮罩平均每秒更新 **26.0 次**。 | [實機照片](https://github.com/fan-gu-hao/stm32n6-instance-segmentation/blob/main/assets/demo/stm32n6-instance-segmentation.jpg) · [展示版效能量測](https://github.com/fan-gu-hao/stm32n6-instance-segmentation/blob/main/docs/performance-update/README.md) |
| [智慧車｜嵌入式人工智慧巡邏避障與遠端操控](https://github.com/fan-gu-hao/smart-car) | 從電源分路、配線到整車軟韌體皆獨立完成。我加入空車位影像重新訓練實例分割模型（YOLOv8s-seg），把 81 類模型部署到 Jetson Orin Nano。車上同步執行影像辨識與巡邏避障。STM32F412 讀取四向距離，遇到障礙或命令逾時便將油門鎖在中立位置。 | [實機影片](https://youtu.be/pAVebk_odPo) · [模型訓練與部署](https://github.com/fan-gu-hao/smart-car/blob/main/docs/model-training.md) · [控制架構](https://github.com/fan-gu-hao/smart-car/blob/main/docs/architecture.md) |

## 工程實作與量測

### 板級支援與跨核心通訊

我在 **STM32MP1** 的 Linux 裝置樹（Device Tree）停用 I²C5 節點，將 I²C5 與 PA11、PA12 留給 M4。追查感測器重置後的首次讀取錯誤時，我把讀取型號延後 5 毫秒。板上隨後能辨識感測器，驗收時連續收到 30 筆測距資料。 [板端除錯與測距驗收](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration/blob/main/docs/tof.md) · [接腳控制驅動（pinctrl）的主機端建置紀錄](https://github.com/fan-gu-hao/stm32mp1-a7-m4-system-integration/blob/main/official-baseline/kernel/results/kernel-validation.txt)

我在 **BeagleBone AI-64** 的 Linux 裝置樹中為 C71 額外保留 128 MiB 外部記憶體，並修改韌體連結腳本，讓 C71 韌體使用這塊保留區。為了串接兩個加速器，A72 依 Hailo-8L 的偵測框裁切人物影像，再透過跨核心訊息通道（RPMsg）分塊傳給 C71。C71 逐塊核對影格編號與寫入位置，收齊後再用校驗碼（CRC32）核對整張影像。接著，C71 搭配板載的矩陣乘法加速器（MMA）執行姿態模型，從輸出熱圖解出 17 個人體關節點，由 A72 將座標還原到原始影格。 [韌體連結腳本](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference/blob/main/firmware/c71/pdk-overrides/ti/drv/ipc/examples/common/j721e/linker_c7x_c7x_1_sysbios.lds) · [分塊傳圖程式](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference/blob/main/firmware/c71/pdk-overrides/ti/drv/ipc/examples/common/src/bb_pose_transport_v2.inc) · [跨核心架構與座標轉換](https://github.com/fan-gu-hao/beaglebone-ai64-hailo8l-heterogeneous-multicore-dual-npu-dual-model-collaborative-inference/blob/main/docs/architecture.md)

### 微控制器上的雙模型與記憶體配置

**STM32N6 雙模型語音找物系統**透過直接記憶體存取（DMA）持續收音。我在即時作業系統（FreeRTOS）中，將影像訊號處理、雙模型推論與顯示分給三個任務。語音工作區預留 256 KiB，連結器顯示一般區段占用為 0。核對產碼報告後，我確認模型以絕對位址配置了 17,440 位元組。 [雙模型記憶體配置](https://github.com/fan-gu-hao/stm32n6-voice-object-finder/blob/main/docs/memory-deployment.md) · [保留音訊離線測試（16 段中正確分類 15 段）](https://github.com/fan-gu-hao/stm32n6-voice-object-finder/blob/main/docs/results.md)

在 **STM32N6 即時實例分割**的早期記憶體對照實驗中，我把記憶體池 `npuRAM6` 的可分配容量從 448 KiB 降至 320 KiB。編譯器回報的實體記憶體池總配置用量減少 **5.6%**。縮減配置跑完 50 張影像後，每張的兩個原始輸出都與先前保存的板端基準逐位元組一致。 [記憶體與推論時間對照實驗](https://github.com/fan-gu-hao/stm32n6-instance-segmentation/blob/main/docs/a4_memory_20260918/README.md)

後續展示版沿用原始模型權重，透過匯出設定減少運算圖中的乘法節點。用同一塊板、同一張影像各推論 30 次，平均時間從 **48.84 毫秒降至 31.52 毫秒**。韌體以硬體雙緩衝在推論期間擷取下一張影像，並只重繪需要更新的疊圖區域。 [同板模型對照與長時間量測](https://github.com/fan-gu-hao/stm32n6-instance-segmentation/blob/main/docs/performance-update/README.md)

### 多行程影像處理與即時控制

**智慧車**早期可能在切入故障狀態後，仍送出先前取出的油門命令。我讓命令時效與感測狀態的檢查、串列埠寫入共用同一把鎖。故障切換先完成時，下一次寫入就是中立值。若寫入先開始，則在當次寫完後切換狀態。新增的 19 項同步與資源排他軟體測試涵蓋故障切換順序及等鎖期間資料過期的情況。 [命令派送原始碼](https://github.com/fan-gu-hao/smart-car/blob/main/jetson/minitesla_sensors/control.py#L796) · [同步修正與軟體測試紀錄](https://github.com/fan-gu-hao/smart-car/blob/main/archive/release_notes/04_MiniTesla_Phase4_ConcurrencyFix_v1.md)
