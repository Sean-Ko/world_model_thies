# 雙臂協作、action safety 與碰撞避免

## 可落地組合

| 層級 | 建議工具／論文 | 用途 |
|---|---|---|
| 高階步驟 | Action Intent、HiLo-WAM | 決定抓、撐、壓、換手與完成條件 |
| action policy | ACT、GAWM、LaWAM、WAVE-0 | 產生兩臂 action chunk |
| 時序 | Asynchronous Robot Policies | 處理兩臂與影像／觸覺不同更新率 |
| 幾何安全 | cuRoboV2-Fast／cuRobo | self-collision、inter-arm collision、環境避碰 |
| 接觸安全 | Adaptive Hybrid Force-Vision、ReflexArc | 壓折、滑移、過壓與接觸切換 |
| policy safety | CS-Pi、SURE | 約束投影、不確定時降速或停機 |
| 少量實機改進 | Q-OIL | 在示範策略上學 residual，而非從零做 RL |
| 模擬驗證 | RoboTwin 2.0、Isaac Lab | 先做 action space、避碰與隨機化 |

## 2026-11-11 新增

- [Bridging Task Planning and Execution](https://arxiv.org/abs/2611.12409)：把相容動作組成可平行執行的雙臂 stages，明確定義前置／後置條件；validator 在失敗時可局部恢復或只重規劃受影響階段。可直接借用到「一臂撐箱、另一臂壓折／換手」的 FSM 上。
- [Be My Eye](https://arxiv.org/abs/2611.12295)：不是傳完整影像，而是依任務與進度壓縮另一機器人的觀測，再供 VLA action generation 使用。可類比成外部相機向腕部策略提供 task-oriented context，降低紙箱和另一支手臂造成的遮擋。
- [RoboScript](https://arxiv.org/abs/2611.12885)：RoboTwin 2.0 雙臂流程與程式已公開，適合測試一次示範、模擬 rehearsal 與 embodiment remapping；但官方實機部署程式仍未公開，雙 UR 介面需自行實作。

## 2026-11-13 新增

- [Is Your Robot's Memory Just a Clock?](https://arxiv.org/abs/2611.14488)（[可執行程式與權重](https://github.com/bennidict23/memory-clock)）：指出時間取樣 memory 會把暫停、腕部抖動或空抓等 null events 當成進度，造成提早結束。事件索引不需重訓即可回復一半以上損失。雙 UR 折箱應用上，memory index 應由「接觸建立、折角越過門檻、換手完成、壓力穩定」等事件推進，而不是純時間步；可在 Isaac 先注入 pause、fidget、滑移與保護停機測試。

## 2026-11-17 新增

- [Objectives as Policies](https://arxiv.org/abs/2611.18298)（[程式](https://github.com/ZihaoLu001/OaP)、[專案頁](https://zihaolu001.github.io/oap-project/)）：VLM 產生可編輯的分段 cost program、完成條件與 terminal cost，再由 physics-based MPPI 在數位雙生中執行及回饋修正。官方程式包含 objective、twin、MPC 與 pipeline，但要自行提供場景 mesh、觀測、標定、grounded anchors 與 robot assets；現成 adapter 是 Flexiv Rizon4／GN01，不是雙 UR。可把「撐板、翻板、沿折線壓、保持、換手」寫成可檢查 stages，但雙臂同步、inter-arm collision、附著紙箱與力／TSF-85 安全門檻仍要另外實作。

## 雙 UR 的必要工程檢查

- 兩臺控制器時鐘同步、相機與觸覺時間戳對齊。
- 明確定義共同 base frame、兩臂 TCP 與紙箱 frame。
- action space 固定：joint position、joint velocity 或 Cartesian delta 不可混用。
- 每一 arm 的 action chunk 要有共同 horizon，但允許 mask／hold。
- inter-arm collision 要包含手臂、夾爪、紙箱與工作臺，不只 UR link。
- 夾持紙箱時，紙箱應成為臨時 attached object；否則 planner 會產生穿透路徑。
- 學習策略外層保留速度、加速度、力矩、腕力與 TSF-85 壓力限制。
- 實機前先做 shadow mode：只記錄 policy 輸出，不真正執行。

## 評估指標

- 任務成功率、折線位置誤差、箱體最終尺寸誤差
- 兩臂最小距離、碰撞次數、保護停止次數
- 峰值腕力／力矩、峰值觸覺壓力、滑移次數
- action latency、重規劃次數、兩臂同步誤差
- 不同紙厚、含水率、預折痕深度與回彈係數下的泛化

完整清單見 [總索引](master_index.md)。
