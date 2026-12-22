# 紙箱、可變形物體與參數化模擬

目前歷史清單中，真正直接針對「瓦楞紙箱越壓越軟、永久凹陷、回彈逐步下降」且同時提供 Isaac 可直接套用參數模型的工作仍不足。相關方法可拆成三層使用。

## 1. 材料與狀態估計

- [Online Adaptation to Latent Physical Properties](https://arxiv.org/abs/2611.06118)：將不可見的材料參數視為 latent，從短期互動在線估計。適合紙厚、含水率、摩擦、回彈差異。
- [Physical Diffusion Policy](https://arxiv.org/abs/2611.04493)：把 MPM／3D Gaussian 模擬先驗引入 policy，適合比剛體接觸更細的形變。
- [Cosmos](https://arxiv.org/abs/2501.03575)：可生成與擴增視覺資料，但不能直接提供可信的力學參數。

## 2026-11-13 新增

- [From Prediction to Action: Learning Physical Context for Deformable Linear Object Manipulation](https://arxiv.org/abs/2611.14274)：在同一控制 backbone 下比較真實物性、估計物性與互動歷史。估計物性較會預測下一形狀，卻沒有帶來控制增益；互動歷史反而使 executed error 降低 9.9%，且能從模擬 zero-shot 到實機。對紙箱的實際含義是：不要只追求精準估計 Young's modulus 或摩擦係數，還要把最近幾次壓折的影像、腕力／力矩、TSF-85 壓力與 action 放進 policy context。程式仍待錄取後公開。

## 2026-11-14 新增

- [Single-View RGB-D Force–Deformation Estimation](https://arxiv.org/abs/2611.15650)：Franka 以單一腕部 RGB-D 相機、內部力估計與接觸前後點雲估計被壓物體的凹陷體積，並展示重複壓入後的累積永久形變定位。可直接改成 UR 腕部相機＋腕 F/T／TSF-85，建立紙箱「力—凹陷體積—殘留形變」資料；樣本量很小且模型 R² 僅 0.440，適合作量測流程參考，不宜直接拿其 MLP 當控制模型。
- [Alloy](https://arxiv.org/abs/2611.16312)（[開源程式](https://github.com/argonrobotics-ai/alloy)）：在同一 scene 與 control step 中耦合剛體機器人、cloth、soft body、液體與顆粒，支援平行 worlds、CPU 與 NVIDIA GPU。可先用 VBD cloth／soft-body 加上折線區材料差異做紙箱原型；但它不是 Isaac Lab extension，UR、感測器、碰撞與 domain randomization 需另建，且目前是 API 可能變動的 0.x 版本。

## 2026-11-16 實質更新

- [Alloy 0.1.4](https://github.com/argonrobotics-ai/alloy/commit/7c3a369e048ac50d1b7f8c4146da7c0e55772ca8)（版本變更紀錄標示 2026-11-14；GitHub 提交為 2026-11-15）：新增 Pillow 基礎依賴並升級內附 Newton 1.8.0。對紙箱實驗最重要的是：機器人或運動治具旁的箱體不再長時間微幅抖動；多 world 的機器人、地板與焊接物件能正確使用各自起始位姿；cloth resolution 文件與錯誤警告更準確；SDF／mesh 與液體、砂粒共存時不再配置無用的大量 soft-contact 空間。這些修正提升紙箱堆疊、布／軟體原型與平行 domain-randomization 的可信度，但仍未提供瓦楞紙板的彈塑性損傷模型，需自行建立折線剛性、永久變形與剛性衰減。

## 2. Isaac 中建議的參數化

紙箱不應只用單一線彈性參數。至少保留：

| 參數 | 意義 | 可觀察量 |
|---|---|---|
| 初始彈性模數 | 未受損箱板剛性 | 初次壓入的力—位移斜率 |
| 屈服應變／屈服力 | 開始永久凹陷的位置 | 卸載後殘留位移 |
| 塑性硬化／軟化 | 多次壓折後的剛性變化 | 第 n 次循環的斜率 |
| 損傷變數 | 折痕／壓潰累積 | 峰值力衰減與永久形變 |
| 阻尼 | 動態回彈速度 | 放手後的振盪與回復時間 |
| 摩擦係數 | 夾爪與箱板滑移 | TSF-85 壓力中心位移 |
| 折線轉動剛性 | 沿預折線的抗彎 | 折角—力矩曲線 |
| 回彈係數 | 卸載後角度恢復 | 目標角與最終角差 |

建議以「彈塑性＋損傷」而非單純降低 restitution 表示越凹越軟。restitution 主要描述碰撞反彈，不能完整表達紙板的壓潰、折痕與永久變形。

## 3. 實驗辨識流程

1. 做單板壓入—卸載循環，量測力、位移與殘留凹陷。
2. 對同一位置重複 5–10 次，擬合剛性衰減與損傷。
3. 做預折線三點彎曲或轉角試驗，辨識折線轉動剛性與回彈。
4. 用 TSF-85 量接觸面積與壓力中心，搭配腕 F/T 校正總力。
5. 將辨識參數做 domain randomization，而不是只用一組「看起來像」的值。
6. 以真實紙箱的力—位移曲線、回彈角與最終形狀校驗模擬。

## 平台

- [Isaac Lab](https://github.com/isaac-sim/IsaacLab)：雙臂、感測器、碰撞與學習框架。
- [RoboTwin 2.0](https://github.com/RoboTwin-Platform/RoboTwin)：先驗證雙臂 policy 流程與 benchmark。
- [TactileLab](https://arxiv.org/abs/2611.07881)：未來可作觸覺模擬參考，但程式尚未完整公開。

完整清單見 [總索引](master_index.md)。

## 2026-11-26 新增

- [FabricBench](https://arxiv.org/abs/2611.31577)（[專案頁](https://fabricbench.github.io/)）：以 Newton 上的 contact-driven deformable solver 做雙臂布料抓取、保持、釋放、遮擋恢復與長序列折疊，不靠人工 attachment；並把初始形變、外觀與材料參數分開控制。紙箱雖不是布，但可直接借用「初始形變比外觀擾動更重要」、雙臂摩擦抓持與 outcome-based folding 指標。其材料模型仍是布料的密度／厚度／拉伸／剪切／彎曲／阻尼／摩擦，不能取代瓦楞紙板的屈服、損傷與折線轉動剛性。模擬器、10K 資產、示範與評估碼尚未公開。

## 2026-11-30 實質更新

- [Isaac Lab：Newton Steel heterogeneous tabletop preset](https://github.com/isaac-sim/IsaacLab/commit/d96ddede59c6910813e8c41681cdab89ee429be0)：`IsaacContrib-TableTop-PickPlace-Franka` 可用 `physics=newton_steel` 切換 Steel solver；預設 MJWarp 改為 pyramidal friction cone，單 world buffer 從 `4096/4096` 降為 `2048/512`。官方 RTX 5090 零動作測試中，4096 environments 的 solver window 快約 35.1%，但完整 environment step 約相同；這不是操作成功率或數值一致性驗證。可借用同一場景比較折箱接觸穩定性、摩擦與效能，但目前只有 Franka rigid tabletop，沒有 UR、TSF-85 或紙箱彈塑性；4096 環境還需把 `max_triangle_pairs` 提高到 67,108,864 才完成壓力測試。

## 2026-12-03：Isaac Lab deformable 多環境索引修正

- [Bind deformable state and materials in clone-plan order](https://github.com/isaac-sim/IsaacLab/commit/467b34575a08c73e5da40b9e61f3c3a202221916)：當環境數達兩位數時，舊 wildcard 順序會把 `env_2` 與 `env_10` 對錯，造成 nodal state、kinematic target、material 或 geometry 寫入錯誤環境。修正後依 clone plan 展開明確路徑。
- 紙箱實驗用途：可安全平行化不同楊氏模數、阻尼、摩擦、塑性／回彈近似參數；否則 domain randomization 標籤與實際材料狀態可能錯配。
- 限制：這是索引與 binding 修正，不會自動提供瓦楞紙的彈塑性／損傷模型；surface mesh 放在 asset root 的另一項 cloning 問題仍未由此修正。


## 2026-12-13：3 項官方實質更新（非新增論文）

日期採 Asia/Taipei。本次僅更新既有 TouchCompass（108）及 Isaac Lab（45），不新增重複文獻 ID。本次為官方原始碼／文件靜態查核，未在實機或 GPU 執行。

### 2｜Isaac Lab：可參數化 MPM collider 接觸設定

- 更新：2026-12-12 09:08，[官方提交](https://github.com/isaac-sim/IsaacLab/commit/4ce9ba862ea23bf7f3d77316fd867fd35e1ce836)。
- 新意：新增 MPMCollisionCfg，將 per-shape margin（m）、friction、adhesion（Pa）、projection_threshold（m）透過 collision_props 寫進 USD，再由 Newton importer／clone／finalize 保留。None 不寫入，0 是明確設定；值在模型建立時讀取，建好後改 USD 不影響運行中 solver。Rigid contact 設定不被改寫。
- 公開程度：已合併 main 的實際程式／測試。官方回報 focused schema/solver tests 67、擴大 schema-writer tests 101 passed，含 CUDA clone 後材質檢查；不等於已驗證紙箱折疊。
- 具體用途：若紙箱原型採 Newton MPM，可為夾爪與桌面分開掃描摩擦、接觸間距與黏著，檢查撐板／滑動／壓折行為；可配對 DINOv3 影像與實測 TSF-85 接觸資料做校正。但這些是 collider 參數，不是紙板 Young's modulus、折痕剛度、屈服、累積損傷或回彈模型，不能實現「越凹越軟」本構規律。
- 所需：相容 Newton／Isaac Lab main、MPM 場景與材料／網格設定；實機對應需要壓入／滑動校正資料，無需為此新增相機。若用 shell／rigid-hinge 紙箱模型，本設定不直接適用。
- 深讀：僅採 MPM 時優先；先用簡化壓入／滑動試片，分離物性與接觸設定，避免把 margin 調大當成材料變軟。


## 2026-12-19：四篇新論文與一項 Isaac Lab 更新

- Isaac Lab（45）：[Newton MPM 執行時材質設定](https://github.com/isaac-sim/IsaacLab/commit/ce7989df822966ebe5f40133f62886caa68a515f)，2026-12-18 20:06 臺北。新增以粒子索引或遮罩更改材質參數的 API 與讀回介面；公開程式與測試，未實跑。需相容 Newton MPM、粒子材質設定與區域遮罩。可在現有雙臂場景比較折線區與面板不同材質的接觸與視覺回應，但不是紙板折痕塑性或 TSF-85 校正模型。先用單道折線的實測力－角度校參才值得採用。

## 2026-12-22：三篇摺盒相關研究與一項模擬更新

- Isaac Lab（45）：[Newton VBD 圖著色修正](https://github.com/isaac-sim/IsaacLab/commit/a40f567843ee295b85d6324aba8b263cf298ea61)。2026-12-22 03:33（臺北）；Isaac Lab main 恢復 Newton VBD 的圖著色分組平衡，涵蓋獨立及耦合求解器，沒有改 API。官方重新跑了布料／可變形回歸；未核實回補 3.1.0，未本地實跑。若使用 VBD 紙板近似，可固定同一 USD、GPU、Warp 1.20.1 與接觸設定重跑，檢查卡頓或初始化失敗是否來自求解器，再收 DINOv3 或觸覺模擬資料。不適用於判定紙板塑性或真實 TSF-85；若不用 VBD 不必深讀。
