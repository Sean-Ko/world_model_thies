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

## 2026-11-18 新增

- [ForceHarness](https://arxiv.org/abs/2611.21099)（[程式](https://github.com/showlab/ForceHarness)、[資料](https://huggingface.co/datasets/Jack97/ForceHarness-Data)）：把高階模型無法即時處理的接觸控制下放成 12 種自終止 force primitives，並把 force trace 轉為質量、摩擦、剛度、接觸高度等帶不確定度的物理量。官方已公開 Isaac Lab ForceBench、MuJoCo HiddenPhys、1,423 筆雙相機／proprioception／原始腕力／控制動作資料與可執行範例。雙 UR 折箱可先借用 primitive 層處理「接觸即停、定力壓折、阻力下降停止、保持等待」，TSF-85 則作局部壓力／滑移補充；它不是 action model 的替代品，而是更快的接觸安全層。
- [AsymEEF](https://arxiv.org/abs/2611.20557)（[專案頁](https://asymeef.vercel.app/)）：利用 kinematic teacher、少量真實 X-Calib anchors、morphology-agnostic latent 與 morphology-conditioned decoder，把一小批雙臂示範轉成二指／三指／五指等不對稱末端執行器的可執行資料，再以 replay filtering 去除無效軌跡。對「一臂操作、一臂承載」的非對稱角色及不同夾爪配置有直接價值；目前網站仍標示 paper/code 將隨 public release 加入，不能直接執行。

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

## 2026-11-21 新增

- [CauSyncVLA](https://arxiv.org/abs/2611.25667)：把非同步相機、感測與 action execution 視為因果同步問題；latent world model 先推估當前狀態，再只改動尚未執行的 action window。雙 UR 可共用一個 causal memory，但仍需獨立的 inter-arm collision、UR 安全限制與 TSF-85 過壓門檻；目前沒有可直接套用的官方程式。
- [TipDex-VTLA](https://arxiv.org/abs/2611.25683)：以視覺可靠度決定是否信任影像，並用觸覺 prediction error 觸發 bounded correction。它適合作 learned safety/refinement 層，但不取代 cuRobo 幾何碰撞或力／壓力硬限制。

## 2026-11-23 實質更新

- [Isaac Lab conveyor controller API](https://github.com/isaac-sim/IsaacLab/commit/5c40dd797baac01eb0dd3d0022eea6873db852d3)（提交日期 2026-11-22）：新增 `ConveyorCfg`／`Conveyor`，可對既有碰撞表面下達直線或曲線輸送速度，支援 batched commands、選定環境 reset 與 hard-reset rebinding；官方另附雙 world 搬運測試與使用指南。目前實作依賴 Newton MJWarp 的 conveyor force model，且 surface-gripper／Franka 完整範例仍在其他 PR。對折箱研究可先模擬「紙箱進料—定位停止—雙臂折疊—送出」與輸送速度擾動，但它不處理紙箱形變、抓取、碰撞安全或 TSF-85 接觸。


## 2026-11-24 新增

- [RoboPRO](https://arxiv.org/abs/2611.26971)（[程式](https://github.com/robopro-bench/RoboPRO)、[資料](https://huggingface.co/datasets/RoboPRO/RoboPRO_data)、[專案頁](https://robopro-bench.github.io/RoboPRO/)）：在修改版 RoboTwin 2.0／SAPIEN 上提供 80 個雙臂任務、16,000 筆示範、相機／語言／物件擾動、6–15 個障礙物密度，以及區分家具受力碰撞與物體位移碰撞的安全事件。官方公開安裝、資產下載、資料收集／LeRobot 轉換、π0／π0.5 評估、CuRobo 與 checkpoints。對雙 UR 折箱最值得借用的是 collision event logging、固定 seed 的乾淨／擁擠成對測試、attached-object 規劃與相機 blur／pixel-shift 壓力測試；它不含紙箱形變、TSF-85 或 UR7e 模型，需自行移植。

## 2026-11-25 新增

- [MAWAM: Joint Imagination](https://arxiv.org/abs/2611.29501)：資料明確涵蓋 asynchronous、partially synchronous 與 synchronous 雙機協作，且提供共同 tick、角色指令、agent mask 與 UR5 異構任務，可作雙 UR 時序協調基線；它不取代 inter-arm collision、attached carton 與力／壓力硬限制。
- [Force2Act](https://arxiv.org/abs/2611.29208)：把高階 action chunk 與 15 Hz 接觸反應分離，適合壓折過程的負載變化；實機移植仍須由 UR 控制器負責速度、力矩、工作空間與保護停機，並把 TSF-85 峰值／滑移設成獨立門檻。

## 2026-11-26 新增

- [Duo](https://arxiv.org/abs/2611.32108)：指出常見 flow policy 把左右臂合成單一 timestep token，只有時間位置、沒有 arm 位置；Duo 改成每步兩個 arm-wise action tokens，透過 cross-arm attention 同時建模空間與時間依賴。RoboTwin 2.0 上可插入多種 0.45B–3.62B base policy。雙 UR 可保留共同 horizon，分別輸出左／右 arm token，再由獨立安全層檢查 inter-arm collision；目前未見官方程式或權重。

## 2026-11-27 新增

- [WAtcher](https://arxiv.org/abs/2611.34124)（[程式](https://github.com/maxiaovivi/WAtcher)）：把 learned safety head 放在 WAM 外，先檢查整段候選 chunk 再決定執行或拒絕。公開版已能在 RoboTwin 2.0／ALOHA 以 14D state/action、16-step chunk 跑閉迴路，也提供 300Question-Bench；移植雙 UR 可把 self-contact、桌面碰撞、紙箱失去支撐、腕力及 TSF-85 過壓納入標籤。重要限制是目前開源 head 尚不使用 imagined frames，拒絕後只停止而非論文的 bounded retreat，完整安全訓練與 hazard dataset 未公開；因此仍需 cuRobo、UR 硬限制與壓力門檻。

## 2026-11-30 實質更新

- [RoboTwin 2.0：資料蒐集／評估保護與 antiparallel 對齊修正](https://github.com/RoboTwin-Platform/RoboTwin/commit/b7de34ca747f75825367dc53cf6dc05e3c531c05)：HDF5 episode 現在會先檢查必要欄位與可讀性，並以暫存檔完成後再替換，避免中斷檔被誤當成已蒐集；batch evaluation 若不足指定 episode 數會直接報錯，不再輸出看似完整的結果；`get_align_matrix()` 也補上兩向量完全反向時的穩定 180° 旋轉軸。對雙 UR 折箱可直接改善示範資料完整性、固定回合評估與工具／箱板法向量翻轉。限制是此提交同時移除數個 CPU regression test 檔，導入後仍應自行保留 HDF5、非有限 pose 與 planner reset 測試。


## 2026-12-01：Isaac Lab 多相機時間與長跑穩定性

- [OVRTX rendering dt 修正](https://github.com/isaac-sim/IsaacLab/commit/0a4b34a4ff5fde7041eeb0f2dae7ed48b287b134)：過去每次 capture 都固定以 1/60 秒推進 temporal effects；現在 sync、async 與 OVStage 路徑都改用模擬的 rendering dt。對雙 UR 折箱最直接的價值是讓外部／左右腕部相機在 30、40 或其他非 60 Hz 設定下，motion blur 與 motion-vector 標籤不再用錯時間尺度；DINOv3 本身不吃 motion vector，但任何 temporal consistency、future-latent 或光流輔助監督都會受益。官方 contract tests 為 62 passed、12 skipped；TSF-85 訊號仍要自行依時間戳同步。
- [Fabric frame-view rebuild CUDA 修正](https://github.com/isaac-sim/IsaacLab/commit/595d83eec2427fb307831df1ce5bee64faf9d2e5)：frame view 反覆重建時不再產生新的 Fabric attribute 名稱與 bucket type，而是用 prim-path digest 共用標記並以 reference count 管理。官方在 Isaac Sim 5.1／L40S 的 Bench2Dex 場景從約第 45–53 次重建即 CUDA fault，修正後兩次 100／100 通過；Isaac Sim 6.2 probe 也由第 6 次失敗改善為 300／300。這對 curriculum、domain randomization、相機／場景重建與長時間資料採集很實用，但不改變雙臂避碰、紙箱形變或觸覺物理本身。


## 2026-12-02：Isaac Lab Mimic GPU action batching

- [Mimic action batch device 修正](https://github.com/isaac-sim/IsaacLab/commit/5751730fa1ceb12c19d543a05717a66fe3f8ca19)：`isaaclab_mimic` 的非同步 generation loop 原本在 CPU 建立 action batch；CUDA action 先被複製回 CPU，`env.step` 又搬回 GPU。現在直接以 `env.device` 配置，並保留依 environment ID、包含 out-of-order queue 的指派邏輯。官方的 64 environments × 7-D synthetic CUDA benchmark 從 0.490508 降至 0.310227 ms／global step，500 步中的 CPU-resident batches 從 500 降為 0。這適合雙 UR 折箱的示範擴增與大量並行資料生成，但數字不代表完整物理、渲染、規劃或錄製吞吐量；官方也尚未重跑完整 simulation tests。

## 2026-12-03：Isaac Lab 感測掛載與事件紀錄

- [Ray-caster mounts through shared frame views](https://github.com/isaac-sim/IsaacLab/commit/8cee60b74264f028e21763848a8d4caac11117b4)：ray caster 以既有 mount＋offset 定義，並由 FrameView 追蹤腕部／手掌位姿；修正 clone 後位置錯誤與 miss depth 的 NaN。適合把低成本 depth／距離射線掛在雙 UR 腕部，檢查互相遮擋、箱板距離與接近碰撞。
- [MDP2 tracked tasks and per-occurrence events](https://github.com/isaac-sim/IsaacLab/commit/5fa33d124eec751c6c191b08461940db4375f83f)：可將 `slipped`、`dropped_object`、過壓或雙臂距離過近設為可重複且只追蹤的事件，不改變主任務完成判定。適合比較 ACT、LaWAM／GAWM decoder 或 residual RL 的失敗型態，而不只看最終成功率。
- TSF-85 接法：由壓力矩陣建立 contact／slip／overpressure boolean 或持續時間條件，再映射為 MDP2 Milestone；若要保存原始壓力波形，仍需另外記錄 sensor tensor。

## 2026-12-04 新增／實質更新

- [BiWAM](https://arxiv.org/abs/2612.01138)：以 arm-specific state、cross-arm causal consequence 與同步 action chunk 顯式建模雙臂互相影響。雙 UR 可直接採用「左臂 state／右臂 state＋共同 action history」的資料欄位；幾何碰撞、UR 安全限制與 TSF-85 過壓仍須在模型外獨立執行。官方程式庫目前為空，先作架構與資料契約參考。
- [Isaac Lab native actuator current-state 修正](https://github.com/isaac-sim/IsaacLab/commit/b50d014a5fbf1f06fee96b7760bf4659396e7b20)：PhysX 上的 native actuator 過去可能在 joint ordering 為 identity、且 policy 沒有主動讀 public joint state 時使用上一物理步的舊位置／速度；現在每次計算 effort 前都依 timestamp guard 重新整理。這會直接影響雙臂 PD／network actuator 與 collision rollout 的可信度；官方尚未完成 CUDA GPU regression，導入後應在雙 UR 資產上自行做 fail-before／pass-after 比對。

## 2026-12-05：3 項 Isaac Lab 實質更新

目前研究平台以雙 xArm 為主，逆物流為應用場景，紙箱摺疊／成形仍是核心任務；下列用途也適用雙 UR 移植。日期採 Asia/Taipei。

- [阻抗控制指令修正](https://github.com/isaac-sim/IsaacLab/commit/898c8ac475f272d43ed123ce7481496e17fedd42)（2026-12-04 17:47）：JointImpedance／OperationalSpace controller 不再原地更改呼叫端 command；joint variable_kp 開始正確使用 damping_ratio。已進 main，屬可採用的程式修正；官方通過 6 個 joint 與 20 個純 OSC cases，但完整模擬整合未在本地驗證。可用於紙箱撐板／壓折時調剛度及阻尼的模擬消融，TSF-85 閉迴路映射與 xArm 實機控制仍須自建；set_command 不支援反向傳播。
- [HDF5 完整寫入與 episode 計數修正](https://github.com/isaac-sim/IsaacLab/commit/50bcb167ea2d0d41f59efb2c3e0f906c5dfa9780)（2026-12-04 23:35）：失敗寫入回滾 episode group，成功後才增加計數；explicit／automatic ID 在重新開檔後一致；quaternion 轉換會實體化資料，避免輸出依賴已刪除的 external／virtual source。已進 main，handler 與 recorder 各 8 tests passed。可保護 DINOv3 影像、雙臂 action、TSF-85／wrench 同步示範的採集與轉換，但不提供時間同步，也不是斷電／crash-safe transaction。
- [reset offsets、Newton gravity 與 curriculum 修正](https://github.com/isaac-sim/IsaacLab/commit/b27d0998fdfc71da3ae8f6951338f224a40ed8e2)（2026-12-05 01:41）：use_default_offset 的關節動作在 reset 時讀取更新後預設值，Newton gravity add／scale 不再逐次累積，curriculum 可正確修改 list／tuple 索引欄位。已進 main；完整 Newton／Kit 整合仍待 CI。可讓雙 xArm 起始姿態與課程參數變化真正生效，避免將環境漂移誤認為模型泛化問題；不新增紙箱塑性、觸覺物理或實機驅動。

## 2026-12-06：2 項接觸感測／觀測實質更新

- [Contact filter bodies／cloned paths](https://github.com/isaac-sim/IsaacLab/commit/061fa8bd3be5c2a51e76158bd9c8fcfec62dc47d)（2026-12-06 04:09，臺北）：PhysX／OVPhysX 先解析完整物理 body 路徑再建立 native views，修正 nested 多 body filter 建立失敗或回報零力，並減少 clone sensor 初始化重複查找。**Breaking change**：每個解析後 body 各占一欄；未匹配或非物理目標會在初始化報錯；容器需明列 descendant regex，環境使用 `{ENV_REGEX_NS}`，不能沿用 native `env_*` glob。已進 main；官方 OVPhysX CPU/GPU 37 cases、cloner/USD 21 cases 通過，另有 Isaac Sim 6.2 native CPU/GPU probes。雙 xArm／雙 UR 可用於分辨夾爪—箱板、箱板—桌面與雙臂接觸；對 deformable carton／TSF-85 taxel 壓力仍需另做映射，不能將 net force 當成壓力分布。DINOv3 影像可配對這些接觸標籤，但本修正沒有模型融合程式。
- [FORGE velocity observations](https://github.com/isaac-sim/IsaacLab/commit/6da07f2230f6bab8ab761a25853582ddb135ff4c)（2026-12-06 00:55，臺北）：以連續兩次 noisy pose 而非已被 Factory 更新的真實 pose history 計算 policy 線速度與角速度；修正朝下工具的 XYZW yaw projection 並維持單位 quaternion，critic 保持 simulator 真實速度。已進 main，官方真實兩環境 OVPhysX regression 與 reset／三步 smoke run 通過；**舊 checkpoint 可能需要重訓，沒有證明成功率提高**。可借用於折箱壓折／卡扣的接觸 RL，將 noisy actor observations 與 privileged critic 分離；需自行移植雙 xArm、DINOv3 與 TSF-85 資料，不是所有 Isaac task 的通用速度修正。

## 2026-12-08：2 項實作更新（日期採臺北）

- **物理後端遷移，需修改既有設定**：[移除 isaacsim_physx selector](https://github.com/isaac-sim/IsaacLab/commit/961e1c2e05bef7a0e5e60b3c3118cb89df4510c7)（12/08 02:07）＋[未指定 physics 改用 Newton](https://github.com/isaac-sim/IsaacLab/commit/9be7caf77b8943f055805d6ae271c23b52a0722b)（12/08 04:17）。main 不再接受 isaacsim_physx selector；physx 在有 OvPhysX config 的 task 選 OvPhysX，部分只支援 Isaac Sim 的 task 仍保留 PhysX；SimulationCfg.physics 未設定時改用 Newton。直接明設 PhysxCfg 的程式不因此消失。對雙 xArm／雙 UR 折箱與逆物流，必須固定 backend、solver、版本及接觸參數，不能把引擎切換造成的摩擦、紙箱形變或接觸力差異當成 GAWM／DINOv3／TSF-85 融合效果。已公開／合併，但非完整落地摺箱系統；官方 checklist 的 focused validation 尚未完成，建議先在分支驗證接觸、夾持與回放。
- **Minimal-only OVRTX 降顯存**：[官方提交](https://github.com/isaac-sim/IsaacLab/commit/cc774be292ba07ba899bd2318adaf3098c3350ca)（12/08 08:17）。當場景所有 OVRTX 相機均可在啟動前解析為 Minimal，且沒有 lidar／OVXR 等其他 consumer 時，啟動就關閉未使用的 RT2／PT，不再只切相機模式而保留引擎預留記憶體；巢狀 TacSL camera 也納入判斷。RTX 6000 Ada 的兩個官方單環境案例節省約 2.03 GiB peak，4096-env 案例節省 2.46–3.57 GiB，不能保證雙 xArm 高解析多視角相同收益。可為外部／雙腕 DINOv3 影像與觸覺模擬騰出顯存；需相容 OVRTX GPU 環境，不需新資料。已進 main，尚未 backport；Minimal-only 啟動後新增 RT2 camera 會警告並降為 Minimal，與 OVXR 同程序切換另有限制。深讀優先於一般渲染新聞，但只適用 Minimal 場景，不改善 TSF-85 校正或紙箱物理。

## 2026-12-09：3 項 Isaac Lab 時序／資料品質修正

日期採 Asia/Taipei；以下均為已合併 main 的程式修正，不是新論文，也不代表穩定版已包含或本次已在雙 xArm 實測。

- [隨機延遲觀測順序修正](https://github.com/isaac-sim/IsaacLab/commit/1861c351c28c4caa9b121d26992b0d1ad616d9d4)（2026-12-08 10:17）：delay_hold_prob < 1 時 applied lag 每次最多增加一步，避免新輸入反而讀到比上一筆更舊的觀測；預設 1.0 不變，set_time_lag 仍立即套用。官方 lags 1–6、4096 environments 的測試將倒退讀值率降至 0%，但低 hold probability 的平均延遲也變短，消融須記錄實際延遲分布。可用於雙 xArm／雙 UR 的外部與腕部 DINOv3、TSF-85／wrench 不同延遲的模擬壓力測試；不提供硬體時間同步，也非所有亂序封包模型。需既有 Isaac Lab 環境與帶時間戳的序列，不需新硬體。值得深讀延遲模型與測試。
- [reset 後才拍攝與錄製](https://github.com/isaac-sim/IsaacLab/commit/d6a9cd40bb6684f38680f5623eec0edf46a92472)（2026-12-08 08:45）：統一 reset → forward → render，避免新機器人／箱板 state 配上舊畫面；凍結 camera pose 在 reset 後首次 capture 更新，保留明確 pose override，且不額外推進 actuator command。官方 rebased head 的 70 個 focused tests 通過，含 GPU camera；完整 CI 的已完成結果對應較早 head，Kit／OVStage jobs 曾跳過。適合 DINOv3＋action chunk＋接觸標籤示範錄製；需 GPU 模擬及相機／recording 設定，不需新資料。腕部移動相機不能因此關閉連續 pose 更新。值得優先採用並測試 partial reset、箱板重定位與首幀對齊。
- [物理時鐘與 MPM overflow 檢查](https://github.com/isaac-sim/IsaacLab/commit/e51928545890336b364a70ac7a7faa7693b03ac4)（2026-12-08 17:04）：改計實際完成的 physics steps，而非 sim.step 呼叫數；修正 Newton folded-decimation 計數、idle step 及 PhysX simulation time；eager MPM 也檢查 sparse-grid overflow。官方 21 個 MDP2 tasks 通過，完整 suite 與 PhysX／Kit environment tests 未在當地執行。可讓折箱 future horizon、DINOv3 影像與接觸訊號使用一致模擬時間；TSF-85 實機時間戳仍須自建。需既有模擬、固定 dt／decimation 設定，不需新感測器。自訂 PhysicsManager 的 step／after_replay 必須回傳積分步數，屬介面 breaking change。用 Newton／自訂 backend 時值得深讀；這不新增紙箱塑性或損傷模型。

## 2026-12-10：新增 3 篇接觸學習／部署評估論文

核對日期：2026-12-10。三篇均列入 arXiv 2026-12-09 cs.RO 公告；v1 提交為 2026-12-08 UTC（臺北為 12-09），不是 12-10 才發表。均未在既有 master／CSV 收錄。研究用途為移植建議，不表示作者已驗證雙臂紙箱折疊。

### 110｜VLA-HIL：Hardware-Aware Closed-Loop Evaluation

- 原始來源：[論文](https://arxiv.org/abs/2612.13613)、[全文](https://arxiv.org/html/2612.13613v1)、[作者提供的匿名程式庫](https://anonymous.4open.science/r/VLA_HIL-4886/)。v1：2026-12-08 18:04:42 UTC／12-09 02:04 臺北。
- 新意：將真實推論板接到 Isaac Sim 閉迴路，同時量測延遲、能耗、成功率、平滑度與碰撞，而不是只比模型 FPS。HTTP/JSON 傳送影像與關節 state；區分等待推論的同步模式與物理繼續前進的非同步模式。
- 公開狀態：論文公開且作者提供匿名原始碼連結；本次頁面無可讀檔案內容，未核實安裝、訓練、checkpoint 或腳本完整性，因此不標為可直接執行。
- 硬體與資料：原文 Isaac Sim 6.0、單 Franka Panda、SmolVLA、Orin NX 及 RTX 5090，80 組腳本示範轉 LeRobot；不是雙 xArm 或紙箱 benchmark。沿用原配置需能跑 Isaac Sim 的主機、實體推論板與網路；原理可先套到現有主機與板端，不必購買同型號。
- 研究用途：雙 xArm／雙 UR 折箱可以相同相機、示範與政策比較桌機與板端，量測端到端 observation age、action queue、掉幀、過壓與雙臂碰撞；TSF-85 應額外保留快速本地安全迴路。論文 inference latency 排除通訊，部署需另外計算；接觸監測不是政策輸入，也不提供安全保證。Thor／5080／TensorRT 效益須另實測，本文無直接結論。
- 深讀：近期要做板端部署則值得先看系統圖與執行排程；若目前只訓練，優先度低於前兩篇。


## 2026-12-11：3 項新增／官方實質更新

核對日期：2026-12-11。以 arXiv 新公告與官方程式更新判斷新鮮度，以下 v1 提交日不等於本次收錄日。已比對 master_index.md 與 references.csv 去重。研究用途屬移植建議，不表示作者已完成雙 xArm／雙 UR 紙箱折疊。

### 112｜PRESAGE：Predictive RErouting for Safe Action GEneration

- 原始連結：[論文](https://arxiv.org/abs/2612.14886)、[官方專案與失敗案例](https://gabrielpeixoto-cvai.github.io/en/projects/presage/)。v1：2026-12-09 12:27 UTC／臺北 12-09 20:27。
- 新意：在 frozen diffusion／flow／VLA 外加不重訓的 CBF／MPC safety layer，使用全臂與被搬運物的 capsule 距離和障礙運動預測，讓軌跡繞開障礙，不只保護 TCP 或遇障停車；可在生成、執行或兩者加入約束。
- 公開狀態：論文、專案圖表與影片公開；未核實到官方可下載程式、資料、設定或 checkpoints，不標可直接跑。
- 所需資料／硬體：現有政策輸出、關節 state、運動學／連桿與被夾物幾何、障礙位姿與速度、能及時求解的控制主機；實機原文為 Realman＋D435 proof of concept，非雙 xArm／UR 紙箱實測。Isaac 先用 ground truth，再加入深度遮擋與延遲。
- 具體用途：為雙 xArm／雙 UR 的 ACT／GAWM decoder 外加全臂安全層，先將另一臂與夾持紙箱作移動幾何對象；雙臂共同搬折不能簡化成互相獨立逃避，還需共同支撐／接觸許可／變形包絡。DINOv3 不能單獨提供具公尺尺度的安全距離；TSF-85 可另作過壓／滑移限幅，但本文未提供該融合。
- 重要限制：官方明列感知誤差、高速障礙、多重約束不可行與控制延遲下仍會碰撞，不能視為無條件安全保證。紙箱—夾爪的預期接觸與臂間禁止碰撞須分開定義。
- 深讀：高優先，先讀全臂 geometry／execution filter 及 perception failure cases；不必先啃 56 頁全部推導。


## 2026-12-12：3 篇新收錄（arXiv 12-11 公告）

核對日期：2026-12-12。以下 v1 均於 2026-12-10 UTC 提交、列入 12-11 cs.RO 公告；提交時間不等於本次收錄時間。已比對 master／CSV 去重。用途為雙 xArm／雙 UR 紙箱折疊與逆物流的移植建議，非作者已驗證該任務。

### 114｜CodeScaff：從腳本到能恢復的雙臂視覺政策

- 原始連結：[論文](https://arxiv.org/abs/2612.16912)、[專案](https://123qwedsa123.github.io/CodeScaff/)、[程式](https://github.com/123qwedsa123/CodeScaff)、[最小流程](https://github.com/123qwedsa123/CodeScaff/blob/main/examples/reach_push_arm/run_end_to_end.py)。v1：2026-12-10 15:17:10 UTC／臺北 12-10 23:17。
- 新意：腳本不是最終控制器，而是成功中間狀態與探索提示；critic 認為腳本 action 優於 actor 時才模仿。先學 state-based RL teacher，再由多相機視覺 BC 與 teacher DAgger 修正學生。不是只在 BC 輸出上加 residual RL，也不是無條件認為腳本正確。
- 公開狀態：可執行框架與最小範例已公開，核實存在 trainer.py、dagger.py、policy.py、generic_bimanual.yaml 與具實作的 end-to-end 3-DoF pushing demo。本次未安裝或實跑。公開倉庫不含論文機器人的專有模型、標定、硬體驅動；不能等同完整復現論文雙臂真機。
- 所需資料／硬體：先跑最小 MuJoCo CPU/GPU 範例；移植需自備雙 xArm／UR 的 URDF/MJCF、joint/action/camera 定義、TaskHooks、reward/success/reset 與初始 scaffold。論文用 MuJoCo Warp 物理與 Isaac Sim 影像，不是現成 Isaac Lab 全流程。README 的最小測試耗時不代表訓練雙臂任務成本。
- 具體用途：把折箱的撐板、翻板、壓折寫成初始 scaffold，再用滑移、初始偏差與接觸擾動學恢復；teacher corrections 補足 BC 沒見過的狀態。DINOv3 encoder 與 TSF-85 觀測／獎勵需自建整合；訓練要隔離 train/exam starts。紙箱彈塑性不準時，RL 也可能學到錯的 simulator 接觸。
- 深讀：最高優先，先看 Q-filter、reverse curriculum、DAgger 與 data/deploy contract，再從 minimal demo 驗證管線，不直接啟動大規模折箱訓練。


## 2026-12-13：3 項官方實質更新（非新增論文）

日期採 Asia/Taipei。本次僅更新既有 TouchCompass（108）及 Isaac Lab（45），不新增重複文獻 ID。本次為官方原始碼／文件靜態查核，未在實機或 GPU 執行。

### 3｜Isaac Lab：顯式 Newton 接觸／約束容量溢位監測

- 更新：2026-12-12 09:22，[官方提交](https://github.com/isaac-sim/IsaacLab/commit/b47385e31eae16db7cf3e233418be542d632dd7b)。
- 新意：由 debug hooks 改成 NewtonCfg.monitors，MJWarpOverflowMonitorCfg 可 warn 或 raise，保留每個 substep 的 overflow，即使最後 substep 看似正常仍會回報，支援 CUDA graph。預設每 100 physics steps 回報，非逐步即時中止；可調 interval。
- 公開程度：已合併 main、有實作與 real-GPU eager/replay regression；官方 135 Newton physics tests 通過（較早擴大測試312），本修訂延遲成本未重測。MJWarp overflow monitor 限 GPU MJWarp；MPM sparse-grid 必要檢查仍是另一條 completion check，不能混稱 MPM 接觸監測。
- 具體用途：雙 xArm／UR 同時壓住箱板、桌面和夾爪接觸變多時，避免 buffer 容量不足產生不可信的動力學軌跡卻被收入 DINOv3／action／觸覺訓練資料。資料採集驗證可設 action=raise、interval=1，並自建失敗 episode 標記／隔離；沒有提供自動資料回滾，也不是防撞或 TSF-85 過壓保護。
- 所需：GPU MJWarp 模擬、不需新硬體或模型資料。自訂 solver 的 check_step(debug) 改為 check_step()，diagnostic_kinds／init_diagnostics 移除，debug_mode deprecated；需遷移自訂擴充。
- 深讀：跑大量並行接觸資料時值得；先固定容量與監測設定，再比較 GAWM／LaWAM 成功率，避免將 solver overflow 誤認為模型失敗。


## 2026-12-14：2 項官方實質更新（非新增論文）

核對既有 master／CSV 與 12-13 日報後，只收錄兩項 12-13 下午合併、前報未收錄的實作更新，不以舊論文湊數。日期採 Asia/Taipei；研究用途是移植建議，不表示已驗證雙 xArm／雙 UR 紙箱摺疊。本次為靜態查核。arXiv cs.RO recent 本次最新公告仍為 12-11；TouchCompass 僅 BibTeX 格式調整不另收錄。

### 1｜Isaac Lab／Newton：直接從 USD 讀取吸盤配置

- 更新：2026-12-13 14:29（臺北）；[官方提交](https://github.com/isaac-sim/IsaacLab/commit/356ed16b8f183862b580468c61b37e659ebc14f9)。
- 核心變更：SurfaceGripperCfg.prim_path 可直接選 IsaacSurfaceGripper prim，從 attachmentPoints 取得每個吸盤的所在剛體、位置與朝向，不再手抄 tool_offset；吸盤 attachment joints 不再被當成機器人的額外平行關節匯入。每杯仍以四 pads 近似，多杯共享工具的 seal gains／force limits，不能把加杯數當成自動加總吸力。
- 公開狀態：可採用的 main 程式與測試，非僅公告；本次靜態核對，未安裝或實跑。官方 UR10 長／短吸盤作 60 zero-action steps，另有兩杯 acquire/lift/release/reset 測試；9 杯示範的 56/56 方塊成功是和另一 PR #9625 本地合併後結果，不能視為此提交單獨具備完整示範。
- 具體用途：雙 xArm／雙 UR 逆物流若考慮一臂吸取、一臂扶持，可先驗證吸盤 TCP／法向、吸取—搬運—放開資料契約，再同步記錄外部／腕部 RGB 供 DINOv3。TSF-85 可裝在另一臂的夾持／支撐接觸處，但需要自建介面、標定與時間同步，本文沒有觸覺融合。
- 限制：目前 payload 必須是只有一個 box collider 的剛體；不能直接用於柔性箱板、多 collider 紙箱、摺痕附近漏氣或真空氣路建模，也不提供雙臂協調／避碰。不同 environments 的杯布局必須一致。
- 所需：相容 Isaac Lab main／Newton、正確 author 的 USD suction prim 與 attachment joints；模擬不需新感測器。真機才需吸盤與真空裝置及負壓／拉脫校正資料，不建議只為此更新購買。
- 深讀：若要研究吸取式拆箱／回收搬運，值得先讀配置與測試；若目前純二指夾爪壓折，先收藏即可。

## 2026-12-15：2篇新收錄＋1項官方實質更新

已比對master／CSV及前報去重。論文日期分別保留v1提交與arXiv公告日，不把首度收錄當成發表；日期以臺北為準。研究用途是移植建議，不代表作者已完成紙箱任務。

### 117｜CollaParte／Fermata：讓操作臂真正等到合作臂準備好

- 原始連結：[論文](https://arxiv.org/abs/2612.17541)、[全文](https://arxiv.org/html/2612.17541v1)、[官方專案](https://worv-ai.github.io/collaparte/)、[程式](https://github.com/worv-ai/collaparte)、[使用指南](https://github.com/worv-ai/collaparte/blob/main/docs/USAGE.md)。v1：2026-12-10 19:00:04 UTC／12-11 03:00 臺北；列於 12-14 arXiv 新公告，本次 12-15 首次收錄，不是今天才提交。
- 核心新意：將雙臂示範拆為學習控制的左臂與獨立右臂，僅改右臂暫停／速度，發現 action chunk 在等待期間已包含後續出發動作，讓政策猜時間而非等待觀察到的 cue。Fermata-hold 改寫等待目標為保持姿態，mask 排除出發段 loss，gate 則在推論時判斷等待；hold／mask 配合短 prefix 與重新觀測。
- 公開狀態：採集、訓練、配置與評估程式有實作；核實 scripts/train.py、fermata/policies/dp.py 的資料集、masked loss、optimizer 和訓練入口，不是 README 占位。官方指南列 HF eval/assets/corpora 及各 policy checkpoints；本次 HF tree 讀取失敗，權重／資產實際檔案未獨立核實，因此不宣稱端到端已可直接重現。未安裝或實跑。
- 具體用途：雙 xArm／雙 UR 折箱的「先抓牢／先撐穩，再翻板／放手」可標註 wait 與 ready cue，注入 1–2 s、8–16 s 暫停和速度改變，測是否提早失去支撐。若目前承載臂固定，先測支撐建立／解除的條件等待，不必硬套活動 partner benchmark。DINOv3 可保留原 encoder，先改 action targets；TSF-85 穩定接觸可作自建 ready cue，但不是論文原生觸覺模組，也不能只憑有壓力判成功。
- 所需資料／硬體：同步雙臂 state/action、頭部／腕部 RGB 與 wait 標籤；真機標籤由人工標註。官方為 SAPIEN＋RoboTwin/Fabrica、實機 YAM，非 Isaac／xArm。sim Python3.10、train Python3.12；原 pi0.5 recipe 7–8 GPU，DP 1 GPU，FastWAM16／VPP2 32，不能認為單張4080S可重訓全部。先在小型既有政策做目標改寫消融。
- 證據與限制：三個真機任務各50示範，8s暫停平均成功22%→50%；不是紙箱實驗。hold 可能傷害原速／更快partner表現，不能一律延長等待。模擬在推論期間暫停、真機推論時保持姿態，未涵蓋完整即時延遲；仍需碰撞與力／壓力獨立限制。
- 深讀：今天最高優先，先看 action leakage 圖、Fermata target 處理與限制，能先改資料與執行規則，不必先啃大型WAM。

### 3｜Isaac Lab：公開觀測歷史布局與動作名稱

- 更新：2026-12-15 08:08:53（臺北）；[官方提交](https://github.com/isaac-sim/IsaacLab/commit/cbad65e5eb08d2d4f72da08f2abf08d8663aed85)。
- 核心變更：ObservationManager.group_obs_term_layout 提供各term與歷史樣本在輸出tensor的索引；ActionTerm.action_names提供已解析的關節／腱／座標名稱，未命名term回傳None。也修正time-major history下get_active_iterable_terms可能讀到其他term值。
- 公開狀態：已合併main的程式與測試，不是新模型；觀測、action及LEAPP相關tests官方回報通過，本次靜態核實diff，未實跑，不代表穩定版已包含。
- 具體用途：建立雙xArm／雙UR的observation/action schema，核對左／右關節順序、DINOv3特徵、TSF-85歷史及wrench是否放對位置；可寫自動測試，避免「tensor長度對，但欄位或歷史順序錯」。它不提供硬體時間同步、單位換算、左右臂名稱唯一化或安全控制；自訂term仍需明確命名。
- 所需：既有Isaac Lab manager-based環境與自訂觀測／動作terms；無需新資料、感測器或checkpoint。勿將layout索引本身當成感測時間戳。
- 深讀：正在整合多模態資料或部署decoder時值得立刻讀範例；比重寫模型更適合作為管線正確性測試。先用人工可辨識的欄位數值與兩步history做round-trip assertion。

## 2026-12-22：三篇摺盒相關研究與一項模擬更新

### 130｜[CTR：雙臂學條件，不只學秒數](https://arxiv.org/abs/2610.26507v3)

v3 2026-12-18 12:26 UTC；12/21 arXiv 公告。[官方程式](https://github.com/MINT-SJTU/CTR)。[專案](https://mint-sjtu.github.io/CTR/)。保留任務先決條件，重排兩手可獨立完成的片段；原文一項真機任務跨六種起始進度的平均成功率由 77.8% 到 92.3%。官方程式公開真機資料重排，不含策略訓練或 RoboTwin 評估。用雙 xArm／雙 UR 同步外部／腕部 RGB、動作狀態、URDF 與階段標註，先用 DINOv3＋ACT 比較固定時序和變速／停頓資料。右臂 TSF-85 的穩定接觸可作自訂標記，仍不可把實際推折接觸片段任意錯開。優先深讀，能和 Fermata 的執行期開始門檻分開做對照。

## 2026-12-23：雙臂接觸、候選動作與觸覺校正

### 134｜[雙臂接觸：刻意錄外觀看不出的阻力差](https://arxiv.org/abs/2612.32913)

v1 2026-12-20 06:01 UTC；12/22 arXiv 公告。[官方專案](https://force-regime.github.io/Force-Regime/)。雙臂拔塞用同外觀、不同阻力，ACT 在原任務從高阻力轉低比反向可靠，等量資料混入少量高阻力也有效。不要把高阻力解讀成加大推力；摺盒可用相近外觀但不同折痕剛度或扣槽鬆緊的紙盒，固定安全力限與總示範量，錄同步 DINOv3 RGB、雙臂狀態、左臂力矩和右臂 TSF-85，測相同外觀下是否穩定扣入。值得優先讀固定資料預算對照；有官網展示，未核實程式／資料。

## 2026-12-24：虛擬觸覺、觸覺編碼與中途恢復

### 140｜[微滑不等於快掉：分開標註擾動與失敗](https://arxiv.org/abs/2612.25707v2)

v2 12/21 UTC 修訂、12/22 臺北；12/23 arXiv 公告。v2 增加多種子模擬及低誤報評估。把正常微滑納入負樣本後，單靠剪力延遲門檻辨識力明顯下降；腕部訊號融合需一起看實際誤報率。雙 xArm／雙 UR 扶盒時分開錄正常彈性形變、小移但仍穩、真正鬆脫，同步校正 TSF-85、臂狀態和 RGB；若 TSF-85 未驗證剪力訊號，不可直接套用剪力門檻。值得讀評估設定；結果來自模擬，未核實官方程式或資料。

## 2026-12-25：插入重試、閉迴路觸覺與跨視角預測

### 141｜[LATCH：在模擬製造卡住，再示範怎麼救](https://arxiv.org/abs/2612.38887)

v1 2026-12/23 11:36 UTC；12/24 arXiv 公告。[官方專案](https://yongmyeong0225.github.io/latch/)。論文公開；專案頁占位，未核實程式、資料或權重。Newton 模擬柔性線材與卡扣，將少量真機扣入力曲線及感測噪聲加進模擬，生成正常插入與退開重試。從預設失敗狀態出發，真機對照由 1/15 到 15/15；非紙盒驗證。值得先讀 §III-B/C：用 Isaac／Newton 生成頂槽、歪插及退回重新對準，把故意造成失敗的命令排除於模仿標籤。需雙 xArm／雙 UR 紙盒場景、同步外部／腕部 RGB、雙臂狀態、少量真機力曲線；原法用 DINOv2 與夾爪力感測，DINOv3、TSF-85 支撐訊號及插入側力矩均需自接與校正。

## 2026-12-26：接觸力控制、動作段延遲與雙臂整合

### 149｜[xArm ROS 2：雙臂、相機與 TF 分流](https://github.com/xArm-Developer/xarm_ros2/commit/e4c0ffd91f9827cd901bef3cd8025fdc97a22684)

官方提交臺北 2026-12-24 16:49。官方 Humble 分支程式公開；未實跑。[官方程式](https://github.com/xArm-Developer/xarm_ros2)。把 namespace 傳到雙臂啟動、控制器、MoveIt／TF 和部分 Gazebo 相機路徑。需 ROS 2 Humble、兩臂及各自相機／感測 topic；先在模擬或唯讀錄製驗證左右關節、腕部影像與 TSF-85 日誌不串台，再供 DINOv3／LaWAM 訓練。外接觸覺與硬體時間同步仍需自行配置，未新增雙臂避碰能力；不適用雙 UR 驅動。用 Humble 值得看啟動差異。

### 150｜[Isaac Lab：用零件路徑區分同名連桿](https://github.com/isaac-sim/IsaacLab/commit/2fa6806ba3b2e90c69406acd766c3d863a1e8358)

官方提交臺北 2026-12-25 09:09。官方 main 程式及測試公開；未實跑。[官方程式](https://github.com/isaac-sim/IsaacLab)。Asset-relative body paths 區分手臂與夾爪的同名 base_link，涉及查找、排序與匯出；官方以 UR10e＋Robotiq 2F-85 驗證，不是 TSF-85 或雙 UR 完整場景。雙 xArm／雙 UR 若 USD 依短名或 OVPhysX 自動後綴掛腕部相機／接觸感測或查詢碰撞連桿，先用 body_paths 核對對象，再重播同一段資料。需要現有 USD 與相容 Isaac Lab main；屬破壞性改動，未核實回補正式版，不等於改善物理或防碰撞。命名重複時值得讀遷移說明。

## 2026-12-27：一項接觸模擬實作更新

### 151｜[NablaEngine 1.1.0：並行測不同摩擦與接觸條件](https://github.com/sailab-ai/NablaEngine/releases/tag/v1.1.0)

官方原始碼與 PyPI 套件公開；未實跑。[PyPI 版本](https://pypi.org/project/nablaengine/1.1.0/)。2026-12-26 正式發布。新增每個模擬環境獨立的摩擦、接觸參數與物件幾何；可在同一場景並行比較多組條件。官方整段軌跡加速測在手內重定位，不是雙臂摺盒成績。對雙 xArm 6／雙 UR 折飛機盒，先把右臂支撐板與左臂插舌區簡化成剛體，掃摩擦和抓持初始偏差，找出易滑或頂槽的組合；再回 Isaac 驗證紙板變形與相機遮擋，必要時用實測 TSF-85 確認支撐接觸。需相容的 MuJoCo 模型、碰撞幾何與接觸參數；Linux 路徑需 Python 3.12、NVIDIA GPU 與 CUDA 12.x。這不是 Isaac Lab 外掛、紙板折痕模型或 TSF-85 模擬器，不必重訓 DINOv3／LaWAM。若要大量做接觸參數掃描，值得看〈Manipulation scenes〉；若卡在折痕與回彈，暫不必換模擬器。

## 2026-12-29：動作模型對照與腕部相機資料檢查

### 153｜[Isaac Lab：相機輸出設定與相機／XR 後端更新](https://github.com/isaac-sim/IsaacLab/commit/2a457ecc6e9e56312e4c79c12193c3fc87339b34)

2026-12-28 16:16／19:04（臺北）。官方 main 程式及測試公開；未實跑、未核實回補正式版。[共用 OVRTX／OVXR 後端提交](https://github.com/isaac-sim/IsaacLab/commit/bf65dbd84fd2878202c9e8ae15aaf533f3662f91)。純深度等無色彩輸出預設改走 Minimal；含 RGB 的請求維持即時路徑追蹤預設。相機用結構化設定覆寫；相機與 XR 共用原生啟動和 GPU 選擇機制，但保留各自場景資源。用相容 RTX GPU、Isaac Lab main 與既有雙 xArm／雙 UR USD，讓外部 RGB 供 DINOv3、腕部深度作插舌遮擋標註，固定解析度與相機標定比較單視角／雙視角。用 OVXR 錄製時回歸檢查視角與渲染表現；對 TSF-85 接觸真值及時間同步無直接改動。要錄影像或深度資料才值得讀相機設定與遷移。

### 154｜[Isaac Lab Viser：同時看 3D 場景和指定腕部相機](https://github.com/isaac-sim/IsaacLab/commit/c733f33aa4e9f39c42fb071dda385e2e8be53fda)

2026-12-29 06:16（臺北）。官方 main 程式及測試公開；未實跑。Viser 側欄用選單切換場景相機與平行環境，保留 3D 場景；瀏覽器連線時只讀選中的相機，預覽上限 10 Hz。需 Isaac Lab main、Viser 瀏覽器客戶端與已掛載的外部／腕部相機。用雙 xArm／雙 UR 同一個回合目視檢查右臂扶板有沒有擋住左側插舌，以及 DINOv3 是否拿到預期視角。這不是多路錄製、相機標定或 TSF-85 時戳同步工具。值得看使用說明；不用深讀後端。

## 2026-12-31：夾爪事件稽核、雙臂接段與接觸修正

### 158｜[Idle-Frame Removal Can Erase Gripper Events](https://arxiv.org/abs/2612.46019)

v1 提交：2026-12-29 14:19（臺北）；arXiv 12/30 公告。審核程式與實驗紀錄公開；無相機影像，未實跑。[官方程式與紀錄](https://github.com/Xinleilijonathan/gripper-cut-audit)。剪靜止片段可能剪掉夾爪事件。以原始與裁剪版回放對照，原文堆疊資料有 49% 事件貼近斷點或被剪掉，不裁剪重匯後是 5.6%。雙 xArm／雙 UR 保留同共用時間軸的雙臂夾爪、關節、DINOv3 RGB 和 TSF-85 開始接觸訊號；分別稽核定位臂扶穩、操作臂開始及重試等待。官方腳本需 LeRobot v3、Python／pyarrow、分段表，並需分別指定夾爪欄位和門檻；TSF-85 擴充自做。先讀資料稽核，無須重訓。

### 159｜[Resume, Don't Restart: Replanning without Progress Regression in Action-Chunked Robot Policies](https://arxiv.org/abs/2612.46317)

v1 提交：2026-12-29 17:56（臺北）；arXiv 12/30 公告。論文公開；未核實官方程式或權重。命令已送出但實際位置仍落後，重規劃可能把同一段動作再做一遍。ChunkResume 對齊新舊動作段，從對應目前指令的位置接續，不用重訓；七項雙臂模擬任務涵蓋 ACT、π0、π0.5。雙 xArm／雙 UR 可先在 Isaac 或離線固定 LaWAM，錄雙臂已送命令、實測關節、影像時間戳和 TSF-85 事件，比較正常動作段是否重播、扣入率與延遲；如果 TSF-85／力矩報卡舌，需另走恢復流程，不能將物理卡住誤判為純延遲。優先讀執行層與真機評估。

## 2026-12-31 回溯補登：9–12 月雙臂失敗偵測與恢復

本次為回溯補登，非當日新作；日期為 arXiv UTC，未特別列年份者為 2026 年。162–169 為期間內首發或有版本修訂，170–171 為區間外既有對照。不重建或改寫舊日報。雙臂摺紙盒與逆物流是遷移建議，不是原論文實證。

### 162｜[LIBERO-RECOVER](https://arxiv.org/abs/2609.05178)

09-04 v1；11-03 v4（UTC）。論文、評估程式與資料入口公開；未實跑。[官方程式](https://github.com/liulin815/LIBERO-Recovery)。[作者專案](https://liulin815.github.io/LIBERO-Recovery/)。從已發生的失敗狀態開始測，區分重試、動作調整、物件狀態恢復及環境恢復。論文為 LIBERO 模擬，不是雙 xArm 實證。摺盒可依頂槽、扶持滑脫、紙板狀態改變分層；逆物流另按抓空、物件位移、遮擋分層。需可重現的失敗起點、軌跡與完成標籤；分開算初次成功與失敗後完成。優先讀評估協議。

### 164｜[FAR: Failure-Aware Retry](https://arxiv.org/abs/2607.01111)

07-01 v1；10-07 v2；12-30 v3（UTC）。官方原始碼與專案頁公開；未實跑。[官方程式](https://github.com/Hoar012/FAR)。[作者專案](https://hoar012.github.io/FAR-Project/)。重試時用之前的失敗訊號調整動作偏好，再局部探索；原文評估擴散策略的模擬與真機，不是雙臂摺盒。以固定重試預算比原樣重試、失敗記憶＋換招；記錄原動作、接觸後結果與改動是否有效。它處理已知失敗後怎麼改，不等於通用的失敗偵測器。優先讀方法及重試成本。

### 165｜[Which Hand Was Late?](https://arxiv.org/abs/2610.37533)

10-27 v1（UTC）。論文公開；官方程式與資料未核實。雙臂工具模擬分離滑脫、兩臂時序、施力不足及複合失敗；單手訊號未必能辨認是哪隻手晚到。摺盒需同步兩臂位姿、夾爪和接觸訊號，對照扶持慢、另一臂早動、接觸不足；無法從被動觀察區分時標記未知，不強迫二選一。優先讀診斷訊號與複合失敗。

### 166｜[OopsieRecover](https://arxiv.org/abs/2611.08462)

11-05 v1（UTC）。論文和作者展示公開；程式與權重未核實。[作者專案](https://robin-lab.cs.utexas.edu/oopsierecover/)。從少量校正示範推斷修正意圖，以空間表示和條件代價引導 VLA 避開不良動作。原文六項任務；不是只靠成功示範的偵測器。摺盒可標記退開和對準的空間目標，逆物流可標記換抓點與避開阻擋區域。需少量校正示範與物件定位；測修正能否跨紙盒尺寸或物件姿態。

### 167｜[VLAs Execute, Code Recovers](https://arxiv.org/abs/2611.32245)

11-24 v1；11-26 v2（UTC）。論文公開；官方程式未核實。以 3D 技能活動範圍辨識阻擋、以程式尋安全配置，再交回凍結的 π₀.₅，證據主要來自 LIBERO 模擬。逆物流可做 RGB-D 障礙清除與達位檢查；摺盒先在幾何與接觸狀態可辨識時比較重新對準。需要標定 RGB-D、技能運動範圍與可達性檢查；紙板局部變形仍需另驗證。

### 169｜[PLAMI](https://arxiv.org/abs/2612.19034)

12-11 v1（UTC）。論文與官方程式公開；未實跑。[官方程式](https://github.com/sarapieri/plami)。[作者專案](https://www.di.ens.fr/willow/research/plami/)。由代理監看凍結 VLA，將執行摘要用於決定重試或局部直接修正；證據含模擬及單 UR5 真機。雙臂先定義輸出故障事件、重試次數、未達條件及驗證回報，讓代理只選恢復策略而非直接產生高頻雙臂控制。值得讀執行回報與介入消融。

## 2027-01-01：失敗介入、連鎖故障與恢復驗證

### 172｜[Interject: Measuring the Value of Interrupting a Robot Policy](https://arxiv.org/abs/2612.48327)

v1 2026-12-30 20:10（臺北）。官方程式及資料入口公開；未實跑。[官方程式](https://github.com/modaxiansheng/Interject)。[作者專案](https://modaxiansheng.github.io/Interject-Project/)。在同一狀態配對比較不介入與允許重置／修正，把救回和誤打斷分開算。LIBERO-PRO 模擬中，停滯點原策略有 74% 失敗，夾爪重新定位的效果仍為 −2.4 個百分點（區間 −8.3 至 +4.2），不能斷言有益或有害。雙 xArm／Isaac 先用同一初始狀態與種子，錄雙臂命令、相對位姿、影像及可選觸覺，對照自然等待、原樣重試與換抓點。規則基線不改動作頭；量救回、誤介入及惡化。

### 173｜[RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps](https://arxiv.org/abs/2612.47970)

v1 2026-12-30 16:05（臺北）。官方評估程式庫公開；未實跑。[官方程式](https://github.com/FudanCVL/RoboMurphy)。Isaac Sim 5.1 的 101 個雙臂任務、202 個場景，以有陷阱與無陷阱配對；四個完整受測模型平均由單陷阱 64.4% 降到四陷阱 27.0%。是模擬基準，不是新恢復策略。雙 xArm 可先配對正常／單故障／連鎖故障，例如抓空後換抓點，接著驗證抬起時物件有否跟隨；需場景、動作介面、觀測和可重現成功判準，不必重訓即可設計評測。

### 174｜[TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation](https://arxiv.org/abs/2612.47800)

v1 2026-12-30 13:34（臺北）。論文與作者專案材料可檢閱；完整程式與資料下載未核實。[作者專案](https://tower-benchmark.com/)。提供雙臂積木真機與模擬評測，把任務進度及結構擾動和最終成敗分開；960 次人工評分執行中，二元成功率為零的情境仍見 11.9%–77.5% 部分進度。非故障恢復控制器。摺盒可分開標註插深增加與箱體移位，逆物流分開標註物件抬起和鄰件擾動。需標定 RGB-D、階段／幾何事件標籤，接觸難看清時可另用已校正觸覺；指標可先手工算，不必重訓。

## 2027-01-02：重試換招、事件進度與失敗負例

### 176｜[RecoverScope: Physical-State Scoped Skill Recovery for Robot-Use Agents](https://arxiv.org/abs/2612.49571)

v1 2026-12-31 09:55（臺北）。論文公開；官方 repo 標示程式待發布。[官方資源](https://github.com/Jq-F/RecoverScope)。先在相同失敗檢查點配對測原樣重試與候選恢復，排除會惡化的狀態，再由三態驗證器判斷已抓住、確認抓空或無法判定。跨模型 RoboCasa 開頂任務成功率 40.0%，固定重試 29.3%；另有單臂 Franka 40/45 真機試驗。原法不微調 VLM、但需開發任務的配對試驗。雙 xArm 可用同步 RGB-D、夾爪／物件相對位姿和觸覺做抓空後換方向的可用條件；抬物驗證後才翻轉。

### 177｜[RoboMME-Tempo: Benchmarking and Mitigating Temporal Shortcuts in Robotic Memory](https://arxiv.org/abs/2612.50651)

v1 2026-12-31 23:04（臺北）。論文公開；未核實官方程式或資料。用固定事件順序但擾動速度與等待時間，測狀態記憶是否偷看時鐘。兩幀視覺判定器依事件更新階段圖；16 項模擬任務、17 種時序條件，受擾動時 π₀.₅ 對照 31.86%→64.39%。不是恢復控制器。摺盒可固定主策略，先用同步影像、雙臂位置與接觸標記，比正常扶板等待、同一抓法重播與確實插得更深三組。
