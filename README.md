# World Model Thesis：雙臂紙箱操作研究資料庫

本資料庫整理研究過程中已出現並可由第一手來源核對的論文、技術報告、模型與開源實作。研究主軸是：

- 單相機／腕部相機的 DINOv3 視覺特徵
- LaWAM、GAWM、world-action model 與 action decoder
- 雙臂協作、時序協調、碰撞避免與接觸操作
- TSF-85、薄膜壓力、力矩、滑移等觸覺訊號融合
- 紙箱折疊、折痕辨識、遮擋與可變形物體模擬
- Isaac Sim／Isaac Lab 與雙 UR 平台驗證

> 最後整理：2026-11-10。此索引收錄「本對話與歷次研究追蹤中可重新核對來源」的項目；無法確認原始來源者不硬塞入。之後的日報會持續去重追加。

## 快速入口

| 檔案 | 用途 |
|---|---|
| [總索引](references/master_index.md) | 所有論文／技術報告／實作的去重清單 |
| [世界—動作模型](references/world_action_models.md) | LaWAM、GAWM、latent action、action decoder |
| [視覺表徵](references/vision_representation.md) | DINOv3、空間特徵、多相機與遮擋 |
| [觸覺與接觸](references/tactile_contact.md) | 視觸覺世界模型、壓力／力矩／滑移 |
| [雙臂與安全控制](references/bimanual_action_safety.md) | 雙臂策略、碰撞避免、力控與部署 |
| [可變形物體與模擬](references/deformable_physics.md) | 紙箱、折疊、材料參數與 Isaac 驗證 |
| [GAWM 開源狀態](tracking/gawm_status.md) | 訓練、資料管線、權重、推論與評估可用性 |
| [日報紀錄](daily/2026-11.md) | 後續新增／重大更新的逐日紀錄 |
| [CSV 資料](data/references.csv) | 可供試算表、Python 或文獻管理流程使用 |

## 建議的閱讀順序

1. **DINOv3**：先理解 dense feature 為什麼適合折痕、箱板邊界與遮擋下的局部追蹤。
2. **GAWM 與 LaWAM**：比較「預測未來 latent，再解碼 action」的差異與成本。
3. **ACT、Diffusion Policy**：作為雙臂 action chunking 的可靠基線。
4. **MDF++、Dream-Tac、TactileLab**：決定 TSF-85 應採早期融合、token 融合或輔助損失。
5. **cuRoboV2-Fast、CS-Pi、Q-OIL**：補上雙臂避碰、安全約束與少量實機資料的殘差學習。
6. **Physical Diffusion Policy／Online Adaptation**：處理紙箱軟硬、回彈與材料差異。

## 狀態標記

- **可直接執行**：有可用程式，且主要推論／評估流程或訓練流程已公開。
- **部分公開**：有程式或權重，但仍缺訓練、資料前處理、硬體實驗或關鍵設定。
- **僅論文／報告**：目前以方法與實驗描述為主。
- **Coming soon**：官方明示仍未釋出。
- **基礎工具**：不是單篇研究主張，而是實驗平台或通用實作。

## 維護規則

- 優先採 arXiv、作者專案頁、官方 GitHub、官方模型頁等第一手來源。
- 同一工作只保留一筆主紀錄，程式與權重列為附屬連結。
- 新增前先比對標題、arXiv ID、DOI 與官方 repository。
- 「有 GitHub」不等於「完整開源」；訓練、資料管線、設定、權重、推論與評估分開判定。
- 與雙 UR、DINOv3、TSF-85、紙箱折疊的關聯，必須標成可落地的實驗用途。
