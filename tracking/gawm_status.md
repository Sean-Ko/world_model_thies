# GAWM 官方開源狀態

最後核對：2026-11-10  
官方入口：[gaoxiang12/ga-wm](https://github.com/gaoxiang12/ga-wm)  
論文：[arXiv:2610.37091](https://arxiv.org/abs/2610.37091)

## 結論

**尚未全部開源。** 目前已能下載官方權重、安裝環境並重跑 LIBERO／RoboTwin 2.0 推論與評估；但 README 的 Training 仍明確寫著 **Coming soon**。完整訓練、微調、資料前處理與自訂資料管線尚不能由公開內容完整重現。

另有一個需要注意的 repository 對應問題：官方入口是 gaoxiang12/ga-wm，但 README 的安裝指令實際 clone [gaoxiang12/gawm-public](https://github.com/gaoxiang12/gawm-public.git)。實驗紀錄應同時固定入口 repo、實際程式 repo 與 commit SHA，避免日後內容不同步。

## 公開程度矩陣

| 項目 | 狀態 | 核對結果 |
|---|---|---|
| 論文與架構 | 可直接閱讀 | arXiv 與 README 已公開 |
| 安裝說明 | 可直接執行 | 指定 Python 3.10、PyTorch 2.8.0、CUDA 12.8；LIBERO/RoboTwin 有安裝腳本 |
| DINOv3 下載 | 可直接執行 | 提供 scripts/download_dinov3.py；DINOv3 授權另計 |
| LIBERO 權重 | 可直接使用 | [GAWM-S-LIBERO](https://huggingface.co/oucliuyang/GAWM-S-LIBERO) |
| RoboTwin 2.0 權重 | 可直接使用 | [GAWM-S-RoboTwin2](https://huggingface.co/oucliuyang/GAWM-S-RoboTwin2) |
| 模型設定與 normalization statistics | 可直接使用於官方評估 | 官方說明稱 checkpoint 內附設定與統計 |
| LIBERO 推論／評估 | 可直接執行 | 提供 run_libero_checkpoint_eval.py 指令 |
| RoboTwin 推論／評估 | 可直接執行 | 提供 run_robotwin_hdf5_clean_eval.py 指令 |
| 完整訓練流程 | 僅公告 | Training 仍為 Coming soon |
| 微調流程 | 未公開 | 未見自訂 task／自訂 embodiment 的完整 recipe |
| 資料前處理 | 未完整公開 | 未見從原始 demonstration 到訓練樣本的完整可重現流程 |
| 資料管線 | 未完整公開 | 官方 benchmark 評估可跑，不等於 training dataloader 已齊全 |
| 訓練設定檔 | 未完整公開 | 權重附推論設定，不等同所有訓練超參數與階段設定 |
| 訓練 checkpoints | 部分公開 | 有最終 benchmark 權重；未見完整訓練中間 checkpoint／optimizer state |
| 雙 UR 實機介面 | 未公開 | 需自行做 embodiment、action space、相機與控制器整合 |
| TSF-85 觸覺融合 | 未公開 | 架構未提供 tactile encoder、時間同步或融合 recipe |
| 單相機自訂訓練 | 未公開 | 可研究推論網路，但缺正式訓練流程，不能只改 config 就完成 |

## 對目前研究的用途

### 可立即做

- 下載 GAWM-S-RoboTwin2，確認模型輸入、DINOv3 token、robot state 與雙臂 action chunk 的 shape。
- 重跑官方 clean／randomized 評估，建立速度、顯存與成功率基準。
- 將 action decoder 與 ACT baseline 做參數量、延遲、輸出 horizon 的結構比較。
- 以 checkpoint 設定檔逆向整理「官方推論所需最小資料 schema」。

### 目前只能自行補實作

- 將雙 UR action space 映射到 GAWM decoder。
- 單外部相機、腕部相機或多相機 view adapter 的重新訓練。
- 將 TSF-85 壓力矩陣轉成 tactile tokens 並與 visual tokens 融合。
- 自訂紙箱資料的 normalization、sequence sampling、future horizon 與 loss。
- 訓練中碰撞、安全限制、力矩或壓力約束。

## 採用判斷

- **值得深入讀架構與推論程式。**
- **暫時不應把論文數字視為可直接在雙 UR 紙箱任務重現。**
- 第一個實驗應先用 ACT＋DINOv3 建立可訓練基線；等 GAWM training 正式公開後，再替換成官方 latent predictor／decoder 訓練流程。
