# DINOv3、空間表徵與多相機

## 核心來源

- [DINOv3](https://arxiv.org/abs/2508.10104)：高品質 dense features 是目前主線的合理視覺 backbone。對折箱最有用的不是分類能力，而是 patch 級空間一致性。
- [GAWM](https://arxiv.org/abs/2610.37091)：直接使用 frozen DINOv3 ViT-S/16，證明可在小於 100M 參數的 WAM 中使用。
- [Motion-guided Contrastive Regularization](https://arxiv.org/abs/2611.06901)：避免 latent 只記背景，讓動態箱板、手臂與接觸區域更可分。
- [Seeing What Matters](https://arxiv.org/abs/2611.09794)：以 task-conditioned spatial belief 聚焦可操作區域。
- [Spatial-UMI-Dream](https://arxiv.org/abs/2611.07229)：多視角／空間操作資料與策略的直接參考。
- [SURE](https://arxiv.org/abs/2611.09684)：把表徵不確定性用於重新觀測、降速或停機。
- [Gemini Robotics 2](https://deepmind.google/models/gemini-robotics/)：展示多 embodiment 與多機協作能力，但因閉源，只能作能力上限參考。
- [Cosmos](https://arxiv.org/abs/2501.03575)：適合資料生成與 domain randomization，不應代替低階 action policy。

## 2026-11-17 新增

- [Pre-Trained Visual Representations for Contact-Rich Insertion](https://arxiv.org/abs/2611.17631)：在兩個相近的插入任務中比較 DINOv2、SAM-2、Theia 等視覺基礎表徵與顯式接觸中心表徵，並控制遮擋與物理公差；最佳表徵會隨任務改變，但空間與接觸資訊有獨立價值。對目前實驗的結論是：不要只做「DINOv3 vs 原始 RGB」，應加入 DINOv3＋接觸熱圖／TSF-85 token 的消融。目前未見官方程式。
- [Cross-View Consistency](https://arxiv.org/abs/2611.17751)：七個 LIBERO 任務的 state replay 顯示，外觀是否跨相機完全一致影響較小，但刻意讓幾何反一致會使成功率下降 3.30 個百分點，而且腕部視角幾何尤其重要。可在 Isaac 以完全相同軌跡重渲染外部／腕部相機，分別測試顏色、材質、遮擋與相機幾何；作者列出的[程式連結](https://github.com/PKUJZX/xview-consistency-augmentation)目前為 404，不能視為已開源。

## 單相機 DINOv3 實驗

1. 固定相機內外參與曝光，先建立 RGB、robot state、action、成功標籤。
2. 保留 DINOv3 patch tokens，不只取 CLS token。
3. 加入少量可監督頭：折線熱圖、箱板 segmentation、接觸點或關鍵點。
4. 先凍結 DINOv3，只訓練 adapter、temporal module 與 action decoder。
5. 用遮擋、光照、紙箱顏色、印刷圖案做 domain randomization。
6. 評估不能只看 action MSE；需看折線誤差、完成率、碰撞、過壓與回彈失敗。

## 腕部＋外部相機

- 先各自編碼，再以 view token 或 cross-attention 融合；不要先把兩張圖拼成一張。
- 外部相機負責全局箱體與雙臂幾何；腕部相機負責折痕、接觸與遮擋後的局部恢復。
- 若只保留單相機，優先保留外部相機，再以 TSF-85／力矩補接觸盲區。

完整清單見 [總索引](master_index.md)。

## 2026-11-25 新增

- [HIVE-Bench](https://arxiv.org/abs/2611.30813)（[程式](https://github.com/KolaKivy/HIVE-Bench)）：以固定的 flow-matching DiT action head，在 24 個 egocentric 雙臂任務受控比較 20 種視覺 encoder，包括 DINOv3。結果顯示每個 view 壓成單一平均 token 會失去大部分成功率，微調對所有測試組合都有幫助，而 inverse-dynamics readout 是部署前較可靠的篩選工具。官方提供 RoboTwin 資料、程式與 checkpoints；可直接用同一 action head 比較 DINOv3 層、patch 保留方式及腕部／外部相機配置。

## 2026-11-27 新增

- [MotionRep](https://arxiv.org/abs/2611.34644)（[專案頁](https://xyz1206.github.io/MotionRep/)）：不用 RGB reconstruction latent 當唯一未來狀態，而是將高維 DINO features 經 DINO-VAE 壓縮，再與 3D object flow 共同生成。折箱可把箱板 query points、折線附近 patch 及未來位移作監督，並和 DINOv3 frozen patch tokens 比較；論文只寫 DINO representation，不能直接假設已採 DINOv3。專案頁的 Code／Data／Checkpoint 目前只是文字，沒有可點下載。

## 2026-11-28 實質更新

- [Isaac Lab：camera skew 的 perspective depth 修正](https://github.com/isaac-sim/IsaacLab/commit/5a9126d35450acb1887828b3c12bb92bf5827a0f)：`orthogonalize_perspective_depth()` 現在會納入內參矩陣的 skew 項，先還原正規化 camera ray，再把 perspective range 換成 orthogonal depth；skew 為 0 時維持既有結果。這會直接影響腕部與外部 RGB-D 的點雲、跨視角對齊、折線／箱板幾何標籤，以及餵給 DINOv3 adapter 的深度輔助訊號。官方新增 batched NumPy 對照回歸測試，CPU math tests 為 123 passed、3 skipped；完整 GPU／模擬器整合測試未執行，因此導入既有 Isaac 場景後仍應用實際相機內參做一次重投影誤差檢查。

## 2026-12-11：3 項新增／官方實質更新

核對日期：2026-12-11。以 arXiv 新公告與官方程式更新判斷新鮮度，以下 v1 提交日不等於本次收錄日。已比對 master_index.md 與 references.csv 去重。研究用途屬移植建議，不表示作者已完成雙 xArm／雙 UR 紙箱折疊。

### 111｜RobotDLSS：Sim-to-Real Rendering from Reference Images

- 原始連結：[論文](https://arxiv.org/abs/2612.14021)、[專案](https://allenai.github.io/RobotDLSS/)、[程式](https://github.com/allenai/RobotDLSS)、[模型檔案](https://huggingface.co/allenai/RobotDLSS/tree/main)、[資料](https://huggingface.co/datasets/allenai/RobotDLSS-MolmoSpaces)、[Isaac Lab 輸入說明](https://github.com/allenai/RobotDLSS/blob/main/docs/inputs.md)。v1：2026-12-08 21:56 UTC（臺北 12-09 05:56）；本次另核實 12-10 官方實質更新：14:35 的 reference K/c2w 支援 [4d9fd4e](https://github.com/allenai/RobotDLSS/commit/4d9fd4e3f1d1d426d1ac715c6cc1ddbb6af543d8)，15:57 的雙臂 FR3／G1／ALOHA 範例 [8e80aa7](https://github.com/allenai/RobotDLSS/commit/8e80aa7b274fc07bb08ead32be4ed2147eef3327)（臺北）。
- 新意：以 DINOv3-L 初始化的跨視角／reference backbone 搭配單步 diffusion rendering，將模擬 RGB 依真實照片轉成較真實外觀，目標是保留模擬幾何與標籤；不是 action policy，也不是紙箱物理模型。
- 公開狀態：推論程式／CLI／Python API、模型權重、config、checksum 與範例已核實存在；程式樹有實作，不是占位。訓練碼明確未公開。本次僅靜態查核，未安裝或跑 GPU；授權需依 DINOv3／FLUX 等條款，README 說明 license texts 尚非最終。
- 所需資料／硬體：Linux NVIDIA GPU；官方單視角約 17 GiB、建議 24 GB 以上，3-view fast 案例約 25 GiB peak，16 GB 卡不可假定直接跑。模型約 13 GB 快取；1–8 張真實參考照片與模擬影片，建議 depth／instance ids／camera pose。移動腕部相機需逐幀 c2w；Isaac Lab 用 distance_to_image_plane 與明確 ROS/OpenGL 相機座標，不可誤用 quat_w_world。
- 具體用途：從 Isaac Lab 的外部＋雙腕相機回放折箱示範，先以小段重渲染測試 DINOv3 特徵是否更接近實拍、折線與接觸區域是否保留。與 TSF-85／wrench／action 保持原時間戳配對，不能從渲染圖推稱觸覺／塑性已校正；薄折痕、遮擋與長序列漂移仍要量測。最新 stream README 約 12 FPS，不宜把論文 14.5 FPS 直接視為本機或多視角即時速度。
- 深讀：值得先讀 docs/inputs.md 與 examples.md，優先作離線資料增強，不先投入完整模型訓練。


## 2026-12-14：Newton 確定性相機實作修正

### 2｜Isaac Lab：修正確定性相機渲染，固定 Warp 1.20.1

- 更新：2026-12-13 14:18（臺北）；[Isaac Lab 提交](https://github.com/isaac-sim/IsaacLab/commit/08aaa440ccb99b06a2ef604278c49e9456756941)、[Warp 官方 release](https://github.com/NVIDIA/warp/releases/tag/v1.20.1)。
- 核心變更：Isaac Lab 的 pyproject、wheel version table 與 lockfile 改 pin warp-lang 1.20.1，修復 deterministic CUDA kernel 讀 struct-array 內 array field 時的 WarpDeterminismError，讓 Newton camera 的對應渲染路徑能執行。
- 公開狀態：已合併 main 的依賴修正與上游 bugfix，非新模型／權重；本次未實跑。官方 RTX PRO 6000 Blackwell 在 run_to_run 模式下，16×16 RGB 與 Newton depth/normal reproducer 都從失敗改為通過，各三幀 byte-identical；不能推稱跨 GPU／完整訓練皆完全確定。
- 具體用途：雙 xArm／雙 UR 折箱消融時，固定 seed／相機／軌跡，減少 DINOv3 視覺差異混入模擬或渲染變動；可先建立單相機 replay baseline，再測腕部＋外部融合。與 TSF-85 的配對、硬體時間戳和感測噪音仍需另外控制，本修正不提供觸覺模擬或融合。
- 所需：相容 Newton／Isaac Lab 與 NVIDIA CUDA GPU、Warp 1.20.1，使用小型 mesh scene 先驗證；無需新資料、模型 checkpoint 或實體感測器。
- 限制：同時做 deterministic forward atomic updates 的 kernels 在 1.20.1 仍有已知錯誤。官方標記要 backport release/3.1.0 不等於本次已核實穩定版含修正；不要在既有環境無測試地單獨升依賴。
- 深讀：正在用 Newton deterministic cameras 才高優先；不必為一般非確定性／其他 renderer 追讀全部原始碼，先做 fail-before／pass-after 小測試。

## 2026-12-16：3篇新收錄（12-15 arXiv公告）

已與master_index及CSV去重，v1提交日、公告日與本次收錄日分列；原方法均非已驗證雙xArm／雙UR紙箱摺疊。程式檢查為靜態核實，未安裝／執行。

### 119｜SG-Drift：DINOv3＋幾何特徵的一次生成動作策略

- 原始來源：[論文](https://arxiv.org/abs/2612.21461)、[全文](https://arxiv.org/html/2612.21461v1)。v1：2026-12-14 04:22:56 UTC／12:22臺北；列12-15 arXiv公告，12-16首度收錄。
- 新意：將frozen DINOv3語意特徵和Depth Anything 3幾何特徵融合；在訓練時用同一觀測下的expert與生成action particles建立修正目標，推論直接由noise產生整段動作，不反覆去噪。它是visuomotor policy，不是預測未來物理的完整world model；不同於昨日σ-Shift的免重訓推論修改。
- 公開狀態：論文公開，本次未從第一手來源核實官方程式、權重與資料下載，不可直接執行。
- 研究用途：雙xArm／雙UR紙箱可先固定同一action head，比DINOv3-only、DA3-only與fusion，測箱板邊緣、換手與遮擋；不必先重建drifting generator。可離線預算tokens，降低policy訓練成本。TSF-85接觸token／快速修正屬待做延伸，原文沒有觸覺；推估幾何不能替代實測接觸或具公尺尺度的避碰。
- 資料硬體：RGB／proprio／action示範、預訓練DINOv3與DA3及GPU；官方使用RTX4080訓練，真機AgiBot G01＋頭部D457，各任務50條示範，15Hz，最近3幀、預測8步執行6步。未證明你的4080S完整流程顯存足夠；precompute視覺tokens與只訓融合／policy不同於端到端重訓backbones。
- 限制：2.197ms是encoded condition之後的action-head latency，不含兩套視覺backbone、相機及通訊；RoboTwin只測6任務，不是全50-task官方GAWM數字可直接橫比。RoboTwin取3個checkpoint最佳、Meta-World取top5，與只報final checkpoint不同。原文仍有柔性物抓不穩與插入不足，不是紙箱形變模型。
- 深讀：高優先先看SGF與視覺消融；是否換action generator等baseline完成再決定。

### 120｜SAP：不用新增動作示範也能補手眼空間監督

- 原始來源：[論文](https://arxiv.org/abs/2612.19323)、[全文](https://arxiv.org/html/2612.19323v1)。v1：2026-12-11 19:53:01 UTC／12-12 03:53臺北；列12-15 arXiv公告，12-16首度收錄。
- 新意：用模擬器運動學＋相機幾何生成「相機看到的EEF位置／姿態」標籤，在額外視角或目標機器人的圖片上訓練輔助pose head。action demonstrations仍用來學控制，但新增空間資料不需action labels；部署時丟掉pose head，保持RGB＋proprio輸入與EEF-relative action。
- 公開狀態：論文公開；本次未從官方論文核實程式、設定、ABC-130K資料或checkpoints下載，不標可直接執行。原visual backbone為DINOv2-L/14，非DINOv3。
- 研究用途：在Isaac中為雙xArm／UR生成外部／腕部相機不同位置的RGB與各臂camera-frame EEF pose，輔助DINOv3 adapter辨認手與箱板的相對位置；DINOv3替換屬你的消融，不是作者驗證。固定承載臂也可提供空間／支撐標籤；不能因此假定全部遮擋下仍能定位或安全避碰。
- 資料硬體：正確URDF/USD、共同末端參考frame、robot FK、訓練資料生成用camera內外參，以及少量來源任務動作示範；需GPU渲染／訓練，未核實最低顯存。不需為此購買新深度相機；TSF-85仍要獨立sensor-to-tool標定、單位與時間對齊。
- 關鍵界線：所謂部署免camera calibration，不等於訓練資料無需幾何校正，也不代表馬達／TCP或雙臂base frame可免標定；兩臂相對action的reference固定在chunk觀測時刻，不可當成逐步累加delta。原方法不預測折痕、紙箱塑性或接觸力。
- 深讀：高優先讀camera EEF label與action frame約定；比大量重錄相機移位示範更值得先做小實驗。

## 2026-12-18

### 125｜[Cam-GRIP：利用相機幾何融合視角](https://arxiv.org/abs/2612.26913)

v1 2026-12-16 16:35 UTC／12-17 00:35 臺北，12-17 arXiv 公告。論文公開，未核實程式、資料、權重。

用標定內外參的相對投影關係引導多視角 transformer；原文以 ACT 為實作，測相機位置與內參改變，不是 DINOv3 或雙臂紙盒驗證。

先用相同 DINOv3 特徵與動作頭，比較外部相機、腕部加外部相機、再加幾何關係；用已校正相機、腕部位姿同步、RGB／動作示範與移位測試集。觸覺仍獨立處理接觸，兩視角皆遮擋時無法保證辨識。

腕部／外部視角常切換或重裝才優先；先讀相機擾動的對照方法。

- Isaac Lab（45）：[匯出 USD 時本機化遠端資產](https://github.com/isaac-sim/IsaacLab/commit/f69e73fdb9638e77c70429cf2ad0d3a733ddb4ac)（2026-12-17 10:31 臺北）。供雙 xArm／雙 UR 現有 USD 場景重跑同視角，不是觸覺或紙板模型。

## 2026-12-19

### 128｜[FOCUS](https://arxiv.org/abs/2612.29411)

- v1：2026-12-17 18:56 UTC，12/18 arXiv 公告。
- 用輔助觀測估計策略視角是否漏掉能解釋示範動作的線索；原文六任務保留 60% 資料時平均提升 20.5 個百分點，不是紙盒結果。
- 值得先讀視角與資料對照。用外部／腕部影像、同步動作與卡舌可見性標記，找出只看外部相機時無法解釋退開或轉向的片段。按正常／恢復分層；不能直接丟掉所有遮擋的重試示範。可先人工標記或用 DINOv3 特徵實驗；TSF-85 作補充觀測是待驗證延伸。

## 2026-12-22：三篇摺盒相關研究與一項模擬更新

### 132｜[GeoFirst／GC-WAM：把未來深度當主要訓練訊號](https://arxiv.org/abs/2612.29886)

v1 2026-12-18 02:13 UTC；12/21 arXiv 公告。以有尺度的未來深度取代未來 RGB 作主要監督，同時對齊不同視角的同一空間點；部署時仍走 RGB 到動作，不生成未來深度。LIBERO Plus 原文 RGB 對照上提升 29.8 個百分點，非真機摺盒結果。用 Isaac 同步外部／腕部 RGB-D、相機內外參和雙臂動作，固定 DINOv3＋ACT，比較只用 RGB 與加深度／跨視角監督；TSF-85 仍另測接觸。若遮擋使插舌與盒口判定不穩，值得深讀。未核實官方程式、資料或權重。

## 2026-12-23：雙臂接觸、候選動作與觸覺校正

### 136｜[ShiftBack：開工前把畫面和起始姿勢一起對齊](https://arxiv.org/abs/2612.32225)

v1 2026-12-19 14:40 UTC；12/22 arXiv 公告。[官方程式](https://github.com/ThoughtToTorque/ShiftBack)。不用重訓，先用標定外部 RGB、物件偵測與示範接觸高度估計位移，再同時修正機器人起始位置和影像。單臂 Franka 的物件偏移、目標偏移分別由 1/10、0/10 升到 7/10。雙 xArm／雙 UR 先測整個紙盒平移，不套到受力後會變形的槽口；需固定外部相機與手眼標定、重播示範及紙盒定位器，DINOv3 不等於原法的 OWLv2；TSF-85 維持獨立。若初始位置常飄值得看；官方程式公開，未實跑。
