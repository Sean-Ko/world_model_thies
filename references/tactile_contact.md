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
