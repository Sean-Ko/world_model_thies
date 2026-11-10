# World-action model、latent action 與 action decoder

## 最優先

1. [GAWM](https://arxiv.org/abs/2610.37091)：凍結 DINOv3，把每個相機 view 壓成少量 token，預測兩個未來 horizon，再由 action decoder 一次輸出 action chunk。它最符合「單相機 DINOv3＋雙臂折箱」，但目前只能完整重跑推論／評估，訓練仍缺。
2. [LaWAM](https://arxiv.org/abs/2606.15768)：作為 dynamics-aware latent world-action model 的主要比較組。重點是比較 latent 預測如何參與 policy，而非只看 benchmark 分數。
3. [WAVE-0](https://arxiv.org/abs/2610.18568)：以 π0.5 為底，把 latent action plan 轉成 future representation，再反饋 action expert。程式、兩階段訓練 recipe 與 checkpoint 較完整，適合做「可運作的強模型」對照。
4. [ACT](https://arxiv.org/abs/2304.13705)：沒有 world model，但 action chunking 簡單、穩定，是判斷 GAWM/LaWAM 是否真的帶來價值的必要基線。
5. [Diffusion Policy](https://arxiv.org/abs/2303.04137)：多峰 action 分布與接觸軌跡基線。

## 架構問題對照

| 問題 | 優先參考 |
|---|---|
| 未來 latent 是否真的幫 action？ | GAWM、LaWAM、DreamFree、AR-WAM |
| latent 必須加入 action condition 嗎？ | WAVE-0、Action-Grounded Foresight、Physical Diffusion Policy |
| action chunk 太僵硬怎麼辦？ | ODEAction、ODE Policy、Diffusion Policy |
| 從影片學 action，但沒有完整 robot state？ | ELA、La-JEPA、What Matters for Latent Actions |
| 兩臂或感測器不同頻率？ | Asynchronous Robot Policies |
| 多個正確動作被 MSE 平均？ | Diffusion Policy、Mixture Density Networks |
| 高階步驟與低階控制怎麼接？ | Action Intent as a Bridge、HiLo-WAM |
| 何時應重規劃或停機？ | SURE |

## 對目前實驗的建議最小比較

- BC/ACT：RGB + proprioception → 14D/16D action chunk。
- ACT + frozen DINOv3：只替換視覺 encoder，確認 dense feature 是否有增益。
- GAWM-like：加入未來 latent token，再輸出同一 action chunk。
- 視觸覺版本：TSF-85 特徵先以小型 MLP/token encoder 接到 action decoder；先不要同時重訓 DINOv3。
- 安全層：policy action 經 cuRobo／碰撞檢查與力矩／過壓門檻後再送雙 UR。

完整清單見 [總索引](master_index.md)。
