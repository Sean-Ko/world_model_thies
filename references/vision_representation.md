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
