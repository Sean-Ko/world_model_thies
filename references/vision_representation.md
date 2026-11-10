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
