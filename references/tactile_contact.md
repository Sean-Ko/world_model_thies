# 觸覺、力覺與接觸操作

## 優先閱讀

| 工作 | 可以直接借用的概念 | 目前限制 |
|---|---|---|
| [LingBot-Touch](https://arxiv.org/abs/2611.12806) | 將壓阻、磁性、視觸覺統一成可插入 policy 的 tactile tokens | 目前公開 frozen encoder／推論與權重；未公開完整預訓練流程 |
| [MDF++](https://arxiv.org/abs/2611.09293) | 視覺與觸覺共同學 world-action representation | 需核對實作與資料是否足以重現 |
| [Dream-Tac](https://arxiv.org/abs/2606.08737) | 從未來視覺／動作預測觸覺後果 | 感測器型態與 TSF-85 不一定相同 |
| [Which Physical Tactile Cues Matter](https://arxiv.org/abs/2611.06673) | 選擇壓力、空間梯度、滑移與接觸事件 | 需要自己做 TSF-85 對應消融 |
| [TactileLab](https://arxiv.org/abs/2611.07881) | 觸覺模擬與合成資料 | 官方程式仍標示 Coming soon |
| [Imagine2touch](https://arxiv.org/abs/2405.01192) | 用影像預測觸覺，適合單相機設定 | 較早期方法，需換成現代 backbone |
| [ReflexArc](https://arxiv.org/abs/2611.04424) | 低延遲接觸反射 | 高階任務規劃仍要另外處理 |

## LingBot-Touch 對 TSF-85 的直接用途

- 官方介面原生支援 piezoresistive 訊號，與 TSF-85 的薄膜壓阻資料型態最接近。
- 需先建立每個 taxel 的空間座標、有效量測範圍、零點／滿量程校正與時間重採樣，再輸入 encoder。
- 官方建議保留 token 的時間、手指與空間地址，以 cross-attention 查詢；不建議直接做 mean/max pooling。
- 最小驗證：固定 encoder，比較「原始 TSF-85 小型 CNN」與「LingBot-Touch tokens」接到同一 ACT／GAWM-like decoder。
- 權重與 inference code 可用，但新感測器適配仍需自建 TSF-85 data interface；不能視為即插即用。

## 2026-11-14 新增

- [Direct-Ink-Writing of Soft Thin Film Force-Sensitive Resistors](https://arxiv.org/abs/2611.16250)：比較 1／2／4／6 層 Velostat 與印刷碳薄膜感測元件。量測顯示 force–voltage 關係高度非線性、低力區最敏感，面積式遲滯約 3.90%–7.47%，5 分鐘漂移約 1.9%–7.3%；多層不一定單調改善。對 TSF-85 的直接用途是校正時採分段或非線性曲線，另外記錄 loading／unloading 方向、時間漂移與循環老化，並在模擬／訓練中 randomize gain、offset、hysteresis 與 drift，而不是只做一次線性換算。

## 2026-11-17 新增

- [TouchTwin](https://arxiv.org/abs/2611.17619)（[專案頁](https://touchtwin.github.io/)）：用頭戴與腕部 RGB-D、880-taxel 觸覺手套，把人類示範重建成 MuJoCo 接觸，再擾動抓法、速度、力、質量與摩擦生成帶接觸／力標籤的資料。觸覺 grounding 讓模擬握力由單純姿態模仿的 0.31 倍改善到實測的 0.99 倍，接觸漏檢由 32% 降到 13%。對 TSF-85 的價值是建立「實測壓力校正模擬接觸，再做參數擴增」的資料管線；目前未核實到官方程式或資料下載，而且論文實驗仍以模擬手部與 mug task 為主，不能直接視為雙 UR 實機結果。

## 2026-11-18 新增

- [WiTac](https://arxiv.org/abs/2611.21057)（[專案頁](https://wrist-informed-tactile-representations.github.io/)）：不是把腕部影像與觸覺各自編碼後才交給 policy，而是先讓 tactile history tokens 查詢兩個腕部相機的 DINOv3 patch features，再把形成的 contact tokens 注入 action expert。DINOv3 保持凍結，融合層以接觸重建、遮蔽腕部特徵恢復及 action-conditioned future wrench change 預訓練。這是目前最直接的「DINOv3＋腕部相機＋觸覺」架構參考；移植 TSF-85 時需把十指 token 改成左右夾爪的壓力區塊／接觸中心／滑移 token。目前未見公開模型、訓練碼或資料下載。
- [TaF-Foundation](https://arxiv.org/abs/2611.20718)（[專案頁](https://mrjiangjm.github.io/TaF-Foundation/)）：以同步 6D force/torque 作共同物理標準，把 24 種、四類觸覺感測器映射到共享表徵；感測器之間不需要直接成對，只要各自和同一 wrench 空間配對。對 TSF-85 最有價值的是以少量「薄膜壓力矩陣＋腕部 F/T」資料適配 sensor-specific adapter，再把 tactile tokens 接 ACT／GAWM-like decoder。資料頁明確標示要等論文錄取才公開，目前不能直接重跑。

## TSF-85 建議資料格式

每一控制週期至少記錄：

- timestamp、左／右臂 joint position、joint velocity、commanded action
- 左／右腕 F/T（若有）
- TSF-85 原始矩陣、校正後壓力、接觸面積、壓力中心
- 壓力時間微分、空間梯度、滑移候選事件
- 外部／腕部 RGB frame 的 timestamp
- 接觸階段標籤：接近、初觸、壓折、保持、滑移、離開
- 紙箱結果：折線偏差、永久形變、回彈量、破損與成功／失敗

## 最小融合版本

1. 將 TSF-85 矩陣以小型 CNN 或 patch encoder 轉成 4–16 個 tactile tokens。
2. 與 DINOv3 visual tokens、proprioception tokens 在 action decoder 前融合。
3. 先做兩個輔助目標：下一時刻壓力／滑移事件、接觸階段。
4. 安全控制獨立保留硬門檻：最大壓力、最大腕力矩、滑移後退與急停。
5. 完成後再比較 early fusion、late fusion、cross-attention，不要一開始就做大型多模態模型。

完整清單見 [總索引](master_index.md)。


## 2026-11-20 新增

- [CoRA-VTLA](https://arxiv.org/abs/2611.23963)（[專案頁](https://cora-vtla.github.io/)）：不用只看單幀觸覺，而是以可查詢的 action–response memory 取回最近接觸反應，再用接觸投影監督視覺注意力集中到指尖／接觸區。移植 TSF-85 時可保存最近 0.8 秒左右的「動作、壓力變化、接觸中心、滑移事件」，並將壓力中心投影到腕部或外部影像 patch；要自行完成相機—感測器標定。官方目前僅有論文與專案頁，未見程式。
- [3DTouch](https://arxiv.org/abs/2611.23961)：將 RGB-D 點雲、五指 taxel 的三維位置與力向量全部轉到 robot base frame，再顯式建立手—物與物—物幾何關係。它直接在 UR7e＋XHand 的五項真實接觸任務驗證，與目前 UR 平台最接近。若改用 TSF-85，可把每個壓力 cell 的位置與法向力標定到夾爪座標，再轉入 UR base frame；需要 RGB-D、手眼標定、TSF-85 幾何／力值校正與物件姿態估計。尚未見官方程式或資料。

## 2026-11-21 新增

- [TacInno](https://arxiv.org/abs/2611.26405)（[程式](https://github.com/LisavilaLee/TacInno)、[專案頁](https://tacinno.github.io/)）：將未來觸覺變化扣除視覺與已執行動作可預測的部分，把剩下的滑移、卡住等「tactile innovation」離散化成只在訓練期使用的輔助目標。官方已公開 UniVTAC／Isaac Sim 評估、100 demonstrations／task、資料轉換、tokenizer 與 policy 訓練、checkpoints 及 Franka 實機介面；移植 TSF-85 需把 Xense indentation／marker features 換成壓力矩陣、接觸中心、梯度與滑移候選。
- [TipDex-VTLA](https://arxiv.org/abs/2611.25683)：VASE 估計照明擾動下的視覺可靠度，TACE 比較預測與實測觸覺，只在需要時對尚未執行的 action 做有界修正。適合紙箱遮擋、反光、箱板突然滑移或卡住時的低風險 action refinement；論文稱程式與資料將公開，目前不能直接重跑。

## 2026-11-25 新增

- [Tacinf](https://arxiv.org/abs/2611.29240)（[專案頁](https://tacinf.github.io/)）：把 Isaac Lab＋Taxim/FOTS 觸覺模擬、VTLA、Tacumi 手持採集與 Taco sim-to-real 評估連成共同資料契約。校正、資料、USD、訓練碼與多組權重分散但可下載；Tabero 統一倉庫／benchmark 頁仍有 Coming soon。TSF-85 移植重點是替換 Xense tactile adapter，保留 host-time 同步、壓力／力標籤、混合真實與模擬資料的管線。
- [Force2Act](https://arxiv.org/abs/2611.29208)（[程式](https://github.com/MAGICLAB-NUS/Force2Act)、[模型](https://huggingface.co/NUSMAGIC/Force2Act-Sim)、[資料](https://huggingface.co/datasets/NUSMAGIC/Force2Act-Bench-Data)）：全域 flow policy 每個 action chunk 同時規劃姿態與相對 interaction force，再由七種 force experts 每控制週期調節接觸。官方已公開 Genesis benchmark、LeRobot demonstrations、設定、訓練、推論與模型；移植雙 UR 時可用腕部 F/T 作閉迴路、TSF-85 作局部壓力／滑移門檻，但需重做 UR hybrid force controller。

## 2026-11-26 新增

- [ViTacLab](https://arxiv.org/abs/2611.32476)（[程式](https://github.com/youlj109/ViTacLab)、[專案頁](https://youlj109.github.io/ViTacLab/)）：在 Isaac Sim 5.1／Isaac Lab 2.3.2 中，以 PhysX contact solver 為物理錨點，同時輸出稀疏接觸力格、密集力陣列與觸覺影像，並顯式處理法向剛度與切向 stick–slip。官方已公開模擬、校正、資料採集、downstream policy 與部分資產，但完整 paper tasks、shared-codebook VQ-VAE 預訓練與 checkpoints 不齊。TSF-85 最適合對應 dense force array；需重新量測 cell 幾何、靈敏度、遲滯與滑移標籤，不能直接套 Xense 校正。

## 2026-11-27 新增

- [CoTacWAM](https://arxiv.org/abs/2611.34117)：將腕部影像與觸覺對齊到共同的接觸語意，同時保留各模態獨有證據，並在獨立失敗偵測後用於重試修正。TSF-85 可作 touch branch，腕部影像作 local geometry，外部相機作全局上下文；應做正常、遮住腕部影像、觸覺缺訊號三種消融。目前未見官方程式、資料或權重。
- [M²AdaptVLA](https://arxiv.org/abs/2611.34560)（[專案頁](https://tlf-tlf.github.io/M2AdaptVLAPage/)）：以 visual TTT bank 保存長期線索，以 context gate 控制 action expert 何時依賴左右腕 wrench history，並用實測 wrench prediction error 在線更新前四層 LoRA。實驗使用兩臺雙臂平台、前視＋雙腕相機、雙腕 6D wrench、5,953 demonstrations；TSF-85 可作局部接觸補充，但不能直接取代 6D wrench。未見程式、資料或 checkpoints。

## 2026-12-10：新增 3 篇接觸學習／部署評估論文

核對日期：2026-12-10。三篇均列入 arXiv 2026-12-09 cs.RO 公告；v1 提交為 2026-12-08 UTC（臺北為 12-09），不是 12-10 才發表。均未在既有 master／CSV 收錄。研究用途為移植建議，不表示作者已驗證雙臂紙箱折疊。

### 108｜TouchAtlas／TouchCompass：Touch in the Loop

- 原始來源：[論文](https://arxiv.org/abs/2612.13532)、[全文附錄](https://arxiv.org/html/2612.13532v1)、[專案](https://bl9cksheep.github.io/touch-in-the-loop/)、[程式](https://github.com/bl9cksheep/touch-in-the-loop-code)、[資料](https://huggingface.co/datasets/bl9cksheep/TouchAtlas)、[模型](https://huggingface.co/bl9cksheep/TouchCompass)。v1：2026-12-08 17:13:06 UTC／12-09 01:13 臺北。
- 新意：慢 WAM 預測未來視覺、觸覺與動作；快 CRAC 修正正在執行的動作；中速 SIM 將即時接觸與修正結果送入正在生成的下一個 action chunk，而非只在 chunk 開始前讀一次觸覺。
- 公開狀態：部分公開／模型程式僅公告。已核實 GitHub 完整樹僅 README；無可執行訓練或推論。HF 模型卡明說權重尚未上傳。TouchAtlas 需人工核准後取得 ModelScope 下載連結；HF 目前非完整資料鏡像，32,081 是論文規模，實際發布數應依 manifest，本次未下載核實。
- 硬體與資料：作者使用兩套各自相同的單臂 xArm 7 平台，不是雙臂實驗；每套有 Robotiq 2F-85、雙指 Xense G1-WS、腕部 D435i 與外部 D405（僅用 RGB），影像／觸覺 30 Hz，robot state／腕 F/T 120 Hz。不是 DINOv3 架構，亦非 TSF-85 原生支援。
- 研究用途：雙 xArm／雙 UR 折箱可將滑移、卡住、過壓的即時修正同步餵給下一個 action chunk，避免下一段又回到舊接觸狀態。先以 DINOv3＋ACT 基線及 TSF-85 歷史特徵實作有界 residual，再考慮下一段生成調制；TSF-85 必須另訓 tactile encoder、處理遲滯／標定與時間對齊，不能直接套用影像觸覺權重。
- 深讀：最高優先，先看圖 2／4／5 與附錄 A.1 的同步方式；不必先讀所有公式。重現仍缺模型與程式。

### 109｜CIVI：Contact-Informed Visuomotor Interface

- 原始來源：[論文](https://arxiv.org/abs/2612.13510)、[全文](https://arxiv.org/html/2612.13510v1)。v1：2026-12-08 17:02:33 UTC／12-09 01:02 臺北。
- 新意：先用 action supervision 學會視覺與 wrench 融合，再把接觸資訊蒸餾成 RGB 的 image residual；下游政策保留原本架構與 action objective，但仍要訓練或微調，並非把影像疊色就可直接用。
- 公開狀態：論文公開；未從官方論文核實到程式、資料或 checkpoints 下載。
- 硬體與資料：需 RGB、同步 force/torque history、contact switch 及示範 action；實機 xArm 三任務各 45 demonstrations，使用 NEXT 推估外部關節力矩的早期實作。模擬比較含 DINO DP，但未證明是 DINOv3。
- 研究用途：紙箱外觀相同但接觸負載不同時，可比較「RGB-only」「DINOv3＋wrench/tactile tokens」「接觸資訊 image residual」三組，檢查是否分得出空壓／壓折／卡住。TSF-85 壓力不能直接當完整 6D wrench；需要另設 encoder 或搭配已標定 F/T。雙 xArm／雙 UR 協同、紙箱塑性與安全限幅仍自建。
- 深讀：值得，最適合做範圍小的融合消融；不是 world model，也不是已證明可跨任務共享的通用 renderer，本文共享範圍是同一任務內的不同政策。


## 2026-12-12：3 篇新收錄（arXiv 12-11 公告）

核對日期：2026-12-12。以下 v1 均於 2026-12-10 UTC 提交、列入 12-11 cs.RO 公告；提交時間不等於本次收錄時間。已比對 master／CSV 去重。用途為雙 xArm／雙 UR 紙箱折疊與逆物流的移植建議，非作者已驗證該任務。

### 115｜TouchMeter：以接觸事件判斷任務進度

- 原始連結：[論文](https://arxiv.org/abs/2612.17163)、[專案](https://zijian-wu.github.io/TouchMeter/)。v1：2026-12-10 17:31:21 UTC／臺北 12-11 01:31。
- 新意：reward model 同時預測 progress、interaction keyframe 與 next-event countdown，用光學觸覺變化／夾爪狀態轉換定位接觸事件，避免把經過時間或手臂移動誤當任務進展；預訓練允許不同模態子集，支援 RGB-only 推論。不是 action decoder。
- 公開狀態：僅公告；官方頁的 Code／Data／Model 均為 Coming Soon，未核實可下載程式或權重。
- 所需資料／硬體：若借用設計，需同步 RGB、夾爪開度、觸覺歷史與接觸／滑移／放手事件及任務指令。原方法使用 optical tactile，TSF-85 壓力陣列需另做 encoder 與標定，不能宣稱原生適用。完整模型含 4B multimodal backbone，公開前無法核對本機實際顯存。
- 具體用途：區分紙箱「碰到」「抓牢」「折到位」「卡扣閉合」，讓等待持壓不被當成停滯、來回空動不獲得虛假進度。先以 DINOv3＋TSF-85 建立輕量事件分類／reward baseline；同時保留幾何完成度與過壓懲罰，不能以壓力上升直接當折箱成功。可做資料篩選、失敗提示與 residual RL reward 參考，非安全認證。
- 深讀：值得先讀事件定義與 evaluation shortcut 控制，不急著重建 4B 模型；目前只適合方法與標註設計。


## 2026-12-13：3 項官方實質更新（非新增論文）

日期採 Asia/Taipei。本次僅更新既有 TouchCompass（108）及 Isaac Lab（45），不新增重複文獻 ID。本次為官方原始碼／文件靜態查核，未在實機或 GPU 執行。

### 1｜TouchCompass／Hephaestus 初次程式釋出

- 更新：2026-12-13 02:57（[初次釋出](https://github.com/bl9cksheep/touch-in-the-loop-code/commit/74962a1c00197f60ff3b46ea1efac0d4c90bf306)）；[最新 README](https://github.com/bl9cksheep/touch-in-the-loop-code/blob/main/README.md) 04:20 的調整僅移動 release note，不另計新項目。
- 實質差異：由僅 README 變為可安裝模型架構與 Hephaestus 採集／匯入／品質檢查／審閱／NPZ 匯出工具。已核實 [device adapters](https://github.com/bl9cksheep/touch-in-the-loop-code/blob/main/hephaestus/devices.py)、[recorder](https://github.com/bl9cksheep/touch-in-the-loop-code/blob/main/hephaestus/record.py)、模型 feedback／world_model、tests 與 station 設定均有實作，不是占位檔。
- 公開程度：部分公開。採集／離線工具與架構可用於開始實作；README 仍明列完整訓練、推論程式與預訓練 checkpoints 待後續釋出。HF 模型與資料頁本次讀取失敗，不能宣稱新增權重或資料。
- 具體用途：最貼近雙 xArm 紙箱示範的資料管線；先借用 wrist/global RGB、arm、gripper command/readback、wrist wrench 與雙指資料的 episode 邊界、missing-frame／stale 檢查和 success/recovery/failure 標註，再接 DINOv3 features。原配置單 xArm 7＋RealSense＋Xense＋Robotiq，雙臂／TSF-85／UR 需改 adapters、schema 與共同時鐘；兩個 station 的 monotonic 時間不能直接互比。
- 關鍵限制：所謂 capture/arrival time 是主機採樣估計；record.py 對 camera 以 read 完成時刻記時間，非硬體曝光同步。動作匯出為下一網格的 demonstrated TCP＋requested gripper，不等同所有底層原始控制命令。模型預設約 6.77B 參數；meta-device 檢查不代表 16 GB GPU 能訓練／推論。
- 所需：離線工具 Python 3.10+、NumPy/SciPy/OpenCV；真機需 vendor SDK，VR 另需 XRoboToolkit 並可能發送實機命令。原全量錄製約 160 MB/s、10 GB/min，TSF-85 改版仍需自測吞吐。先被動 preflight／record，不先開 VR。
- 深讀：最高優先讀 [collection guide](https://github.com/bl9cksheep/touch-in-the-loop-code/blob/main/docs/hephaestus.md) 與時間戳實作；不要重複將論文架構當本日新意。


## 2026-12-16：3篇新收錄（12-15 arXiv公告）

已與master_index及CSV去重，v1提交日、公告日與本次收錄日分列；原方法均非已驗證雙xArm／雙UR紙箱摺疊。程式檢查為靜態核實，未安裝／執行。

### 121｜Fin-Ray＋觸覺：用壓力重心修正抓偏，不先訓練大模型

- 原始來源：[論文](https://arxiv.org/abs/2612.19742)、[全文](https://arxiv.org/html/2612.19742v1)、[作者CAD與程式](https://github.com/mariabuschmann/Master-s-thesis-Buschmann)、[指標程式](https://github.com/mariabuschmann/Master-s-thesis-Buschmann/blob/main/Assembly_tests/Metrics/KET12/evaluation_metrics_KET12.py)。v1：2026-12-12 08:04:46 UTC／16:04臺北；列12-15 arXiv公告，本次為新論文收錄，不宣稱既有CAD／程式今天才發布。
- 新意：中等剛度Fin-Ray手指搭Xela uSkin和可換矽膠cover，利用contact taxels、force分布與CoP判斷夾取偏差，再修正插入位置或重新抓取；原裝配測試可補償±7mm平移，但旋轉補償有限。
- 公開狀態：部分公開／需硬體移植。核實有Inventor .ipt CAD、ROS／ROS2 scripts與實際CoP程式、結果表，不是占位；未安裝或實機執行，沒有通用TSF-85／xArm driver或即插即用Isaac資產。程式有固定座標、taxel分組與Xela message依賴，不能直接連你的手臂執行；需檢查ROS環境及依賴授權。
- 研究用途：先在現有夾爪＋TSF-85做「偏左／偏右／均勻接觸」與保持接觸測試，再輸出有界平移修正給折箱定位／插扣或residual baseline；和DINOv3估計做互補。壓力重心移動不必然是滑移，也可能是紙板彎曲、接觸區變化；要用影像／wrench交叉驗證，不能直接換算完整6D pose。
- 資料硬體：原文UR5e、商用三軸Xela taxels、柔順指與cover；若借方法，可先用現有TSF-85、已知taxel位置、每點法向標定與少量已知平移資料，不必購買Xela或換Fin-Ray。若要複製機構才需3D列印與矽膠製作。原shear／normal係數與0.1N閾值不能照搬；非均勻taxel面積時要用對應force而非直接pressure加權。
- 限制：原研究為剛體零件裝配，不是雙臂摺箱；paper sensor spacing為5mm，已讀code的部分位置常數為6.2mm，移植必須以實測幾何取代。紙箱壓皺、塑性及長期遲滯仍需另測；先被動錄資料，不使用未核對的motion scripts。
- 深讀：最容易先落地；先讀校正、CoP與接觸分布，不必先做深度觸覺模型。

## 2026-12-17：新增 RoboTouch 與兩項 Isaac Lab 更新

- [RoboTouch](https://arxiv.org/abs/2612.24575)（122；v1 2026-12-15 14:39 UTC／22:39 臺北）：[專案](https://yanglei18.github.io/RoboTouch-Project/)、[程式](https://github.com/yanglei18/RoboTouch)已公開。原為光學觸覺閉迴路故障測試；借用遺失、飽和、延遲、舊值與身分錯配，轉寫成 TSF-85 時序測試。相同 DINOv3 視覺、策略與起始條件，測異常感測有無導致雙臂提早扣入、誤退或停住。
- [Isaac Lab Newton TactileSensor](https://github.com/isaac-sim/IsaacLab/commit/54ca09b39760a5b098216761e95ce85490211c00)（45；2026-12-17 06:53 臺北）：每個 taxel 的法向表面形變與有效遮罩，可選 2D map。需 Newton collision pipeline、相容的 hydroelastic SDF 接觸幾何與 taxel 配置。TSF-85 單位、遲滯、噪音及紙板塑性需另辨識，非原生實機模型。

## 2026-12-18

### 123｜[雙 xArm 無力感測器的自適應導納](https://arxiv.org/abs/2612.27036)

v1 2026-12-16 17:42 UTC／12-17 01:42 臺北，12-17 arXiv 公告。論文公開，未核實程式、資料、權重。

利用關節動力學的動量觀測器估手端平移外力，以實測參考力訓練小網路修正偏差；PPO 只調導納剛度，由控制器修正位置。MuJoCo 訓練後上雙 xArm 7，原任務是協作搬運，不是薄紙板插入。

先離線錄雙 xArm 6 的關節位置、速度、力矩，對照正常扣入、卡舌頂邊與受控空行程，並用影像／夾指觸覺或參考力標籤辨別是否早於壓皺。雙 UR 亦須重校；無外接力感測器指部署，訓練補償器仍需參考力與機器人動力模型。

最高優先讀 §III-A 與實機段：先量力矩訊噪比，再決定要不要裝 TSF-85 或做自適應導納。

## 2026-12-19

### 127｜[ForceLab](https://arxiv.org/abs/2612.28978)

- v1：2026-12-17 15:51 UTC，12/18 arXiv 公告。[官方 GitHub](https://github.com/Linqi-Han/ForceLab)。
- 在 8 個模擬接觸任務比較力覺融合；固定架構時短段力歷史比單一時刻平均高 11.50 個百分點。原訊號是工具座標的六軸腕力／力矩，非關節力矩或薄膜壓力。
- 值得深讀接觸過程指標。用同步影像、正常／卡住／重插的動作與訊號，比較無力覺、只看當下、加短段歷史；右臂 TSF-85 與 xArm 6／雙 UR 關節力矩分開試。實作為 ManiSkill／Franka；採集及 Diffusion Policy 訓練檔存在，資料標 Coming Soon，未實跑。

## 2026-12-20：Isaac Lab 3.1.0 正式發布

- Isaac Lab（45）：[v3.1.0 正式發行說明](https://github.com/isaac-sim/IsaacLab/releases/tag/v3.1.0)，2026-12-20 01:10（臺北）；[NVIDIA NGC 容器](https://catalog.ngc.nvidia.com/orgs/nvidia/-/containers/isaac-lab/3.1.0/layers)。這次新增的是正式版本及部署入口，不把前期已追蹤的 Newton 觸覺功能當新項目重列。
- 實作：在獨立環境重播雙 xArm／雙 UR 舊的 USD 折盒場景；固定 RGB 視角、動作與物理步長，先確認 DINOv3 讀到的畫面與接觸發生時點能對上，再把 Newton 實驗性觸覺輸出用於正常扣入／頂槽的測試。正向表面形變與選用的二維觸覺圖不是 TSF-85 壓力真值。要做 Sim-to-Real，需有同步 RGB、雙臂狀態及 TSF-85 的正常／卡舌紀錄來校準。
- 所需：有相容 NVIDIA GPU／驅動及 CUDA 的獨立環境、既有雙臂 USD、Newton 相容接觸場景。官方鎖定 Newton 1.9.0、Python 3.12、PyTorch 2.11／CUDA 13.0；若用 Isaac Sim，版本配對為 6.3。發行說明指出 Newton OptiX 目前只支援剛體，不可套用到可變形紙板；Isaac Sim／Kit 執行路徑已列為棄用，排定 3.2 移除。未本地實跑。
- 深讀：值得看相容性與感測段；先跑小場景，不原地升級現有專案。

## 2026-12-22：三篇摺盒相關研究與一項模擬更新

### 131｜[TacFRS：觸覺即時修正下一步動作](https://arxiv.org/abs/2612.30045)

v1 2026-12-18 05:00 UTC；12/21 arXiv 公告。凍結原本的 flow-based VLA，用最新觸覺與本體狀態修正每一步；π₀.₅ 在四項真機任務平均由 53.75% 到 67.50%，原策略約 0.6 Hz 更新、校正器 30 Hz。原用夾爪光學觸覺及腕部 RGB；移植需 TSF-85 的空載參考與校正、同步影像／關節／動作、正常扣入與頂槽示範。ACT 不可直接接這個 flow 反推法；可先借用快慢兩層做小型修正器。優先深讀，能把右手鬆脫與左手卡住兩種訊號分開測。未核實官方程式、資料或權重。

## 2026-12-23：雙臂接觸、候選動作與觸覺校正

### 135｜[Touch Has Memory：分開處理觸覺漂移與真正鬆動](https://arxiv.org/abs/2612.35391)

v1 2026-12-21 18:14 UTC；12/22 arXiv 公告。用歷史訊號處理軟觸覺的遲滯與鬆弛；在三組未參與訓練的陣列、12 個位置，以每位置三個擬合參考力達整體 0.383 N RMSE（原文 full-window protocol）。雙 xArm／雙 UR 先把 TSF-85 與參考力計同步，在固定載荷、加卸載及真正滑落時分別錄資料，對照靜態門檻和時間模型；DINOv3 可保留盒板位移標籤。原感測器為自製壓阻陣列，數字非 TSF-85 規格，也不是滑移偵測。若長時間扶盒會誤觸發，值得讀；程式與資料未核實。

## 2026-12-24：虛擬觸覺、觸覺編碼與中途恢復

### 138｜[CAFT：把觸覺位置、力與歷史一起編碼](https://arxiv.org/abs/2612.36765)

v1 12/22 提交；12/23 arXiv 公告。把校正後的法向力／三軸力、感測點位置與時間歷史轉成共同特徵，不能量的力分量加遮罩而非當成零。UniVTAC 模擬的 ACT 對照為 47.83%→60.00%；三項 O6 真機任務的 FTP-1 對照為 38.33%→53.33%，非摺盒。用參考力計校 TSF-85、記錄感測位置與同步 RGB／雙臂關節，固定 DINOv3＋ACT，比較不加觸覺、單幀與短歷史；右臂支撐接觸穩定可做標註。優先讀校正與可用分量遮罩；未核實官方程式或權重。

### 139｜[TouchICL：執行中出現異常就中斷動作段](https://arxiv.org/abs/2612.37035)

v1 12/22 提交；12/23 arXiv 公告。[官方專案](https://jeffry-wen.github.io/TouchICL-Project-Page/)。用接觸轉折切示範，並讓局部快速觸覺監控中斷異常動作段，進入試探或恢復；原為高階 VLM 機器人代理，不是 ACT 的現成模組。雙 xArm／雙 UR 先保留原策略，以同步 TSF-85、臂狀態及 RGB 記錄正常扶穩／鬆脫／頂槽，量中斷延遲、誤停率、重試成功率；左臂卡舌另需力矩或視覺進度佐證。優先讀中斷機制；有專案展示，官方標示 12/31 前公開程式，未核實可下載實作。

## 2026-12-25：插入重試、閉迴路觸覺與跨視角預測

### 142｜[Exo-UMI：用預期和實際觸覺的差修正下一步](https://arxiv.org/abs/2612.38187)

v1 2026-12/23 02:31 UTC；12/24 arXiv 公告。論文公開；未核實程式、資料或權重。保留原策略，用動作預測觸覺；只針對尚未送出的命令做有界修正。軟方塊堆疊從無觸覺 65% 到 90%，不是紙盒重試結果。值得讀 ACTE：固定 DINOv3＋ACT／LaWAM，先比純視覺、加實測觸覺、加預期觸覺差值。需同步 RGB、雙臂指令／狀態與已標定 TSF-85 或薄膜壓力歷史；右臂可測支撐異常，左臂卡舌另看力或影像進度。借用融合方法不必先做外骨骼。

## 2026-12-26：接觸力控制、動作段延遲與雙臂整合

### 146｜[FORTE：把動作方向和接觸力分開](https://arxiv.org/abs/2612.40440)

v1 臺北 2026-12-24 14:51；arXiv 12/25 公告。論文公開；未核實程式、資料或權重。把力目標與軌跡分開，低階控制依腕力回授調整。單 UR3e 在脆弱物件翻轉試驗成功 15/15，彎折由 40.2° 降至 17.8°；不是摺盒。雙 xArm／雙 UR 可固定 DINOv3 動作策略，比較只看位置與加力回授，記錄扣入率、峰值力及壓皺；需同步影像、關節和腕部力／力矩，或先驗證替代量測。TSF-85 可檢查支撐接觸，但不能未校正就替代插入軸力。優先讀動作表示與執行層，不照搬原力值。

## 2026-12-31：夾爪事件稽核、雙臂接段與接觸修正

### 160｜[TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation](https://arxiv.org/abs/2612.46047)

v1 提交：2026-12-29 14:45（臺北）；arXiv 12/30 公告。論文公開；未核實官方程式、資料或權重。把觸覺分為持續的接觸狀態和需要時才啟用的局部動作修正。經大量觸覺預訓練及每任務 100 條示範後，原文六項真機平均 70.3%，不是摺盒或小樣本結果。雙 xArm／雙 UR 固定 DINOv3＋LaWAM，對照無觸覺、僅加入校正 TSF-85 壓力歷史、再加局部修正；需同步腕部 RGB、雙臂狀態與正常扣入／頂槽／鬆脫標籤。TSF-85 壓力不能等同原法密集空間觸覺；操作臂卡舌另驗證力矩或影像進度。值得讀三路對照。
