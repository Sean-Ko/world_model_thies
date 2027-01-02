# 文獻與實作總索引

最後核對：2026-12-13。排序以目前研究價值為主，不代表論文品質排名。

| ID | 年份 | 論文／資源 | 分類 | 公開狀態 | 對雙臂折箱的用途 |
|---:|:---:|---|---|---|---|
| 01 | 2025 | [DINOv3](https://arxiv.org/abs/2508.10104) | 視覺表徵 | 可直接使用模型／程式 | 折痕、箱板邊界、遮擋下的 dense feature backbone |
| 02 | 2026 | [GAWM](https://arxiv.org/abs/2610.37091) · [程式](https://github.com/gaoxiang12/ga-wm) · [LIBERO 權重](https://huggingface.co/oucliuyang/GAWM-S-LIBERO) · [RoboTwin 權重](https://huggingface.co/oucliuyang/GAWM-S-RoboTwin2) | latent WAM | 部分公開 | DINOv3 latent future + action chunk decoder；最接近目前主線 |
| 03 | 2026 | [LaWAM](https://arxiv.org/abs/2606.15768) · [程式](https://github.com/RLinf/LaWAM) | latent WAM | 部分公開 | 比較 dynamics-aware latent 與 GAWM 的結構／訓練成本 |
| 04 | 2026 | [WAVE-0](https://arxiv.org/abs/2610.18568) · [程式](https://github.com/AutoLab-SAI-SJTU/WAVE-0) · [專案頁](https://hmwang2002.github.io/release/wave0/) | VLA + latent future | 可執行度高 | 以 257M latent world model 將 action plan 轉成未來表徵，適合作強力基準 |
| 05 | 2026 | [HiLo-WAM](https://arxiv.org/abs/2611.05023) | WAM | 以論文為主 | 分離高低階時間尺度，對雙臂長序列折疊有啟發 |
| 06 | 2026 | [Asynchronous Robot Policies](https://arxiv.org/abs/2611.05155) | action policy | 以論文為主 | 處理兩臂與感測器不同更新率、避免同步等待 |
| 07 | 2026 | [AR-WAM](https://arxiv.org/abs/2609.23578) | world-action model | 以論文為主 | action-ready 未來表徵，可作 decoder 設計比較 |
| 08 | 2026 | [Riemann-1.0](https://arxiv.org/abs/2608.27033) | WAM／VLA | 以論文為主 | 通用操作模型參考，不宜直接當折箱落地方案 |
| 09 | 2026 | [DreamFree](https://arxiv.org/abs/2611.04527) | imagination-free WAM | 以論文為主 | 用 future representation distillation 降低生成式世界模型成本 |
| 10 | 2026 | [Spatial-UMI-Dream](https://arxiv.org/abs/2611.07229) · [程式](https://github.com/Yewandou7/spatial_umi_dream) | 空間操作／資料 | 部分公開 | 外部相機、腕部視角與空間狀態對齊的直接參考 |
| 11 | 2026 | [NEO-VLA](https://arxiv.org/abs/2611.06918) · [VLAKit](https://github.com/EvolvingLMMs-Lab/NEO/tree/main/VLAKit) | VLA | 部分公開 | 由像素到 action 的端到端策略基準 |
| 12 | 2026 | [La-JEPA](https://arxiv.org/abs/2611.08156) · [程式](https://github.com/mt-clemente/lajepa) | latent action／JEPA | Coming soon／空殼風險 | 可比較不重建像素的 latent action 表徵 |
| 13 | 2026 | [Motion-guided Contrastive Regularization for Latent World Models](https://arxiv.org/abs/2611.06901) | latent world model | 以論文為主 | 讓 latent 更聚焦動態區域，適合折板運動與手臂遮擋 |
| 14 | 2026 | [Physical Diffusion Policy via MPM-Guided 3D Gaussian Simulation](https://arxiv.org/abs/2611.04493) | 可變形物／policy | 以論文為主 | 用可微物理先驗處理紙箱材料與形變差異 |
| 15 | 2026 | [Online Adaptation to Latent Physical Properties for Learning from Demonstration](https://arxiv.org/abs/2611.06118) · [專案頁](https://isri-aist.github.io/latent-dynamics-project-page/) | 線上物性適應 | 部分公開 | 在線估計紙箱軟硬、回彈、摩擦等隱變量 |
| 16 | 2026 | [Latent RL Priors for Data-Efficient Dexterous Manipulation](https://arxiv.org/abs/2611.08458) · [專案頁](https://yixiaowang7.github.io/latent-rl-prior-page/) | latent action／RL | Code/Data Coming soon | 少量實機資料下用 latent prior 微調 |
| 17 | 2026 | [ODEAction](https://arxiv.org/abs/2611.09672) | action dynamics | 以論文為主 | 將 action chunk 視為連續演化，可能改善折疊軌跡平滑度 |
| 18 | 2026 | [ODE Policy](https://arxiv.org/abs/2611.01729) | action dynamics | 以論文為主 | 與 ODEAction 對照，評估連續時間 action decoder |
| 19 | 2026 | [ELA](https://arxiv.org/abs/2611.05571) · [專案頁](https://end2end-latent-action.github.io/) | latent action | 部分公開 | 從影片示範學 latent action，可利用未標註折箱影片 |
| 20 | 2026 | [RynnVLA-Latent](https://arxiv.org/abs/2610.34356) | latent VLA | 以論文為主 | latent action token 的工程比較對象 |
| 21 | 2026 | [What Matters for Latent Actions in Robot Learning](https://arxiv.org/abs/2608.19613) | latent action 分析 | 以論文為主 | 幫助決定 latent 維度、預測目標與資料需求 |
| 22 | 2026 | [Action Intent as a Bridge](https://arxiv.org/abs/2611.04522) | action intent | 以論文為主 | 以 intent 連結高階折疊步驟與低階兩臂動作 |
| 23 | 2026 | [Coordinating Humanoid Loco-Manipulation through Action-Conditioned Latent Foresight](https://arxiv.org/abs/2611.04839) · [專案頁](https://ju6276.github.io/Action-Grounded-Foresight/) | action-conditioned foresight | 部分公開 | action-conditioned future latent 與全身／多關節協調參考 |
| 24 | 2026 | [SURE](https://arxiv.org/abs/2611.09684) | 不確定性／VLA | 以論文為主 | 用不確定性觸發重規劃、降速或安全停機 |
| 25 | 2026 | [MDF++](https://arxiv.org/abs/2611.09293) · [專案頁](https://jointmdf.github.io/) | 視觸覺 WAM | 部分公開 | 最貼近「影像＋TSF-85 latent token＋action」的模型參考 |
| 26 | 2026 | [Dream-Tac](https://arxiv.org/abs/2606.08737) · [程式](https://github.com/LYFCLOUDFAN/Dream-Tac) | 視觸覺 world model | 部分公開 | 從視覺預測接觸／觸覺，支援壓合與滑移判斷 |
| 27 | 2026 | [DexTacWAM](https://arxiv.org/abs/2609.24976) | 觸覺 WAM | 以論文為主 | 接觸豐富操作中的視觸覺未來預測 |
| 28 | 2026 | [HiTac-WAM](https://arxiv.org/abs/2608.19574) | 分層觸覺 WAM | 以論文為主 | 多時間尺度觸覺與視覺融合 |
| 29 | 2026 | [DexTouch-WM](https://arxiv.org/abs/2609.20649) | 觸覺 world model | 以論文為主 | 接觸狀態與動作後果建模 |
| 30 | 2026 | [Which Physical Tactile Cues Matter for Contact-Rich Imitation Learning?](https://arxiv.org/abs/2611.06673) | 觸覺消融 | 以論文為主 | 決定 TSF-85 應保留壓力、梯度、滑移或接觸事件 |
| 31 | 2026 | [TactileLab](https://arxiv.org/abs/2611.07881) · [專案頁](https://yijionglin.github.io/tactilelab/) | 觸覺模擬 | Code Coming soon | 可用於 Isaac 中合成接觸資料；目前不宜依賴未釋出程式 |
| 32 | 2024 | [Imagine2touch](https://arxiv.org/abs/2405.01192) · [程式](https://github.com/AbdallahAyman/Imagine2touch) | 視覺預測觸覺 | 可直接研究程式 | 從影像推測接觸分布，適合單相機＋觸覺融合起點 |
| 33 | 2026 | [ReflexArc](https://arxiv.org/abs/2611.04424) · [專案頁](https://minusmodulo.github.io/reflexarc-website/) | 觸覺反射 | 部分公開 | 建立低延遲滑移／過壓反射，不必等待高階 policy |
| 34 | 2026 | [Q-OIL](https://arxiv.org/abs/2611.08576) · [專案頁](https://weirdlabuw.github.io/qoil/) | 雙臂 imitation／RL | Code Coming soon | 以少量示範加 residual Q-learning 提升雙臂成功率 |
| 35 | 2026 | [CS-Pi](https://arxiv.org/abs/2611.08654) · [程式](https://github.com/Sumo048/CS-Pi) | 安全 policy | 部分公開 | 可在模擬加安全約束；硬體驗證仍需自行補上 |
| 36 | 2026 | [cuRoboV2-Fast](https://arxiv.org/abs/2611.06913) · [cuRobo](https://github.com/NVlabs/curobo) | 運動規劃／避碰 | 可直接使用 | 作兩臂幾何避碰、安全投影與 Isaac／RoboTwin 規劃層 |
| 37 | 2026 | [Adaptive Hybrid Force-Vision Control](https://arxiv.org/abs/2611.07235) | 力覺／視覺控制 | 以論文為主 | 壓折、沿折線推壓與接觸切換的低階控制 |
| 38 | 2026 | [Seeing What Matters](https://arxiv.org/abs/2611.09794) | actionable spatial belief | 以論文為主 | 將遮擋、可操作空間與任務相關區域顯式化 |
| 39 | 2025 | [RoboTwin 2.0](https://arxiv.org/abs/2506.18088) · [程式](https://github.com/RoboTwin-Platform/RoboTwin) · [資料／評估可靠性修正（2026-11-29）](https://github.com/RoboTwin-Platform/RoboTwin/commit/b7de34ca747f75825367dc53cf6dc05e3c531c05) | 雙臂模擬／資料 | 可直接使用；HDF5 與評估保護已進 main | GAWM/WAVE-0 的主要雙臂 benchmark；可避免壞檔被誤認完成、評估不足指定回合仍輸出結果，並修正反向向量 180° 對齊 |
| 40 | 2026 | [World-Action Models Survey](https://arxiv.org/abs/2609.16074) · [資源表](https://rcl-robotics.github.io/Awesome-World-Action-Models/) | 綜述 | 可直接查閱 | 建立方法分類、避免把 VLA、WAM、video WM 混為一談 |
| 41 | 2026 | [TacEx](https://github.com/DH-Ng/TacEx) | 觸覺實作 | 實作資源 | 觸覺資料收集／處理的工程參考，需另核對對應論文 |
| 42 | 2021 | [robomimic](https://arxiv.org/abs/2108.03298) · [程式](https://github.com/ARISE-Initiative/robomimic) | imitation learning | 可直接使用 | 建立資料格式、BC／RNN 基線與可重現評估 |
| 43 | 2023 | [ACT / ALOHA](https://arxiv.org/abs/2304.13705) · [程式](https://github.com/tonyzhaozh/aloha) | 雙臂 action chunking | 可直接使用 | 最值得先做的簡單雙臂基線，易與 GAWM decoder 對照 |
| 44 | 2023 | [Diffusion Policy](https://arxiv.org/abs/2303.04137) · [程式](https://github.com/real-stanford/diffusion_policy) | action generation | 可直接使用 | 多峰連續動作基線，適合折疊軌跡與接觸路徑 |
| 45 | 2026 | [Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [Conveyor controller（2026-11-22）](https://github.com/isaac-sim/IsaacLab/commit/5c40dd797baac01eb0dd3d0022eea6873db852d3) · [Camera skew depth 修正（2026-11-28）](https://github.com/isaac-sim/IsaacLab/commit/5a9126d35450acb1887828b3c12bb92bf5827a0f) · [Newton Steel tabletop preset（2026-11-30）](https://github.com/isaac-sim/IsaacLab/commit/d96ddede59c6910813e8c41681cdab89ee429be0) · [OVRTX rendering dt 修正（2026-12-01）](https://github.com/isaac-sim/IsaacLab/commit/0a4b34a4ff5fde7041eeb0f2dae7ed48b287b134) · [Fabric view rebuild CUDA 修正（2026-12-01）](https://github.com/isaac-sim/IsaacLab/commit/595d83eec2427fb307831df1ce5bee64faf9d2e5) · [Mimic GPU action batch 修正（2026-12-02）](https://github.com/isaac-sim/IsaacLab/commit/5751730fa1ceb12c19d543a05717a66fe3f8ca19) · [Deformable clone-order 修正（2026-12-02）](https://github.com/isaac-sim/IsaacLab/commit/467b34575a08c73e5da40b9e61f3c3a202221916) · [Ray-caster mount／depth 修正（2026-12-03）](https://github.com/isaac-sim/IsaacLab/commit/8cee60b74264f028e21763848a8d4caac11117b4) · [MDP2 tracked events（2026-12-03）](https://github.com/isaac-sim/IsaacLab/commit/5fa33d124eec751c6c191b08461940db4375f83f) · [Native actuator 狀態修正（2026-12-04）](https://github.com/isaac-sim/IsaacLab/commit/b50d014a5fbf1f06fee96b7760bf4659396e7b20) · [阻抗控制（12/04）](https://github.com/isaac-sim/IsaacLab/commit/898c8ac475f272d43ed123ce7481496e17fedd42) · [HDF5（12/04）](https://github.com/isaac-sim/IsaacLab/commit/50bcb167ea2d0d41f59efb2c3e0f906c5dfa9780) · [Reset／randomization（12/05）](https://github.com/isaac-sim/IsaacLab/commit/b27d0998fdfc71da3ae8f6951338f224a40ed8e2) · [Contact filters（12/06）](https://github.com/isaac-sim/IsaacLab/commit/061fa8bd3be5c2a51e76158bd9c8fcfec62dc47d) · [FORGE velocities（12/06）](https://github.com/isaac-sim/IsaacLab/commit/6da07f2230f6bab8ab761a25853582ddb135ff4c) · [Backend migration（12/08）](https://github.com/isaac-sim/IsaacLab/commit/9be7caf77b8943f055805d6ae271c23b52a0722b) · [Minimal-only RTX（12/08）](https://github.com/isaac-sim/IsaacLab/commit/cc774be292ba07ba899bd2318adaf3098c3350ca) · [Releases](https://github.com/isaac-sim/IsaacLab/releases) | 模擬／學習平台 | 開源 main；12/12 新增 MPM collider 設定與顯式 solver overflow monitors；自訂 solver API 有 breaking change | 建立雙 UR、紙箱可變形物、掛載式 depth/ray 感測器與失敗事件紀錄；另避免 native actuator 以舊 joint state 計算 effort |
| 46 | 2019 | [Feasible Region](https://arxiv.org/abs/1903.07999) | 接觸／穩定性 | 基礎方法 | 可借用可行域概念建 contact、力矩與防滑安全約束 |
| 47 | 1994 | [Mixture Density Networks](https://www.microsoft.com/en-us/research/publication/mixture-density-networks/) | 多峰 action decoder | 基礎方法 | 避免多個正確折疊動作被 MSE 平均成無效動作 |
| 48 | 2026 | [Gemini Robotics 2](https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/) · [模型頁](https://deepmind.google/models/gemini-robotics/) | 通用 VLA／多機協作 | 閉源／早期存取 | 可參考能力定義與雙機協作，但不適合作可重現主線 |
| 49 | 2025 | [Cosmos World Foundation Model Platform](https://arxiv.org/abs/2501.03575) · [程式](https://github.com/NVIDIA/Cosmos) | 影片 world model／資料生成 | 開源／開權重 | 用於數位雙生、合成影像與資料擴增；不是低階雙臂控制器 |
| 50 | 2026 | [Cosmos 3](https://arxiv.org/abs/2606.02800) · [Cosmos Lab](https://research.nvidia.com/labs/cosmos-lab/) | omnimodal world model | 部分公開 | 生成／推理／action 的上層工具；需另接 UR 控制與安全層 |

| 51 | 2026 | [SWAM](https://arxiv.org/abs/2611.12870) · [程式](https://github.com/shaaaaron/SWAM) · [資料](https://huggingface.co/datasets/FreDERicia/SWAM-Pretrain) | WAM／跨模態對齊 | 程式、資料與權重已公開 | 用語言—影片—動作對齊提升 RoboTwin 隨機場景泛化；訓練規模遠超目前實驗資源 |
| 52 | 2026 | [LingBot-Touch](https://arxiv.org/abs/2611.12806) · [程式／權重](https://github.com/Robbyant/lingbot-touch) | 異質觸覺表徵 | 推論與權重公開；預訓練未公開 | 原生支援 piezoresistive 分支，最值得測試 TSF-85 轉 tactile tokens |
| 53 | 2026 | [Bridging Task Planning and Execution for Language-Conditioned Bimanual Manipulation](https://arxiv.org/abs/2611.12409) · [專案頁](https://advrhumanoids.github.io/bridging-planning-execution/) | 雙臂任務規劃 | 論文／專案頁 | 將折箱分成可並行的雙臂 stage，加入前後條件、局部恢復與重規劃 |
| 54 | 2026 | [Be My Eye](https://arxiv.org/abs/2611.12295) | 多機協作／視角共享 | 以論文為主 | 將外部相機或另一臂觀測壓成任務相關 context，處理單視角遮擋 |
| 55 | 2026 | [World In-Context Learning / RoboScript](https://arxiv.org/abs/2611.12885) · [程式](https://github.com/ArcheOne-AI/RoboScript) | 雙臂 agentic manipulation | RoboTwin 流程公開；實機部署仍 TODO | 一次示範在模擬中 rehearsal，再以 Task Memory 跨場景／跨 embodiment 部署 |

| 56 | 2026 | [Elastic-WAM](https://arxiv.org/abs/2611.14257) · [專案頁](https://lihaitian.com/Elastic-WAM/) | adaptive WAM | 論文／專案頁；未見程式 | 依狀態與影像區域分配 future refinement，降低長序列折箱的推論延遲 |
| 57 | 2026 | [MetaWAM](https://arxiv.org/abs/2611.14365) · [程式／權重](https://github.com/showlab/MetaWAM) | WAM latent interface | 訓練、推論與權重已公開 | 將 action、proprioception、value 打包成單一 meta-frame；可擴充雙臂與觸覺訊號 |
| 58 | 2026 | [OnlyAct](https://arxiv.org/abs/2611.14420) | latent action | 以論文為主；未見官方程式 | 從 V-JEPA 2 frame-pair 特徵抽離場景、保留動作，適合未標註折箱影片預訓練 |
| 59 | 2026 | [Is Your Robot's Memory Just a Clock?](https://arxiv.org/abs/2611.14488) · [程式／權重](https://github.com/bennidict23/memory-clock) | temporal memory／VLA | 訓練、評估與權重已公開 | 防止等待、腕部抖動或接觸延遲被誤判為折箱進度；改用事件索引 |
| 60 | 2026 | [Learning Physical Context for Deformable Linear Object Manipulation](https://arxiv.org/abs/2611.14274) | deformable manipulation | 論文；程式待錄取後公開 | 用互動歷史取代不可靠的顯式物性估計，對紙箱軟硬、摩擦與折痕變化有直接啟發 |

| 61 | 2026 | [SALA](https://arxiv.org/abs/2611.17110) | semantic latent action | 論文；未見官方程式 | 以語言語意對齊人類與機器人 latent action，可利用未配對折箱影片 |
| 62 | 2026 | [FLUX-mimic / Video-Action Models for Industrial Manipulation](https://arxiv.org/abs/2611.15974) · [專案頁](https://www.mimicrobotics.com/blog/video-action-models-for-data-efficient-industrial-manipulation) | video-action model | 論文／專案頁；未見程式與資料 | 兩種雙臂平台驗證；少量 action demonstrations 結合 video pretraining |
| 63 | 2026 | [Single-View RGB-D Force–Deformation Estimation](https://arxiv.org/abs/2611.15650) | 彈塑性形變估計 | 論文；未見程式 | 單腕 RGB-D＋內部力估計量測永久凹陷，可直接借用紙箱壓入標定流程 |
| 64 | 2026 | [Alloy](https://arxiv.org/abs/2611.16312) · [程式](https://github.com/argonrobotics-ai/alloy) · [0.1.4 更新](https://github.com/argonrobotics-ai/alloy/commit/7c3a369e048ac50d1b7f8c4146da7c0e55772ca8) | 多材料物理模擬 | 可安裝的 0.1.4 開源版本 | 修正機器人場景物件抖動、多 world 位姿與混合軟體接觸記憶體；適合作紙箱形變與堆疊原型 |
| 65 | 2026 | [Direct-Ink-Writing Thin-Film FSR](https://arxiv.org/abs/2611.16250) | 薄膜壓阻感測 | 論文；未見程式／資料 | 提供非線性、遲滯、漂移、循環耐久參數，直接改善 TSF-85 校正與模擬 |

| 66 | 2026 | [Objectives as Policies](https://arxiv.org/abs/2611.18298) · [程式](https://github.com/ZihaoLu001/OaP) · [專案頁](https://zihaolu001.github.io/oap-project/) | VLM objective program／MPC | 程式框架公開；需自備場景、標定與機器人介面 | 把折箱拆成可編輯的分段成本與完成條件，再以數位雙生回饋修正；雙 UR 需另接控制與安全層 |
| 67 | 2026 | [On the Utility of Pre-Trained Visual Representations for Contact-Rich Insertion](https://arxiv.org/abs/2611.17631) | 視覺表徵／接觸操作 | 論文；未見官方程式 | 直接提醒 DINOv3 類特徵不一定在每個接觸任務勝出；應和接觸中心表徵及 TSF-85 融合做受控消融 |
| 68 | 2026 | [TouchTwin](https://arxiv.org/abs/2611.17619) · [專案頁](https://touchtwin.github.io/) | 觸覺數位雙生／資料生成 | 論文／專案頁；未核實到公開程式或資料 | 用頭戴＋腕部 RGB-D 與 880-taxel 觸覺重建接觸力，再在 MuJoCo 擴增；可改成 TSF-85＋雙視角的紙箱接觸資料引擎 |
| 69 | 2026 | [LASR: A Metric for Action-Grounded Latents](https://arxiv.org/abs/2611.17775) | latent action 評估 | 論文；未見官方程式 | 離線檢查 LaWAM／GAWM latent 是否真的包含動作資訊，而不是只記狀態、任務或進度捷徑 |
| 70 | 2026 | [Cross-View Consistency for Multi-View Appearance Augmentation](https://arxiv.org/abs/2611.17751) · [作者列出的程式連結](https://github.com/PKUJZX/xview-consistency-augmentation) | 多相機／資料擴增 | 論文；程式連結目前 404 | 外部與腕部相機可放寬外觀一致性，但必須保護幾何與跨視角空間對應；可直接設計 Isaac replay 消融 |

| 71 | 2026 | [ThinkWAM](https://arxiv.org/abs/2611.21258) · [程式](https://github.com/HaoyunT/Thinkwam) · [權重](https://huggingface.co/Adrain11/ThinkWAM) | latent WAM／action refinement | 訓練、評估、設定與權重公開 | 先提出完整 action chunk，再用該 action 修正多時間尺度 future latents，第二次解碼執行；可直接作 GAWM／LaWAM 強比較組 |
| 72 | 2026 | [ForceHarness](https://arxiv.org/abs/2611.21099) · [程式](https://github.com/showlab/ForceHarness) · [資料](https://huggingface.co/datasets/Jack97/ForceHarness-Data) | 力控制／接觸 primitive | 程式、Isaac Lab／MuJoCo benchmark 與資料公開 | 將腕力或關節力矩轉成自終止力控制 primitive 與物理量；可作 TSF-85／UR 力覺之外層安全與接觸控制 |
| 73 | 2026 | [WiTac](https://arxiv.org/abs/2611.21057) · [專案頁](https://wrist-informed-tactile-representations.github.io/) | DINOv3／腕部視覺／觸覺融合 | 論文與專案頁；未見模型、訓練碼或資料下載 | 凍結 DINOv3，讓 tactile tokens 查詢雙腕 patch features；最直接對應腕部相機＋TSF-85 的融合設計 |
| 74 | 2026 | [TaF-Foundation](https://arxiv.org/abs/2611.20718) · [專案頁](https://mrjiangjm.github.io/TaF-Foundation/) | 跨感測器觸覺表徵 | 論文／專案頁；資料標示錄取後公開 | 用 6D wrench 統一 24 種觸覺感測器；可用少量 TSF-85＋F/T 配對資料做新感測器適配 |
| 75 | 2026 | [AsymEEF](https://arxiv.org/abs/2611.20557) · [專案頁](https://asymeef.vercel.app/) | 雙臂跨末端執行器學習 | 論文／專案頁；code 尚待公開 | 將不同雙臂末端執行器映射到 morphology-agnostic latent，可用於操作臂／承載臂角色不對稱與不同夾爪配置 |

| 76 | 2026 | [Phoenix](https://arxiv.org/abs/2611.24938) · [程式](https://github.com/Anyverse-Dynamics/Phoenix-MWA) · [模型](https://huggingface.co/AnyverseDynamics) | DINOv3／world-action model | 程式與權重公開；完整資料資源不齊 | 以幾何與時序教師強化 DINOv3，再聯合預測場景 latent 與 action；RoboTwin 2.0 C2R 與多腕部視角直接相關 |
| 77 | 2026 | [DiWALI](https://arxiv.org/abs/2611.24836) · [專案頁](https://diwali.cs.uni-freiburg.de/) | latent action／world model | 官方稱程式與資料已公開；本次未能直接核驗檔案 | 從無 action 的人類折箱影片推 latent action，再以少量 robot play decoder 映射到 UR 指令 |
| 78 | 2026 | [LaST1.0](https://arxiv.org/abs/2611.23974) | latent WAM／腕部視角 | 論文；未見官方程式與權重 | 以未來腕部視角產生控制導向、幾何感知 latent，避免把容量浪費在與折箱無關的外觀重建 |
| 79 | 2026 | [CoRA-VTLA](https://arxiv.org/abs/2611.23963) · [專案頁](https://cora-vtla.github.io/) | 觸覺後訓練／接觸記憶 | 論文／專案頁；未見程式 | 用近期 action–contact response memory 與接觸導向 gaze，適合 TSF-85 壓折、退讓與卡住恢復 |
| 80 | 2026 | [3DTouch](https://arxiv.org/abs/2611.23961) | 3D 視觸覺／VLA | 論文；未見程式與資料 | 在 UR7e 上把 RGB-D 點、taxel 位置與力向量統一到 base frame，直接支援遮擋下的接觸定位與幾何對齊 |

## 注意

- 「部分公開」不表示能在雙 UR 上直接跑，通常仍需自行完成資料轉換、action space、相機標定與安全控制。
- Gemini Robotics 2 是官方產品／研究公告，沒有足以完整重現訓練的公開程式與權重。
- GAWM 目前可下載模型並跑官方 benchmark 評估，但完整訓練與微調仍未釋出；詳見 [GAWM 狀態](../tracking/gawm_status.md)。

| 81 | 2026 | [TacInno](https://arxiv.org/abs/2611.26405) · [程式](https://github.com/LisavilaLee/TacInno) · [專案頁](https://tacinno.github.io/) | 視觸覺 VLA／接觸動態 | 訓練、評估、資料、設定與權重公開 | 把視覺與已執行動作可解釋的觸覺變化扣除，只監督滑移、卡住等真正新增的接觸資訊；可移植到 TSF-85＋雙視角折箱 |
| 82 | 2026 | [TipDex-VTLA](https://arxiv.org/abs/2611.25683) | 觸覺 action refinement | 論文；程式／資料僅承諾稍後公開 | 估計視覺可靠度並以預測—實測觸覺差異觸發有界修正，可作紙箱遮擋、滑移、過壓時的 action chunk 修正層 |
| 83 | 2026 | [CauSyncVLA](https://arxiv.org/abs/2611.25667) | 非同步控制／latent world model | 論文；未見官方程式 | 從延遲影像、已執行狀態與動作因果推估當前記憶，再修正尚未執行的 action horizon；適合雙臂與多感測器不同頻率 |
| 84 | 2026 | [O²LaF](https://arxiv.org/abs/2611.26617) · [專案頁](https://showlab.github.io/o2laf/) · [預告倉庫](https://github.com/showlab/O2LaF) | 自監督 latent action | 倉庫僅 README；程式與權重仍 Coming soon | 同一 video DiT 以兩個 LoRA 分別作 inverse／forward dynamics，從無 action 標籤折箱影片抽取可轉移 latent action |
| 85 | 2026 | [PhysVAM](https://arxiv.org/abs/2611.26105) · [專案頁](https://metarobo.github.io/physvam.github.io/) | future-value action model | 論文／專案頁；未見可下載程式、資料或模型 | 不重建未來像素，改預測多時間尺度任務進度；可用成功／失敗折箱軌跡訓練 action refinement 與失敗預警 |


| 86 | 2026 | [ViewDreamer](https://arxiv.org/abs/2611.26981) · [專案頁](https://matchlab-imperial.github.io/ViewDreamer/) · [官方倉庫](https://github.com/MatchLab-Imperial/ViewDreamer) | 多視角 world model／WAM | 論文與專案頁；倉庫僅網站素材，未公開模型程式與權重 | 以可變數量、任意順序的共享 slots 融合腕部與外部相機；直接對應雙 UR 遮擋與換視角問題 |
| 87 | 2026 | [LoCo-WAM](https://arxiv.org/abs/2611.26853) | WAM／test-time adaptation | 論文；未見官方程式或權重 | 每回合用新觀測更新 video expert 的 LoRA，讓短視窗累積長期折箱經驗；可記住先前折板與遮擋狀態 |
| 88 | 2026 | [LS-MBPO](https://arxiv.org/abs/2611.27645) | latent world model／VLA RL | 論文；未見官方程式或權重 | 在 latent world model 中逐段修正 frozen VLA 的 action chunk；適合折箱長 chunk 的局部殘差修正與低成本 imagined training |
| 89 | 2026 | [Skill-JEPA](https://arxiv.org/abs/2611.26825) · [程式](https://github.com/tcouso/Skill-JEPA) | latent skill／JEPA planner | 訓練、評估、設定、資料下載與重現腳本公開 | 將短動作序列編成 planner 可搜尋的 Gaussian latent skill；可把雙臂折箱 primitive 接到 MPPI／CEM，但需自行移植 UR action space |
| 90 | 2026 | [RoboPRO](https://arxiv.org/abs/2611.26971) · [程式](https://github.com/robopro-bench/RoboPRO) · [資料](https://huggingface.co/datasets/RoboPRO/RoboPRO_data) · [專案頁](https://robopro-bench.github.io/RoboPRO/) | 雙臂安全／擾動 benchmark | 模擬、資料、設定、評估、基線權重與碰撞紀錄公開 | 80 個雙臂任務、16K 示範與兩種安全接觸指標；可移植其 clutter、相機擾動、attached-object 與 CuRobo 評估到雙 UR 折箱 |

| 91 | 2026 | [FlexWAM](https://arxiv.org/abs/2611.30024) · [程式](https://github.com/FlexWAM/FlexWAM) · [專案頁](https://flexwam.github.io/) | 多視角 world-action model | 訓練／推論／部署程式與設定公開；任務資料與成品權重未見明確下載 | 依觀測動態分配外部、左腕、右腕視角權重；適合紙箱遮擋與不同折疊階段的視角切換 |
| 92 | 2026 | [MAWAM: Joint Imagination](https://arxiv.org/abs/2611.29501) · [程式](https://github.com/EmbodiedCity/MAWAM.code) · [模型](https://huggingface.co/EmbodiedCity/MAWAM) · [資料](https://huggingface.co/datasets/EmbodiedCity/MA-Bench) | 多機器人 world-action model | 訓練／推論／評估程式、700 組同步示範與七個權重公開 | 把兩臺機器人、角色與同步程度放進共同想像；資料含 ALOHA、Panda＋UR5 及頭部／腕部多視角，可轉成雙 UR 折箱時序基線 |
| 93 | 2026 | [HIVE-Bench](https://arxiv.org/abs/2611.30813) · [程式](https://github.com/KolaKivy/HIVE-Bench) · [資料／權重](https://huggingface.co/zhengtu666) | DINOv3／視覺表徵 benchmark | 程式、RoboTwin 資料與 checkpoints 公開 | 以同一 flow-matching action head 比較 20 種 encoder；證明 DINOv3 應保留 patch tokens，並可用 inverse-dynamics readout 先篩選視覺層 |
| 94 | 2026 | [Tacinf](https://arxiv.org/abs/2611.29240) · [專案頁](https://tacinf.github.io/) | 觸覺基礎設施／VTLA | 多個資料集、校正、Isaac Lab 資產、訓練碼與權重已公開；Tabero 統一倉庫／benchmark 頁仍有 Coming soon | 提供模擬、手持採集、真機與混合訓練的共同資料契約；可把 Xense 介面換成 TSF-85 壓力矩陣與腕力矩 |
| 95 | 2026 | [Force2Act](https://arxiv.org/abs/2611.29208) · [程式](https://github.com/MAGICLAB-NUS/Force2Act) · [模型](https://huggingface.co/NUSMAGIC/Force2Act-Sim) · [資料](https://huggingface.co/datasets/NUSMAGIC/Force2Act-Bench-Data) | 力覺 action policy／接觸控制 | 訓練、推論、Genesis benchmark、資料與模型公開 | 全域 flow policy 規劃姿態與力，15 Hz 反應式 force experts 維持接觸；可作壓折、沿折線滑動與插入式卡扣的接觸控制比較 |

| 96 | 2026 | [Duo](https://arxiv.org/abs/2611.32108) | 雙臂 action decoder／flow policy | 論文；未見官方程式、資料或權重 | 每個時間步把左右臂拆成兩個 action tokens，再以 cross-arm attention 協調；可直接改造雙 UR flow/action head |
| 97 | 2026 | [PreWAM](https://arxiv.org/abs/2611.31901) | DINO latent world-action model | 論文；未見官方程式、資料或權重 | 用 pretrained DINO 特徵同時預測相對變化與未來狀態，適合比較 GAWM 的絕對 future-token 監督 |
| 98 | 2026 | [HiMoDex](https://arxiv.org/abs/2611.31782) · [專案頁](https://anonymous.4open.science/w/research-website-BAB4/) | 多模態雙臂 world-action model | 論文／匿名專案頁；程式與 119 萬步資料僅承諾公開 | 將視覺、觸覺、腕力矩與聲音先學成分層 world-state，再條件化雙臂 action 與 future-state predictor |
| 99 | 2026 | [ViTacLab](https://arxiv.org/abs/2611.32476) · [程式](https://github.com/youlj109/ViTacLab) · [專案頁](https://youlj109.github.io/ViTacLab/) | Isaac Lab 視觸覺模擬／表徵 | 部分公開；模擬、校正與 downstream policy 可跑，完整資產、shared-codebook 預訓練與 checkpoints 缺少 | PhysX 錨定的稀疏力、密集力陣列與觸覺影像，可用來建立 TSF-85 force-array 模擬、滑移與跨感測器表徵 |
| 100 | 2026 | [FabricBench](https://arxiv.org/abs/2611.31577) · [專案頁](https://fabricbench.github.io/) | 雙臂可變形物體／Newton benchmark | 論文與專案頁；模擬器、10K 資產、示範及評估碼仍 Coming soon | 無人工 attachment 的接觸式抓持、遮擋與長序列折疊測試；可借其初始形變、材質與外觀分離評估紙箱 |


| 101 | 2026 | [CoTacWAM](https://arxiv.org/abs/2611.34117) | 視觸覺 world-action model | 論文；未見官方程式、資料或權重 | 對齊腕部視覺與觸覺的共同接觸語意，並保留各自訊息；可把 TSF-85 與腕部影像做缺失模態及失敗重試實驗 |
| 102 | 2026 | [M²AdaptVLA](https://arxiv.org/abs/2611.34560) · [專案頁](https://tlf-tlf.github.io/M2AdaptVLAPage/) | 視覺／wrench 記憶與 test-time adaptation | 專案頁；未見程式、資料或權重下載 | 以雙腕 6D wrench 預測誤差在線更新 LoRA；可用 UR 腕力矩與 TSF-85 接觸變化適應紙箱厚度及支撐差異 |
| 103 | 2026 | [M²-WAM](https://arxiv.org/abs/2611.33710) | 長時序 world-action model | 論文；未見官方程式、資料或權重 | 將近期視覺與已執行 action prefixes 分成短期／固定容量長期記憶，適合記住折箱階段、換手與遮擋前狀態 |
| 104 | 2026 | [WAtcher](https://arxiv.org/abs/2611.34124) · [程式](https://github.com/maxiaovivi/WAtcher) · [專案頁](https://zyshan0929.github.io/WAtcher/) | WAM 執行前安全檢查 | 部分公開；RoboTwin runner、WAM 訓練、政策權重與舊 safety head 可跑；完整 imagined-outcome Safe-Guard 訓練與 hazard data 未公開 | 先評分 16×14 雙臂 action chunk 再執行；可移植到雙 UR 的碰撞、過壓、失去支撐與 bounded retreat |
| 105 | 2026 | [MotionRep](https://arxiv.org/abs/2611.34644) · [專案頁](https://xyz1206.github.io/MotionRep/) | DINO future representation／3D object flow | 專案頁；Code／Data／Checkpoint 仍是無連結文字 | 同時預測 future DINO 表徵與 3D 箱板物體流，可檢查折板移動、折線附近幾何及遮擋下的未來狀態 |
| 106 | 2026 | [BiWAM](https://arxiv.org/abs/2612.01138) · [專案頁](https://frank-f2022.github.io/projects/BiWAM) · [空白倉庫](https://github.com/Frank-F2022/BiWAM) | 輕量雙臂 world-action model | 論文／專案頁；官方 GitHub 仍為空白倉庫 | 將左右臂視覺狀態分開，並以兩臂先前 joint actions 因果預測各臂後果；直接對應雙 UR 撐板、翻板與壓折協調 |
| 107 | 2026 | [JAM](https://arxiv.org/abs/2612.00657) · [程式](https://github.com/lixuan27/JAM-official) | reciprocal world-action pretraining | 模型、訓練、推論與離線評估公開；缺資料準備、checkpoint、實機 LoRA 與閉迴路客戶端 | 以雙向 world/action stream 與 2D motion tracks 利用無 action 影片；可監督箱板與折線運動，但訓練規模大 |

## 2026-12-09：3 項 Isaac Lab 時序／資料品質修正

日期採 Asia/Taipei；以下均為已合併 main 的程式修正，不是新論文，也不代表穩定版已包含或本次已在雙 xArm 實測。

- [隨機延遲觀測順序修正](https://github.com/isaac-sim/IsaacLab/commit/1861c351c28c4caa9b121d26992b0d1ad616d9d4)（2026-12-08 10:17）：delay_hold_prob < 1 時 applied lag 每次最多增加一步，避免新輸入反而讀到比上一筆更舊的觀測；預設 1.0 不變，set_time_lag 仍立即套用。官方 lags 1–6、4096 environments 的測試將倒退讀值率降至 0%，但低 hold probability 的平均延遲也變短，消融須記錄實際延遲分布。可用於雙 xArm／雙 UR 的外部與腕部 DINOv3、TSF-85／wrench 不同延遲的模擬壓力測試；不提供硬體時間同步，也非所有亂序封包模型。需既有 Isaac Lab 環境與帶時間戳的序列，不需新硬體。值得深讀延遲模型與測試。
- [reset 後才拍攝與錄製](https://github.com/isaac-sim/IsaacLab/commit/d6a9cd40bb6684f38680f5623eec0edf46a92472)（2026-12-08 08:45）：統一 reset → forward → render，避免新機器人／箱板 state 配上舊畫面；凍結 camera pose 在 reset 後首次 capture 更新，保留明確 pose override，且不額外推進 actuator command。官方 rebased head 的 70 個 focused tests 通過，含 GPU camera；完整 CI 的已完成結果對應較早 head，Kit／OVStage jobs 曾跳過。適合 DINOv3＋action chunk＋接觸標籤示範錄製；需 GPU 模擬及相機／recording 設定，不需新資料。腕部移動相機不能因此關閉連續 pose 更新。值得優先採用並測試 partial reset、箱板重定位與首幀對齊。
- [物理時鐘與 MPM overflow 檢查](https://github.com/isaac-sim/IsaacLab/commit/e51928545890336b364a70ac7a7faa7693b03ac4)（2026-12-08 17:04）：改計實際完成的 physics steps，而非 sim.step 呼叫數；修正 Newton folded-decimation 計數、idle step 及 PhysX simulation time；eager MPM 也檢查 sparse-grid overflow。官方 21 個 MDP2 tasks 通過，完整 suite 與 PhysX／Kit environment tests 未在當地執行。可讓折箱 future horizon、DINOv3 影像與接觸訊號使用一致模擬時間；TSF-85 實機時間戳仍須自建。需既有模擬、固定 dt／decimation 設定，不需新感測器。自訂 PhysicsManager 的 step／after_replay 必須回傳積分步數，屬介面 breaking change。用 Newton／自訂 backend 時值得深讀；這不新增紙箱塑性或損傷模型。

| 108 | 2026 | [Touch in the Loop／TouchAtlas／TouchCompass](https://arxiv.org/abs/2612.13532) · [程式](https://github.com/bl9cksheep/touch-in-the-loop-code) · [資料](https://huggingface.co/datasets/bl9cksheep/TouchAtlas) · [模型頁](https://huggingface.co/bl9cksheep/TouchCompass) | 視觸覺 WAM／資料採集 | 12/13 架構與 Hephaestus 採集工具公開；訓練、推論、checkpoints 仍待釋出；HF 本次未能讀取 | xArm 單臂雙視角採集、審閱與時間戳框架可借用；TSF-85／雙臂須改介面，不是硬體同步 |
| 109 | 2026 | [CIVI](https://arxiv.org/abs/2612.13510) | 力覺—視覺融合／影像介面 | 論文；未核實官方程式、資料與權重 | 將接觸負載編入影像，對比 DINOv3 token fusion；不是 TSF-85 即插即用或 DINOv3 原生驗證 |
| 110 | 2026 | [VLA-HIL](https://arxiv.org/abs/2612.13613) · [匿名原始碼](https://anonymous.4open.science/r/VLA_HIL-4886/) | Isaac Sim／板端閉迴路評估 | 論文與作者程式連結；程式完整性未核實 | 同政策比較桌機／板端的時延、平滑與碰撞；雙 xArm／雙 UR、TSF-85 需擴充 |

日期：上述三篇均為 2026-12-08 UTC 提交、12-09 cs.RO 公告；2026-12-10 新增核對，詳見 [當月日報](../daily/2026-12.md)。

| 111 | 2026 | [RobotDLSS](https://arxiv.org/abs/2612.14021) · [程式](https://github.com/allenai/RobotDLSS) · [模型](https://huggingface.co/allenai/RobotDLSS) | DINOv3／多視角 sim-to-real rendering | 推論、權重、設定與範例公開；訓練碼未公開 | Isaac Lab 外部／腕部影像重渲染；檢查折痕幾何與 TSF-85/action 配對，非紙箱物理模型 |
| 112 | 2026 | [PRESAGE](https://arxiv.org/abs/2612.14886) · [專案](https://gabrielpeixoto-cvai.github.io/en/projects/presage/) | 全臂預測避碰／安全 filter | 論文與專案；未核實官方程式／資料 | frozen action decoder 外層的全臂與夾物距離約束；雙臂共同支撐、預期接觸與過壓須自建 |
| 113 | 2026 | [DejaWorld](https://arxiv.org/abs/2612.15199) · [專案](https://dejaworld.github.io/) | action-conditioned world model／經驗檢索 | 論文與專案；未見程式、資料或權重 | 以過往 video-action 片段適應相機／控制差異；DINOv3 檢索與 TSF-85 接觸分組屬待驗證延伸 |

2026-12-11 核對：RobotDLSS v1 為 12-08 UTC，本次另納入 12-10 官方 reference-camera 與雙臂範例實質更新；PRESAGE／DejaWorld v1 為 12-09 UTC。詳見 [日報](../daily/2026-12.md)。

| 114 | 2026 | [CodeScaff](https://arxiv.org/abs/2612.16912) · [程式](https://github.com/123qwedsa123/CodeScaff) | 腳本引導 RL／雙臂／DAgger | 訓練框架與最小範例公開；無專有機器人資產或驅動 | 折箱階段腳本轉能恢復的視覺 action-chunk policy；DINOv3、TSF-85 與紙箱物理需自建 |
| 115 | 2026 | [TouchMeter](https://arxiv.org/abs/2612.17163) · [專案](https://zijian-wu.github.io/TouchMeter/) | 觸覺事件／reward model | Code／Data／Model 均 Coming Soon | 用抓牢、滑移、折到位等事件監督折箱進度；非 TSF-85 即插即用 |
| 116 | 2026 | [WM4VLA](https://arxiv.org/abs/2612.17132) · [程式](https://github.com/ky-ji/WM4VLA) · [模型頁](https://huggingface.co/Kerwin0001/WM4VLA) | 執行時間對齊／world-model foresight | 訓練、蒸餾、加速與評估程式公開；HF 檔案本次未能獨立核實 | 依 committed actions 預測 chunk 執行時畫面；雙臂折箱需另接，觸覺安全不可依賴預測 |

2026-12-12 核對：三篇 v1 均為 12-10 UTC，12-11 arXiv 公告；完整用途／資料硬體／限制見 [日報](../daily/2026-12.md)。

## 2026-12-13 官方實質更新

- TouchCompass（108）：由 README-only 更新為模型架構與 Hephaestus 採集工具，完整訓練／推論／權重仍待釋出。
- Isaac Lab（45）：[MPMCollisionCfg](https://github.com/isaac-sim/IsaacLab/commit/4ce9ba862ea23bf7f3d77316fd867fd35e1ce836) 與 [Newton monitors](https://github.com/isaac-sim/IsaacLab/commit/b47385e31eae16db7cf3e233418be542d632dd7b)。前者非紙箱損傷本構模型，後者非實機安全層。
- 詳見 [當月日報](../daily/2026-12.md)。

## 2026-12-14 官方實質更新

- Isaac Lab（45）：[USD 吸盤 attachment 讀取與匯入修正](https://github.com/isaac-sim/IsaacLab/commit/356ed16b8f183862b580468c61b37e659ebc14f9)（12-13 14:29 臺北），供逆物流剛體吸取原型；僅單 box collider payload，不支援柔性紙箱吸附。
- Isaac Lab（45）：[Warp 1.20.1 deterministic camera 修正](https://github.com/isaac-sim/IsaacLab/commit/08aaa440ccb99b06a2ef604278c49e9456756941)（12-13 14:18 臺北），供 DINOv3 固定場景／seed replay 消融；非全系統確定性保證，atomic update 限制仍在。
- 均為 main 實作，未在本地 GPU／實機驗證；雙 xArm／雙 UR、TSF-85 介面與安全層須自建。詳見 [當月日報](../daily/2026-12.md)，不新增重複文獻 ID。

## 2026-12-15：新增／實質更新

| 117 | 2026 | [CollaParte／Fermata](https://arxiv.org/abs/2612.17541) · [程式](https://github.com/worv-ai/collaparte) | 雙臂時序／action leakage | 採集訓練評估配置有實作；HF資料權重未獨立核實 | 以wait目標／mask／gate避免支撐未就緒就出發；雙xArm／UR、TSF-85 ready cue需移植 |
| 118 | 2026 | [σ-Shift](https://arxiv.org/abs/2612.18007) | flow-WAM action sampling | 論文；未核實官方程式權重 | 中間噪音＋歷史先驗雙候選單次batch；非GAWM regression／ACT即插即用 |

- 117 v1為12-10 UTC，118為12-11 UTC；兩者列12-14 arXiv新公告，12-15核對。
- Isaac Lab（45）：[公開observation history布局與action_names](https://github.com/isaac-sim/IsaacLab/commit/cbad65e5eb08d2d4f72da08f2abf08d8663aed85)（12-15 08:08臺北）；可核對DINOv3／TSF-85／雙臂tensor欄位，非硬體同步。
- 詳細資料硬體、限制及深讀建議見[日報](../daily/2026-12.md)。

## 2026-12-16：3篇新收錄

| 119 | 2026 | [SG-Drift](https://arxiv.org/abs/2612.21461) | DINOv3／幾何融合／單步policy | 論文；未核實官方程式權重 | DINOv3＋DA3與training-time action refinement；可先做折箱視覺fusion消融，非world model或接觸安全層 |
| 120 | 2026 | [SAP](https://arxiv.org/abs/2612.19323) | 手眼空間／跨視角與機器人 | 論文；未核實程式資料權重 | 模擬生成camera EEF輔助標籤減少重錄action；原DINOv2，DINOv3與雙xArm／UR、TSF-85需改造 |
| 121 | 2026 | [Fin-Ray＋觸覺裝配](https://arxiv.org/abs/2612.19742) · [CAD／程式](https://github.com/mariabuschmann/Master-s-thesis-Buschmann) | 觸覺校正／CoP／柔順指 | CAD、訊號處理與結果公開；硬體特定需移植 | TSF-85法向分布／重心作抓偏修正基線；不可直接當滑移或6D pose，Xela係數與幾何不可照搬 |

三篇列12-15 arXiv公告；v1分別12-14、12-11、12-12 UTC。本次12-16核對，詳細資料／硬體、公開程度與限制見[日報](../daily/2026-12.md)。

## 2026-12-17：新增 RoboTouch 與兩項 Isaac Lab 更新

| ID | 年份 | 論文／資源 | 分類 | 公開狀態 | 雙臂飛機盒用途 |
|---:|:---:|---|---|---|---|
| 122 | 2026 | [RoboTouch](https://arxiv.org/abs/2612.24575) · [官方程式](https://github.com/yanglei18/RoboTouch) | 視觸覺故障／閉迴路評估 | 故障注入、adapter及範例公開，未實跑 | DINOv3視覺保持不變，測TSF-85斷流、延遲、飽和與左右錯配是否誤放行；雙xArm／雙UR需自接 |

- Isaac Lab（45）：[Newton 法向形變觸覺](https://github.com/isaac-sim/IsaacLab/commit/54ca09b39760a5b098216761e95ce85490211c00)，12-17 06:53 臺北；供模擬接觸、有效遮罩及觸覺資料介面測試，不是 TSF-85 壓力或紙板形變真值。
- Isaac Lab（45）：[OVXR 示範保留任務相機](https://github.com/isaac-sim/IsaacLab/commit/e9701a51917745ec147b1f32b727a515fb762fde)，12-16 09:43 臺北；CUDA 條件符合時可錄腕部／外部相機供 DINOv3 與動作對齊，未提供真機觸覺同步。詳見[日報](../daily/2026-12.md)。

## 2026-12-18：三篇新收錄與一項 Isaac Lab 更新

| ID | 年份 | 資源 | 分類 | 公開狀態 | 對折箱用途 |
|---:|:---:|---|---|---|---|
| 123 | 2026 | [雙 xArm 無力感測器的自適應導納](https://arxiv.org/abs/2612.27036) | dual-arm-force-estimation | 論文公開，未核實程式、資料或權重 | 先離線錄雙 xArm 6 的關節位置、速度、力矩，對照正常扣入、卡舌頂邊與受控空行程，並用影像／夾指觸覺或參考力標籤辨別是否早於壓皺。雙 UR 亦須重校；無外接力感測器指部署，訓練補償器仍需參考力與機器人動力模型。 |
| 124 | 2026 | [TrustIntervene：先預測修正後果](https://arxiv.org/abs/2612.26920) | world-model-recovery-intervention | 論文公開，未核實程式、資料或權重 | 把卡舌、扣槽、支撐板做成角色標籤，比較退開重對準和先請右臂補支撐兩種修法；先用幾何檢核做基線，再看 world model 能否減少無效重插。原文單 Franka FR3、每任務 30 條示範；雙 xArm／UR 需同步動作、角色遮罩／深度與失敗恢復資料。TSF-85 為自訂觸發，DINOv3 為可試的視覺介面。 |
| 125 | 2026 | [Cam-GRIP：利用相機幾何融合視角](https://arxiv.org/abs/2612.26913) | multi-view-camera-geometry | 論文公開，未核實程式、資料或權重 | 先用相同 DINOv3 特徵與動作頭，比較外部相機、腕部加外部相機、再加幾何關係；用已校正相機、腕部位姿同步、RGB／動作示範與移位測試集。觸覺仍獨立處理接觸，兩視角皆遮擋時無法保證辨識。 |

- Isaac Lab（45）：[匯出 USD 時本機化遠端資產](https://github.com/isaac-sim/IsaacLab/commit/f69e73fdb9638e77c70429cf2ad0d3a733ddb4ac)（2026-12-17 10:31 臺北）。供雙 xArm／雙 UR 現有 USD 場景重跑同視角，不是觸覺或紙板模型。

## 2026-12-19：四篇新論文與一項 Isaac Lab 更新

| ID | 年份 | 工作 | 分類 | 公開狀態 | 研究用途 |
|---:|---|---|---|---|---|
| 126 | 2026 | [GAF-WAM](https://arxiv.org/abs/2612.28387) | geometry-action-expert | 論文與專案；GitHub 僅 README | 對照雙臂折盒真機分鏡與卡舌幾何 |
| 127 | 2026 | [ForceLab](https://arxiv.org/abs/2612.28978) | force-history-ablation | 程式公開；資料待釋出 | 測 TSF-85／力矩歷史對頂槽偵測的增益 |
| 128 | 2026 | [FOCUS](https://arxiv.org/abs/2612.29411) | demonstration-observability | 論文；未核實程式 | 檢查單相機是否漏拍重試所需線索 |
| 129 | 2026 | [SwiftWAM](https://arxiv.org/abs/2612.29342) | latent-wam-asynchronous | 訓練與推論程式公開；權重檔未核實 | 用 DINOv3 滾動預測與短段動作重規劃 |

- Isaac Lab（45）：[Newton MPM 執行時材質設定](https://github.com/isaac-sim/IsaacLab/commit/ce7989df822966ebe5f40133f62886caa68a515f)，2026-12-18 20:06 臺北。新增以粒子索引或遮罩更改材質參數的 API 與讀回介面；公開程式與測試，未實跑。需相容 Newton MPM、粒子材質設定與區域遮罩。可在現有雙臂場景比較折線區與面板不同材質的接觸與視覺回應，但不是紙板折痕塑性或 TSF-85 校正模型。先用單道折線的實測力－角度校參才值得採用。

## 2026-12-20：Isaac Lab 3.1.0 正式發布

- Isaac Lab（45）：[v3.1.0 正式發行說明](https://github.com/isaac-sim/IsaacLab/releases/tag/v3.1.0)，2026-12-20 01:10（臺北）；[NVIDIA NGC 容器](https://catalog.ngc.nvidia.com/orgs/nvidia/-/containers/isaac-lab/3.1.0/layers)。這次新增的是正式版本及部署入口，不把前期已追蹤的 Newton 觸覺功能當新項目重列。 供雙臂折盒重播與 Newton 觸覺測試；非 TSF-85 校正，Newton OptiX 仍限剛體。詳見[日報](../daily/2026-12.md)。

## 2026-12-22：三篇摺盒相關研究與一項模擬更新

| ID | 研究 | 公開狀態與用途 |
|---|---|---|
| 130 | [CTR：雙臂學條件，不只學秒數](https://arxiv.org/abs/2610.26507v3) | 資料重排程式公開；測扶穩後才插舌 |
| 131 | [TacFRS：觸覺即時修正下一步動作](https://arxiv.org/abs/2612.30045) | 論文公開；測觸覺快迴路 |
| 132 | [GeoFirst／GC-WAM：把未來深度當主要訓練訊號](https://arxiv.org/abs/2612.29886) | 論文公開；測跨視角深度監督 |

- Isaac Lab（45）：[Newton VBD 圖著色修正](https://github.com/isaac-sim/IsaacLab/commit/a40f567843ee295b85d6324aba8b263cf298ea61)。2026-12-22 03:33（臺北）；Isaac Lab main 恢復 Newton VBD 的圖著色分組平衡，涵蓋獨立及耦合求解器，沒有改 API。官方重新跑了布料／可變形回歸；未核實回補 3.1.0，未本地實跑。若使用 VBD 紙板近似，可固定同一 USD、GPU、Warp 1.20.1 與接觸設定重跑，檢查卡頓或初始化失敗是否來自求解器，再收 DINOv3 或觸覺模擬資料。不適用於判定紙板塑性或真實 TSF-85；若不用 VBD 不必深讀。

[詳見日報](../daily/2026-12.md)。

## 2026-12-23：雙臂接觸、候選動作與觸覺校正

| ID | 項目 | 公開狀態與用途 |
|---|---|---|
| 133 | [FoCo-WAM：先比較哪個動作較容易卡住](https://arxiv.org/abs/2612.34891) | 程式與權重公告；比較候選接觸動作 |
| 134 | [雙臂接觸：刻意錄外觀看不出的阻力差](https://arxiv.org/abs/2612.32913) | 論文及展示；同外觀採不同阻力示範 |
| 135 | [Touch Has Memory：分開處理觸覺漂移與真正鬆動](https://arxiv.org/abs/2612.35391) | 論文；先校正 TSF-85 時間漂移 |
| 136 | [ShiftBack：開工前把畫面和起始姿勢一起對齊](https://arxiv.org/abs/2612.32225) | 官方程式；校正紙盒初始位置 |

[詳見日報](../daily/2026-12.md)。

## 2026-12-24：虛擬觸覺、觸覺編碼與中途恢復

| ID | 項目 | 公開狀態與用途 |
|---|---|---|
| 137 | [4DTac：用視覺幾何估計接觸](https://arxiv.org/abs/2612.36281) | 官方程式及權重；虛擬接觸圖對照 |
| 138 | [CAFT：把觸覺位置、力與歷史一起編碼](https://arxiv.org/abs/2612.36765) | 論文；TSF-85 力校正與短歷史 |
| 139 | [TouchICL：執行中出現異常就中斷動作段](https://arxiv.org/abs/2612.37035) | 專案展示；監控中斷與重試 |
| 140 | [微滑不等於快掉：分開標註擾動與失敗](https://arxiv.org/abs/2612.25707v2) | v2 論文；微滑與失敗分開標註 |

[詳見日報](../daily/2026-12.md)。

## 2026-12-25：插入重試、閉迴路觸覺與跨視角預測

| ID | 原始來源 | 分類 | 公開狀態 | 對雙臂飛機盒的用途 |
|---:|---|---|---|---|
| 141 | [LATCH：在模擬製造卡住，再示範怎麼救](https://arxiv.org/abs/2612.38887) | insertion-recovery-sim-to-real | 論文公開；專案頁占位，未核實程式、資料或權重 | 在模擬產生卡舌退回重試 |
| 142 | [Exo-UMI：用預期和實際觸覺的差修正下一步](https://arxiv.org/abs/2612.38187) | tactile-action-correction | 論文公開；未核實程式、資料或權重 | 只修正尚未送出的動作 |
| 143 | [WAM-Guard：用模型內部訊號抓失敗](https://arxiv.org/abs/2612.38068) | world-action-failure-monitor | 論文公開；未核實程式、資料或權重 | 比較卡舌警報的誤停率與提早量 |
| 144 | [MV-JEPA：多視角訓練，單相機部署](https://arxiv.org/abs/2612.39254) | multiview-latent-world-model | 官方程式、設定、逐回合結果公開；未實跑，權重未核實 | 訓練加腕部相機、部署只用外部單相機 |
| 145 | [Beyond Representation Collapse：好看的特徵不一定動得好](https://arxiv.org/abs/2612.39328) | jepa-action-decoder-finetuning | 論文與真機展示公開；未核實程式、資料或權重 | 比較凍結與微調 DINOv3、分開計接觸和扣入 |

[詳見日報](../daily/2026-12.md)。

## 2026-12-26：接觸力控制、動作段延遲與雙臂整合

| ID | 來源 | 日期（臺北） | 分類 | 公開狀態 | 折盒用途 |
|---:|---|---|---|---|---|
| 146 | [FORTE：把動作方向和接觸力分開](https://arxiv.org/abs/2612.40440) | 12/24 | force-target-closed-loop | 論文公開；未核實程式、資料或權重 | 動作方向與接觸力分開 |
| 147 | [SwiftRTC：縮短動作段交接延遲](https://arxiv.org/abs/2612.39884) | 12/24 | wam-action-chunk-latency | 論文公開；未核實官方程式或權重 | 量動作接段延遲與跳變 |
| 148 | [WAM vs. VLA：先分清楚未來監督的收益](https://arxiv.org/abs/2612.41454) | 12/25 | future-supervision-action-decoder-ablation | 訓練／評估程式與部分模擬權重公開；未實跑 | 做有無未來預測監督的公平對照 |
| 149 | [xArm ROS 2：雙臂、相機與 TF 分流](https://github.com/xArm-Developer/xarm_ros2/commit/e4c0ffd91f9827cd901bef3cd8025fdc97a22684) | 12/24 | dual-xarm-ros2-integration | 官方 Humble 分支程式公開；未實跑 | 避免左右臂／腕部相機日誌混線 |
| 150 | [Isaac Lab：用零件路徑區分同名連桿](https://github.com/isaac-sim/IsaacLab/commit/2fa6806ba3b2e90c69406acd766c3d863a1e8358) | 12/25 | isaac-lab-articulation-path-update | 官方 main 程式及測試公開；未實跑 | 核對腕部與夾爪連桿綁定 |

[詳見日報](../daily/2026-12.md)。

## 2026-12-27：一項接觸模擬實作更新

| ID | 工作 | 分類 | 公開狀態 | 折盒用途 |
|---:|---|---|---|---|
| 151 | [NablaEngine 1.1.0：並行測不同摩擦與接觸條件](https://github.com/sailab-ai/NablaEngine/releases/tag/v1.1.0)（2026-12-26） | 模擬／接觸參數 | 官方原始碼與 PyPI 套件公開；未實跑 | 用剛體近似批量篩選滑動與頂槽，再回 Isaac 驗證紙板與 TSF-85 |

[詳見日報](../daily/2026-12.md)。

## 2026-12-29：動作模型對照與腕部相機資料檢查

| ID | 原始來源 | 日期 | 公開狀態 | 折盒用途 |
|---:|---|---|---|---|
| 152 | [DM1-Flash：同一個模型比較推理與直接出動作](https://github.com/dexmal/opendm) | 2026-12-28 官方發布 | 官方權重與推論入口公開；未實跑，未核實 DM1-Flash 完整訓練流程 | 用同段折盒回放比較推理模式、直接出動作及延遲 |
| 153 | [Isaac Lab：相機輸出設定與相機／XR 後端更新](https://github.com/isaac-sim/IsaacLab/commit/2a457ecc6e9e56312e4c79c12193c3fc87339b34) | 2026-12-28 16:16／19:04（臺北） | 官方 main 程式及測試公開；未實跑、未核實回補正式版 | 分流 DINOv3 RGB 與插舌遮擋深度標註 |
| 154 | [Isaac Lab Viser：同時看 3D 場景和指定腕部相機](https://github.com/isaac-sim/IsaacLab/commit/c733f33aa4e9f39c42fb071dda385e2e8be53fda) | 2026-12-29 06:16（臺北） | 官方 main 程式及測試公開；未實跑 | 在 3D 場景旁目視檢查左右腕部遮擋 |

[詳見日報](../daily/2026-12.md)。

## 2026-12-31：夾爪事件稽核、雙臂接段與接觸修正

| ID | 原始來源 | v1 提交（臺北） | 分類 | 公開狀態 |
|---:|---|---|---|---|
| 158 | [Idle-Frame Removal Can Erase Gripper Events](https://arxiv.org/abs/2612.46019) | 12-29 14:19 | dataset-event-audit | 審核程式與實驗紀錄公開；無相機影像，未實跑 |
| 159 | [Resume, Don't Restart: Replanning without Progress Regression in Action-Chunked Robot Policies](https://arxiv.org/abs/2612.46317) | 12-29 17:56 | action-chunk-progress-alignment | 論文公開；未核實官方程式或權重 |
| 160 | [TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation](https://arxiv.org/abs/2612.46047) | 12-29 14:45 | tactile-context-and-local-refinement | 論文公開；未核實官方程式、資料或權重 |
| 161 | [MixWorld: Sim-and-Real Co-Training for Robotic World Models](https://arxiv.org/abs/2612.47093) | 12-30 02:15 | sim-real-off-nominal-world-model | 論文公開；未核實官方程式、資料或權重 |

[詳見日報](../daily/2026-12.md)。

## 2026-12-31 回溯補登：9–12 月雙臂失敗偵測與恢復

本次為回溯補登，非當日新作；日期為 arXiv UTC，未特別列年份者為 2026 年。162–169 為期間內首發或有版本修訂，170–171 為區間外既有對照。不重建或改寫舊日報。雙臂摺紙盒與逆物流是遷移建議，不是原論文實證。

| ID | 工作 | 提交／修訂（UTC） | 分類 | 公開狀態 |
|---:|---|---|---|---|
| 162 | [LIBERO-RECOVER](https://arxiv.org/abs/2609.05178) | 09-04 v1；11-03 v4 | recovery-benchmark | 論文、評估程式與資料入口公開；未實跑 |
| 163 | [FaRe: Causal-History Test-Time Scaling](https://arxiv.org/abs/2609.18016) | 09-16 v1 | wam-history-rollback | 論文公開；官方可執行程式未核實 |
| 164 | [FAR: Failure-Aware Retry](https://arxiv.org/abs/2607.01111) | 07-01 v1；10-07 v2；12-30 v3 | failed-retry-adaptation | 官方原始碼與專案頁公開；未實跑 |
| 165 | [Which Hand Was Late?](https://arxiv.org/abs/2610.37533) | 10-27 v1 | bimanual-failure-attribution | 論文公開；官方程式與資料未核實 |
| 166 | [OopsieRecover](https://arxiv.org/abs/2611.08462) | 11-05 v1 | semantic-recovery-learning | 論文和作者展示公開；程式與權重未核實 |
| 167 | [VLAs Execute, Code Recovers](https://arxiv.org/abs/2611.32245) | 11-24 v1；11-26 v2 | geometric-skill-repair | 論文公開；官方程式未核實 |
| 168 | [FoMo-FD](https://arxiv.org/abs/2607.27511) | 07-29 v1；11-25 v2 | action-conditioned-failure-detection | 論文及官方程式公開；未實跑 |
| 169 | [PLAMI](https://arxiv.org/abs/2612.19034) | 12-11 v1 | robot-agent-selective-intervention | 論文與官方程式公開；未實跑 |
| 170 | [SAFE（區間外對照）](https://arxiv.org/abs/2506.09937) | 2025-06-11 v1；10-30 v2 | vla-internal-failure-detection | 論文與官方原始碼公開；未實跑 |
| 171 | [SurgicalMamba（區間外對照）](https://arxiv.org/abs/2605.14889) | 05-14 v1；08-18 v4 | online-phase-recognition | 論文及作者程式公開；未實跑 |

[方法與實驗建議](../daily/2026-12.md)。

## 2027-01-01：失敗介入、連鎖故障與恢復驗證

| ID | 原始來源 | 分類 | 公開狀態 |
|---:|---|---|---|
| 172 | [Interject: Measuring the Value of Interrupting a Robot Policy](https://arxiv.org/abs/2612.48327) | paired-intervention-validation | 官方程式及資料入口公開；未實跑 |
| 173 | [RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps](https://arxiv.org/abs/2612.47970) | chained-bimanual-recovery-benchmark | 官方評估程式庫公開；未實跑 |
| 174 | [TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation](https://arxiv.org/abs/2612.47800) | bimanual-progress-disturbance-benchmark | 論文與作者專案材料可檢閱；完整程式與資料下載未核實 |
| 175 | [Do Successful World Model Rollouts Survive Action Replay?](https://arxiv.org/abs/2612.47436) | world-model-recovery-verification | 論文公開；官方程式與資料未核實 |

[詳見日報](../daily/2027-01.md)。

## 2027-01-02：重試換招、事件進度與失敗負例

| ID | 原始來源 | 分類 | 公開狀態 |
|---:|---|---|---|
| 176 | [RecoverScope: Physical-State Scoped Skill Recovery for Robot-Use Agents](https://arxiv.org/abs/2612.49571) | state-scoped-recovery | 論文公開；官方 repo 標示程式待發布 |
| 177 | [RoboMME-Tempo: Benchmarking and Mitigating Temporal Shortcuts in Robotic Memory](https://arxiv.org/abs/2612.50651) | tempo-invariant-progress | 論文公開；未核實官方程式或資料 |
| 178 | [CFG-DAgger: Learning from Corrections, Steering Away from Mistakes](https://arxiv.org/abs/2612.51021) | negative-rollout-guided-action | 論文公開；未核實官方訓練程式或權重 |
| 179 | [Ora: Real-Time, Long-Context Robot Intelligence](https://arxiv.org/abs/2612.49210) | interleaved-reasoning-action-recovery | 官方權重與推論程式公開；未實跑 |

[詳見日報](../daily/2027-01.md)。
