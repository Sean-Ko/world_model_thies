# World-action model、latent action 與 action decoder

## 最優先

1. [GAWM](https://arxiv.org/abs/2610.37091)：凍結 DINOv3，把每個相機 view 壓成少量 token，預測兩個未來 horizon，再由 action decoder 一次輸出 action chunk。它最符合「單相機 DINOv3＋雙臂折箱」，但目前只能完整重跑推論／評估，訓練仍缺。
2. [LaWAM](https://arxiv.org/abs/2606.15768)：作為 dynamics-aware latent world-action model 的主要比較組。重點是比較 latent 預測如何參與 policy，而非只看 benchmark 分數。
3. [WAVE-0](https://arxiv.org/abs/2610.18568)：以 π0.5 為底，把 latent action plan 轉成 future representation，再反饋 action expert。程式、兩階段訓練 recipe 與 checkpoint 較完整，適合做「可運作的強模型」對照。
4. [ACT](https://arxiv.org/abs/2304.13705)：沒有 world model，但 action chunking 簡單、穩定，是判斷 GAWM/LaWAM 是否真的帶來價值的必要基線。
5. [Diffusion Policy](https://arxiv.org/abs/2303.04137)：多峰 action 分布與接觸軌跡基線。

## 2026-11-11 新增

- [SWAM](https://arxiv.org/abs/2611.12870)：以約 47,000 小時的一般影片、第一人稱影片、UMI 與 robot demonstrations，研究如何在加入 action supervision 時維持 language-video alignment。官方已釋出[訓練／RoboTwin 評估程式](https://github.com/shaaaaron/SWAM)、[資料](https://huggingface.co/datasets/FreDERicia/SWAM-Pretrain)與權重。對目前最有價值的是資料配比、action branch 與跨模態 supervision，不是重做全量預訓練。
- [World In-Context Learning / RoboScript](https://arxiv.org/abs/2611.12885)：不靠梯度微調，從一次示範在模擬器 rehearsal，將結果保存為 Task Memory。官方 repository 已含 RoboTwin 2.0 完整評估流程、cuRobo 與視覺服務，但 real-robot deployment code 仍列為 TODO。

## 2026-11-13 新增

- [Elastic-WAM](https://arxiv.org/abs/2611.14257)（[專案頁](https://lihaitian.com/Elastic-WAM/)）：不再固定 future denoising 預算，而是依狀態決定何時 commit、去噪步幅與更新的空間 tokens。對長序列雙臂折箱的價值是降低 WAM latency，並讓計算集中在折線、接觸區與被操作箱板；目前未見官方程式。
- [MetaWAM](https://arxiv.org/abs/2611.14365)（[程式／權重](https://github.com/showlab/MetaWAM)）：以固定頻域 slots 將 action、proprioception、future state 與 value 壓成單一 meta-frame，不新增 encoder／decoder。官方已公開 RoboCasa、LIBERO 與 Franka 的訓練、推論、資料介面、設定與 checkpoints；若加入 TSF-85，最合理做法是先保留固定 tactile slots，再測視覺與觸覺頻帶是否互相干擾。
- [OnlyAct](https://arxiv.org/abs/2611.14420)：從 V-JEPA 2 的 frame-pair 表徵做無標籤對比適配，強化動作訊息並抑制場景洩漏。可用大量未標註折箱影片學 latent action，再以少量雙 UR demonstrations 對齊實際 action；目前未見官方程式。

## 2026-11-14 新增

- [SALA](https://arxiv.org/abs/2611.17110)：不用成對的人類／機器人資料，而是利用動作文字描述的語意相似度，將人類 latent action 拉向相對應的 robot latent，再以 robot action reconstruction 固定控制意義。可用人類折箱影片補足雙 UR 示範不足，但文字標註必須細到「翻左板、壓折線、保持、換手」等原子動作；目前未見官方程式。
- [FLUX-mimic](https://arxiv.org/abs/2611.15974)（[專案頁](https://www.mimicrobotics.com/blog/video-action-models-for-data-efficient-industrial-manipulation)）：預訓練影片 backbone 與 action expert 做 joint video-action flow matching，推論時只做一次 backbone denoising，不需完整生成影片。官方在 Franka 靈巧手與 Trossen 夾爪兩種雙臂平台測試；適合比較「ACT＋DINOv3」與「影片預訓練＋action expert」在少量折箱資料下的差異。尚未見官方程式或資料下載。

## 2026-11-17 新增

- [LASR](https://arxiv.org/abs/2611.17775)：不是新 policy，而是檢查 latent 是否真的「含動作」的離線量尺。它用同一 predictor、held-out episodes、正負控制，比較 latent 對真實 action／物理狀態變化的額外預測支持；可用來審核 LaWAM、GAWM-like 與 DINOv3 adapter，避免把任務 ID、時間進度或當前狀態誤當 action grounding。目前未見官方程式，需依論文自行實作。

## 2026-11-18 新增

- [ThinkWAM](https://arxiv.org/abs/2611.21258)（[程式](https://github.com/HaoyunT/Thinkwam)、[權重](https://huggingface.co/Adrain11/ThinkWAM)）：先用同一 ActionDiT 提出完整 action chunk，再以該 proposal 修正近／中／遠 future latents，第二次通過 action head 產生真正執行的 chunk。官方已提供 LIBERO、RoboTwin 2.0、RoboCasa24 的資料介面、五組訓練 recipe、評估腳本與三個推論 checkpoint；完整 paper recipe 約需四張 A100 80GB。對雙 UR 折箱最實際的做法是保留 proposal–rethink–refine 結構，但縮小 backbone，觀察第二次 action 是否降低折線偏差、碰撞或過壓，而不是直接重做全量模型。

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


## 2026-11-20 新增

- [Phoenix](https://arxiv.org/abs/2611.24938)（[程式](https://github.com/Anyverse-Dynamics/Phoenix-MWA)、[模型](https://huggingface.co/AnyverseDynamics)）：以 VGGT 類幾何教師與 V-JEPA 時序教師蒸餾 DINOv3，CS-VAE 保留空間結構，再聯合預測未來 latent、外觀與 action。官方已公開多分支訓練碼、設定與預訓練權重，但完整 resources／原始資料不隨 clone 提供；論文全量訓練為 224 GPU，現階段應把 encoder／checkpoint 當比較組，不應重做預訓練。
- [DiWALI](https://arxiv.org/abs/2611.24836)（[專案頁](https://diwali.cs.uni-freiburg.de/)）：逆動力模型由相鄰影像推 16D latent action，另用 robot play 學 latent-to-command decoder；diffusion policy 可從無 action 標籤的人類示範學技能，再在 learned world model 內用 RL 改善。可把人類折箱影片轉成 latent skill，但仍需雙 UR robot play 完成 embodiment grounding。官方論文稱程式與資料已在專案頁公開，本次無法直接檢查下載檔案。
- [LaST1.0](https://arxiv.org/abs/2611.23974)：不重建完整未來畫面，而是從未來腕部視角取得幾何感知、控制導向 latent，並用輕量 patch embedder 與 LaST-Attention 建模跨模態時空關係。對雙臂折箱的直接價值是把監督集中在手臂—箱板接觸與局部幾何；目前未見官方程式或權重，先作設計參考。

## 2026-11-21 新增

- [O²LaF](https://arxiv.org/abs/2611.26617)（[專案頁](https://showlab.github.io/o2laf/)、[預告倉庫](https://github.com/showlab/O2LaF)）：讓同一預訓練 video DiT 以兩個 LoRA 分別成為 inverse dynamics 與 forward dynamics，從無 action 標籤影片學 32D latent action。可先用人類／機器折箱影片預訓練，再以少量雙 UR 資料學 latent-to-command decoder；但倉庫目前只有 README，程式與權重仍標示 Coming soon。
- [CauSyncVLA](https://arxiv.org/abs/2611.25667)：以因果 latent world model 將延遲視覺 anchor、已執行 state/action history 推估成「現在」的 perceptual memory，再用 PFWS 修正尚未執行的 action horizon。對雙 UR 與相機／觸覺不同頻率最有價值；目前未見官方程式，需自行重現核心模組。
- [PhysVAM](https://arxiv.org/abs/2611.26105)（[專案頁](https://metarobo.github.io/physvam.github.io/)）：不生成未來畫面，改預測 4、8、16、32 步後的任務價值並以 gated cross-attention 引導 32-step action chunk。折箱可把折線誤差、接觸穩定、箱體成形與過壓設成進度訊號；需要成功與失敗軌跡，目前未見可下載程式、資料或模型。


## 2026-11-24 新增

- [ViewDreamer](https://arxiv.org/abs/2611.26981)（[專案頁](https://matchlab-imperial.github.io/ViewDreamer/)、[官方倉庫](https://github.com/MatchLab-Imperial/ViewDreamer)）：每個相機保留單視角生成路徑，只透過共享 slots 交換跨視角資訊，因此可接受 1–4 個、順序與位置不同的相機。這最直接對應「雙腕部＋外部相機」在折箱遮擋下的融合；但官方所稱 code 倉庫目前只有專案網站素材，沒有訓練／推論程式或權重，不能直接重現。
- [LoCo-WAM](https://arxiv.org/abs/2611.26853)：在每個 episode 內，利用策略執行後的新畫面更新 video expert 的低秩 adapter，結束後重設；短輸入視窗因此能攜帶更長的歷史。適合記住折板已翻起、曾發生滑移或視角已被遮住等狀態；目前只有論文，且實機上必須限制線上更新範圍，避免接觸階段漂移。
- [LS-MBPO](https://arxiv.org/abs/2611.27645)：不生成完整影片，而是在 latent world model 裡以短 rollout 反覆修正 frozen VLA action chunk 的局部 subchunks，並用由後往前的課程降低長序列誤差。可把 ACT／GAWM 類 14D 雙臂 chunk 當 base，再學小幅 residual；目前未見官方程式或權重，先作 action-refinement 設計參考。
- [Skill-JEPA](https://arxiv.org/abs/2611.26825)（[程式](https://github.com/tcouso/Skill-JEPA)）：用 state-conditioned VAE 將短 action sequence 編成標準 Gaussian latent skill，讓 world model 的訓練分布與 CEM／MPPI 等 planner 的取樣分布一致。官方已公開資料下載、Hydra 設定、訓練、評估、消融與作圖腳本；可先在 Push-T 驗證，再把 decoder 換成雙 UR 的同步 action chunk，但沒有現成 Isaac／UR 介面。

## 2026-11-25 新增

- [FlexWAM](https://arxiv.org/abs/2611.30024)（[程式](https://github.com/FlexWAM/FlexWAM)、[專案頁](https://flexwam.github.io/)）：以跨視角 attention、觀測條件式 router 與 counterfactual view-credit critic，動態選擇外部／左右腕部相機。官方已公開模型、資料介面、訓練與部署流程，但任務資料及完成權重未見明確下載；最適合先把 DINOv3 dense tokens 接入 router，測試遮擋、抓取、壓折階段的視角權重。
- [MAWAM: Joint Imagination](https://arxiv.org/abs/2611.29501)（[程式](https://github.com/EmbodiedCity/MAWAM.code)、[模型](https://huggingface.co/EmbodiedCity/MAWAM)、[資料](https://huggingface.co/datasets/EmbodiedCity/MA-Bench)）：在同一 causal diffusion transformer 裡沿 agent 軸共同預測兩臺機器人的未來觀測與 action。七項 benchmark、700 組同步示範、訓練／推論／評估碼與權重已公開；可借用 agent mask、角色指令與同步 action layout，改成兩臺 UR 的撐板／翻板／壓折分工。

## 2026-11-26 新增

- [PreWAM](https://arxiv.org/abs/2611.31901)：先比較 future-prediction space，再以 pretrained DINO features 建立 Residual World Prediction，同時預測相對狀態變化與結果 future state；Temporal-Scale Prediction 另以時間距離區分短期動作與長期狀態演化。可直接設計 GAWM-like 消融：絕對 future tokens、current-relative residual、兩者並用。現階段未見官方程式、資料或權重。
- [HiMoDex](https://arxiv.org/abs/2611.31782)（[專案頁](https://anonymous.4open.science/w/research-website-BAB4/)）：先用 119 萬個同步時間步把視覺、指尖觸覺、腕力矩與聲音學成分層 world-state embeddings，再凍結表徵並訓練共享的 action-generation／future-state transformer。對 TSF-85＋DINOv3 的啟發是先學感測器表徵再接 action head；但程式與資料目前仍只是承諾公開。

## 2026-11-27 新增

- [M²-WAM](https://arxiv.org/abs/2611.33710)：為視覺與已執行 action prefixes 分別建立 dense short-term memory 與固定容量 associative long-term memory，透過 layer-wise retrieval 供 action generation 使用。對折箱可記住已完成的翻板、換手、暫停與遮擋前狀態，而不讓記憶成本隨 episode 長度無限增加；目前未見官方程式或權重。
- [WAtcher](https://arxiv.org/abs/2611.34124)（[程式](https://github.com/maxiaovivi/WAtcher)、[專案頁](https://zyshan0929.github.io/WAtcher/)）：先讓 WAM 提出 16×14 chunk，再由 Safe-Guard 在執行前評分風險。公開版可下載 RoboTwin 政策權重並執行同步 gate，亦提供 Efficient-WAM 三階段訓練流程；但現有 safety head 不讀 imagined frames，高風險時只停止，完整 Safe-Guard 訓練、約 25K hazard data 與 bounded retreat 仍 Coming soon。

## 2026-12-04 新增

- [BiWAM](https://arxiv.org/abs/2612.01138)（[專案頁](https://frank-f2022.github.io/projects/BiWAM)、[官方倉庫](https://github.com/Frank-F2022/BiWAM)）：把共享場景拆成左右臂各自的 visual state，再讓每一臂的 future consequence 讀取兩臂先前 joint actions，最後輸出同步 14D action chunk。這比把雙臂直接塞成單一 token 更貼近「一臂撐板、另一臂翻板／壓折」的因果互動；但官方倉庫目前仍為空白，不能直接重現或微調。
- [JAM](https://arxiv.org/abs/2612.00657)（[程式](https://github.com/lixuan27/JAM-official)）：world stream 與 action stream 在每層雙向交換資訊，並加入 embodiment-agnostic 的 2D Motion Tracks，使無 action 的人類影片也能參與預訓練；部署時可只輸出 action，不必生成未來影像。公開程式包含模型、flow-matching objective、FSDP 訓練、六種推論模式與離線評估，但缺資料準備、資料設定、checkpoint、實機 LoRA 與 benchmark 閉迴路 client，屬「部分可執行」而非完整復現。

## 2026-12-11：3 項新增／官方實質更新

核對日期：2026-12-11。以 arXiv 新公告與官方程式更新判斷新鮮度，以下 v1 提交日不等於本次收錄日。已比對 master_index.md 與 references.csv 去重。研究用途屬移植建議，不表示作者已完成雙 xArm／雙 UR 紙箱折疊。

### 113｜DejaWorld：In-Context Dynamics Grounding

- 原始連結：[論文](https://arxiv.org/abs/2612.15199)、[全文](https://arxiv.org/html/2612.15199v1)、[專案](https://dejaworld.github.io/)。v1：2026-12-09 15:55 UTC／臺北 12-09 23:55。
- 新意：相同數值 action 在不同機器人、相機與座標約定可能產生不同影像效果；以 query-dependent selector 從本設定的過往 video-action segments 選 context，讓 frozen video world model 依經驗預測候選動作後果，而非每次換設定就微調。它是 action-conditioned world model，不是直接輸出動作的完整 WAM。
- 公開狀態：論文與專案公開；官方頁僅提供 paper／arXiv，未見程式、資料或權重下載，不標可執行。
- 所需資料／硬體：帶時間對齊的 RGB、action、episode history／experience bank；預測與候選動作評分計算。官方有單／雙臂與不同視角評估，但不能宣稱已支援 xArm／UR 折箱或 TSF-85；沒有現成 checkpoint 時不能估計本機顯存門檻。
- 具體用途：將紙箱撐板、翻板、壓折與恢復片段存為有階段／相機／控制約定的經驗庫；先檢索相似互動，再檢查候選動作是否失去支撐。DINOv3 可作自建檢索基線，TSF-85 可作額外接觸分組，但這是研究延伸，不是作者已公開的模組。不得讓未來畫面進入 query context；經驗庫要分訓練／測試，並記錄累積損傷與折痕歷史，避免把不可逆變形當同一狀態。
- 深讀：值得讀經驗選擇與資料切分設計，短期重現優先度低於 RobotDLSS；它不直接估紙箱彈塑性，也不保證 imagined video 物理正確。


## 2026-12-12：3 篇新收錄（arXiv 12-11 公告）

核對日期：2026-12-12。以下 v1 均於 2026-12-10 UTC 提交、列入 12-11 cs.RO 公告；提交時間不等於本次收錄時間。已比對 master／CSV 去重。用途為雙 xArm／雙 UR 紙箱折疊與逆物流的移植建議，非作者已驗證該任務。

### 116｜WM4VLA：用執行時刻的預測畫面補償延遲

- 原始連結：[論文](https://arxiv.org/abs/2612.17132)、[全文](https://arxiv.org/html/2612.17132v1)、[專案](https://wm4vla.github.io/)、[程式](https://github.com/ky-ji/WM4VLA)、[訓練指南](https://github.com/ky-ji/WM4VLA/blob/main/metaworld/README.md)、[官方模型頁](https://huggingface.co/Kerwin0001/WM4VLA)。v1：2026-12-10 17:13:33 UTC／臺北 12-11 01:13。
- 新意：依已承諾執行的 action prefix 與實測排程 horizon，直接預測下一個 chunk 開始執行時的影像，再交給 VLA；不生成中間所有影格。WM4VLA 可接 frozen policy；WM4VLA+ 額外讓 policy 適應預測畫面。world-model 自己的延遲也要算入 horizon。
- 公開狀態：模型／資料處理／訓練／蒸餾／加速與 Meta-World、Kinetix 評估程式及設定有實際內容，非 README 占位；metaworld README 提供完整階段與 LeRobot v2.1 meta/tasks.jsonl 相容性提醒。README 宣稱 HF 含 LightVAE、Cosmos 1-step、policy、norm_stats 等 checkpoints，但本次 HF tree 讀取失敗，未獨立核對權重檔案或下載，分類為程式公開／權重待核實，不宣稱端到端已重現。
- 所需資料／硬體：同步影像、action prefix、robot state 與端到端延遲紀錄；原真機為單 FR3 雙 RGB 視角，20 Hz 控制，4090 上 world model 與 pi0.5 共用 GPU。完整訓練指南含 8-GPU 步驟；4090 推論數字不表示單張 16 GB 卡能訓練或可直接部署 Thor。
- 效能邊界：31.3 ms 是暖機後 world-model image-to-image latency，不是完整 VLA＋通訊＋控制迴路。原文指出共用 GPU 顯存增加、單幀難觀測獨立物體速度、長 horizon 預測誤差。
- 具體用途：雙 xArm／UR 折箱時，另一臂已在生成延遲中移動箱板，可比較 stale RGB、proprio-only 延遲補償與 future-image 三組；未預期滑移／過壓仍應由 TSF-85 即時實測與安全層處理，不能以想像觸覺取代感測。DINOv3 latent 預測版是後續改造，非官方原生支援；Isaac Lab 與雙臂 action space 需另接。
- 深讀：值得看排程圖與 benchmark，實作上先量測自己的完整延遲，再決定是否加 world model，避免預測成本大於收益。


## 2026-12-15：2篇新收錄＋1項官方實質更新

已比對master／CSV及前報去重。論文日期分別保留v1提交與arXiv公告日，不把首度收錄當成發表；日期以臺北為準。研究用途是移植建議，不代表作者已完成紙箱任務。

### 118｜σ-Shift：不重訓的 flow-WAM 動作生成加速

- 原始連結：[論文](https://arxiv.org/abs/2612.18007)、[全文](https://arxiv.org/html/2612.18007v1)。v1：2026-12-11 05:44:25 UTC／13:44 臺北；列於12-14 arXiv新公告，12-15首次收錄。
- 核心新意：不從完全噪音端點做一次大步預測，而在中間噪音程度加入歷史動作先驗；手臂以近期趨勢外推，夾爪避免過度偏向保持不開合。兩個噪音程度的候選以同一 batched action-expert evaluation 計算，再依可信度選擇；NFE=1不等於只算一條候選或零額外記憶體。
- 公開狀態：論文公開，本次未從官方論文核實專案、程式、權重或完整可執行腳本；屬方法公開／尚不可直接執行。
- 具體用途：若採用 flow-matching action expert，可比較原多步、單步噪音與σ-Shift的總延遲、夾爪切換與閉迴路成功率；適合折箱換手與接觸階段。只改action sampling，不提升DINOv3折痕辨識，也不是GAWM regression decoder的直接插件；ACT／GMM亦不能直接套。TSF-85可額外觸發先驗失效／重規劃，但屬自建延伸，接觸突變時不能盲目延續歷史動作。
- 所需資料／硬體：已訓練且可存取noise schedule／velocity field的flow-WAM、正規化action與歷史chunk、能放下模型與雙候選batch的GPU；不需額外訓練資料。官方測 FastWAM、ImageWAM、LingBot-VA；模擬為RoboTwin2與LIBERO-Plus，真機單FR3插入三任務，非雙xArm／UR紙箱。
- 證據與限制：官方policy-call加速依模型為4.5×／1.8×／2.4×，不能視為整個相機—通訊—控制迴路或4080S／Thor同倍提升；one-step也不等於模型輕量。歷史先驗錯誤仍可能帶偏，可信度分數非安全保證。
- 深讀：已使用flow-WAM且推論延遲成瓶頸才高優先；目前若走DINOv3＋ACT／GAWM小decoder，先收藏即可。

## 2026-12-18

### 124｜[TrustIntervene：先預測修正後果](https://arxiv.org/abs/2612.26920)

v1 2026-12-16 16:40 UTC／12-17 00:40 臺北，12-17 arXiv 公告。論文公開，未核實程式、資料、權重。

RoleWorld 預測候選修正後的任務角色遮罩、帶尺度深度與進度。分層介入先嘗試恢復，沒有合適選項時退回安全狀態或人工；是在真機 RL 訓練期間減少人工介入，不是硬體安全認證。

把卡舌、扣槽、支撐板做成角色標籤，比較退開重對準和先請右臂補支撐兩種修法；先用幾何檢核做基線，再看 world model 能否減少無效重插。原文單 Franka FR3、每任務 30 條示範；雙 xArm／UR 需同步動作、角色遮罩／深度與失敗恢復資料。TSF-85 為自訂觸發，DINOv3 為可試的視覺介面。

值得讀 §3.3–3.4；補上偵測之後，如何比較候選修法。

## 2026-12-19

### 126｜[GAF-WAM](https://arxiv.org/abs/2612.28387)

- v1：2026-12-17 10:55 UTC，12/18 arXiv 公告。[官方 GitHub](https://github.com/ChaiYing1/GAF_WAM)。[專案](https://chaiying1.github.io/projects/GAF-WAM/)。
- 把當前與預測的幾何特徵直接交給動作頭。作者展示真機雙臂從平紙板折盒、放入物品並封盒；三項真機任務合計六小時訓練資料，不是折盒專用六小時，也不等於雙 xArm 6 或卡舌故障恢復已驗證。
- 值得優先看折盒多視角分鏡。可先用同一套 DINOv3，對比額外輸入卡舌／槽口相對幾何是否改善遮擋後對準。需同步影片、動作與可校正的多視角或深度資料；原法需 VGGT、Wan 與相容 GPU，非 DINOv3 原生；TSF-85 接觸仍須另接。官方 GitHub 當前樹只有 README，裡面有訓練指令，但缺入口程式。

### 129｜[SwiftWAM](https://arxiv.org/abs/2612.29342)

- v1：2026-12-17 18:34 UTC，12/18 arXiv 公告。[官方 GitHub](https://github.com/DAGroup-PKU/SwiftWAM)。[專案](https://dagroup-pku.github.io/SwiftWAM/)。
- 凍結 DINOv2／v3 小型視覺特徵，滾動更新近期密集及遠期稀疏的預測，動作頭只讀近期計畫與當前腕部和本體觀測。原文 RTX 4090 的 15–30 Hz 不可當成 4080 SUPER／Thor 表現。
- 值得看資料格式及動作頭。需固定／腕部 RGB 的逐幀特徵、指令嵌入、對齊的全控制頻率動作與相容 CUDA。可測左臂退開後用新畫面生成下一段，雙 xArm／UR 動作映射和 TSF-85 需自建。已有兩階段訓練、推論與資料管線，無官方 benchmark harness 或真機 runtime；HF 權重入口有列但檔案未核實。

## 2026-12-23：雙臂接觸、候選動作與觸覺校正

### 133｜[FoCo-WAM：先比較哪個動作較容易卡住](https://arxiv.org/abs/2612.34891)

v1 2026-12-21 14:29 UTC；12/22 arXiv 公告。比較候選動作與保持不動時的力、卡住與滑移；原文雙臂五指真機由純視覺 30% 升到 70%，非紙盒。程式與權重公告待釋出，未核實資料可下載。雙 xArm／雙 UR 可先在 Isaac 或離線用 DINOv3 判斷插舌相對位置，評估直推與退開對準兩種動作。需同步 RGB、雙臂狀態、候選動作與接觸結果；右臂 TSF-85 量支撐，左側頂槽需力矩或其他參考標記。優先讀候選比較與不確定時不介入。

## 2026-12-24：虛擬觸覺、觸覺編碼與中途恢復

### 137｜[4DTac：用視覺幾何估計接觸](https://arxiv.org/abs/2612.36281)

v1 12/22 提交；12/23 arXiv 公告。[官方程式](https://github.com/Haoming99/4DTac)。[官方專案](https://haoming99.github.io/4DTac/)。以相機場景幾何和機器人正運動學生成虛擬觸覺圖，當作 WAM 的輸入與預測目標。原文數位孿生微調後，單 UR5 無觸覺真機成功率 63.3%→73.3%。官方程式及 [權重](https://huggingface.co/Haoming99/4DTac) 公開，原真機孿生用 MuJoCo，未實跑。先在 Isaac 用雙 xArm／雙 UR 的相機標定、同步關節與夾爪／紙盒幾何，比較 DINOv3 視覺基線和加幾何接觸圖；另一組用 TSF-85 實測右臂接觸。優先讀渲染與輸入介面；虛擬訊號不是紙板受力或滑移真值。

## 2026-12-25：插入重試、閉迴路觸覺與跨視角預測

### 143｜[WAM-Guard：用模型內部訊號抓失敗](https://arxiv.org/abs/2612.38068)

v1 2026-12/22 23:52 UTC（臺北 12/23）；12/24 arXiv 公告。論文公開；未核實程式、資料或權重。融合任務進度、預測畫面變化、內部特徵的失敗分數；Cosmos Policy 的 LIBERO 模擬中平均 AUROC 0.795 對最佳單一訊號 0.725。只評估失敗監控，不代表會自動重試。值得讀：在雙臂折盒用插舌深度／視覺進度、LaWAM 預測特徵和 TSF-85／力矩做單獨與融合對照，量誤停及提早量。需有成功／卡舌標籤的同步回放；LaWAM 缺原文的進度輸出時須另定義；不當作避碰或安全機制。

### 144｜[MV-JEPA：多視角訓練，單相機部署](https://arxiv.org/abs/2612.39254)

v1 2026-12/23 14:52 UTC；12/24 arXiv 公告。[官方程式](https://github.com/Qingfeng-Liu/MV-JEPA)。官方程式、設定、逐回合結果公開；未實跑，權重未核實。訓練時讓不同相機對同一動作後的狀態做一致的特徵預測；規劃時輸入單一目前視角及目標圖。三個模擬環境中，跨觀測條件的平均成功率 28.6%，相同資料但無跨視角預測的基線為 0.6%；絕對成功率仍有限。值得讀跨視角目標：用 Isaac 或真機同步外部／腕部與動作，固定 DINOv3 與動作頭，僅改訓練監督、測部署只留外部相機；對兩個視角皆遮住的接觸不能取代 TSF-85。

### 145｜[Beyond Representation Collapse：好看的特徵不一定動得好](https://arxiv.org/abs/2612.39328)

v1 2026-12/23 15:19 UTC；12/24 arXiv 公告。[官方專案](https://oionus.github.io/brc/)。論文與真機展示公開；未核實程式、資料或權重。同一輕量 17M 策略，聯合微調視覺與動作頭在 40 項 LIBERO 任務由凍結特徵的 54.77% 到 86.82%；原法是 LeWM／JEPA，不是 DINOv3 或 LaWAM。值得讀逐階段比較：固定示範量與動作頭，用雙臂同步 RGB、狀態與動作標籤，比凍結 DINOv3、只訓練投影層、再微調部分視覺層；把碰到卡舌與真正扣入分開計分，TSF-85 可作接觸標籤輔助。

## 2026-12-26：接觸力控制、動作段延遲與雙臂整合

### 147｜[SwiftRTC：縮短動作段交接延遲](https://arxiv.org/abs/2612.39884)

v1 臺北 2026-12-24 03:36；arXiv 12/25 公告。論文公開；未核實官方程式或權重。不重訓就優化特定 WAM 的 RTC 計算。雙臂 PiPER 輸送帶實驗同一 Phoenix-MWA 權重，13/15 成功，天真非同步 8/15、原推論 RTC 2/15；不是雙臂協作折箱驗證。先在雙 xArm／雙 UR 錄影像到送出命令的時間戳、控制緩衝空窗及接段跳變；若提早停不了是延遲，再做短段重規劃。TSF-85 仍需獨立接觸判定，不保證 LaWAM／ACT 可直接套用；原加速測在 RTX PRO 6000／H800。值得讀真機延遲與接段量測。

### 148｜[WAM vs. VLA：先分清楚未來監督的收益](https://arxiv.org/abs/2612.41454)

v1 臺北 2026-12-25 02:59；arXiv 12/25 公告。訓練／評估程式與部分模擬權重公開；未實跑。[官方程式](https://github.com/iPPLab/WAM-vs-VLA)。[官方權重](https://huggingface.co/ipplab/WAM-vs-VLA)。使用相同示範、訓練排程及同架構動作頭，比較不同 backbone；WAM 推論不生成未來影片，114 項模擬任務贏 62 項、20 項平手。另有同 WAM backbone 的未來影片監督消融；不能推論所有 WAM 都較強。雙 xArm／雙 UR 固定 DINOv3、動作頭、資料量與 TSF-85 輸入，用同步 RGB／雙臂動作序列測有無未來特徵監督，另看插舌遮擋、扣入率及延遲。原用 Wan＋像素監督，不是 LaWAM 或 DINOv3 的直接結果。值得讀同 backbone 消融。

## 2026-12-29：動作模型對照與腕部相機資料檢查

### 152｜[DM1-Flash：同一個模型比較推理與直接出動作](https://github.com/dexmal/opendm)

2026-12-28 官方發布。官方權重與推論入口公開；未實跑，未核實 DM1-Flash 完整訓練流程。[官方權重](https://huggingface.co/Dexmal/DM1-Flash)。同一 5B 模型可選先輸出推理再產生動作，或直接產生動作。PiperX 範例用外部／左右腕部三路同步 RGB 和雙臂狀態，輸出成段的雙臂 TCP 目標。適合用同批雙 xArm／雙 UR 折盒回放比較延遲與卡舌前後預測；DINOv3＋LaWAM 保留作基準。需自行驗證相機配置、座標／單位、動作映射與推論 GPU 相容性；官方快速入門以 RTX 4090 測試，單相機、TSF-85 與雙 xArm 6 不在該範例中，不可直接上機。值得讀 I/O 與兩模式對照，不必優先換模型。

## 2026-12-31：夾爪事件稽核、雙臂接段與接觸修正

### 161｜[MixWorld: Sim-and-Real Co-Training for Robotic World Models](https://arxiv.org/abs/2612.47093)

v1 提交：2026-12-30 02:15（臺北）；arXiv 12/30 公告。論文公開；未核實官方程式、資料或權重。以少量真機軌跡對準真實場景，用模擬增加漏抓、碰觸和視角偏移等異常；原文四任務用模型挑選候選動作時平均提升 16.7 個百分點，未證明能完全省去真機示範。雙 xArm／雙 UR 固定真機資料量，對照純真機與加入 Isaac 錯位、遮擋、頂槽、退回軌跡，評估卡舌後候選恢復效果。需同步影像、動作、失敗標籤和足夠可信的紙板接觸模型；TSF-85 留作真機參考，不當作合成真值。若首要問題是難錄失敗資料，值得讀資料混訓及評估。

## 2026-12-31 回溯補登：9–12 月雙臂失敗偵測與恢復

本次為回溯補登，非當日新作；日期為 arXiv UTC，未特別列年份者為 2026 年。162–169 為期間內首發或有版本修訂，170–171 為區間外既有對照。不重建或改寫舊日報。雙臂摺紙盒與逆物流是遷移建議，不是原論文實證。

### 163｜[FaRe: Causal-History Test-Time Scaling](https://arxiv.org/abs/2609.18016)

09-16 v1（UTC）。論文公開；官方可執行程式未核實。持續無進展且允許介入才回溯，以當前觀測校對歷史錨點，再比較保留歷史、局部回溯及全清空。論文報告模擬與真機；原法依賴自回歸 WAM 的因果快取，並非所有策略可直接接。雙臂可先用外掛事件記憶和進度標記實作保留／回溯／重置三組；需要同步影像、兩臂命令與可驗證的階段進度。重設記憶不等於物理復位。

### 168｜[FoMo-FD](https://arxiv.org/abs/2607.27511)

07-29 v1；11-25 v2（UTC）。論文及官方程式公開；未實跑。[官方程式](https://github.com/JanusMaple/FoMoFD)。[作者專案](https://janusmaple.github.io/FoMoFD/)。以成功資料訓練動作條件短窗模型，再用反向映射分數判斷實際結果是否偏離；用成功 rollout 校正。原文含手術相關模擬與真機，腕視角主結果偵測率 95.6%、誤警 2.5%；不是雙臂定位或恢復結果。用同步腕視影像與已執行動作建立外掛基準；有遮擋及刻意等待時分開測誤警。

### 170｜[SAFE（區間外對照）](https://arxiv.org/abs/2506.09937)

2025-06-11 v1；10-30 v2（UTC）。論文與官方原始碼公開；未實跑。[官方程式](https://github.com/vla-safe/SAFE)。[作者專案](https://vla-safe.github.io/)。用策略內部特徵和成功／失敗 rollout 訓練偵測頭，原文有模擬及真機。與不讀內部、只需成功資料的 FoMo-FD 對照；換策略要先驗證特徵可讀且重新校正。警報不等於失敗定位或恢復。

### 171｜[SurgicalMamba（區間外對照）](https://arxiv.org/abs/2605.14889)

05-14 v1；08-18 v4（UTC）。論文及作者程式公開；未實跑。[官方程式](https://github.com/sukjuoh/Surgical-Mamba)。只用已發生影格在線辨識手術階段；原研究不是機械臂失敗偵測。可對照只用影像與加入雙臂事件／觸覺的階段辨識。應另外評估暫停、回溯及重試時是否錯跳階段；需要階段標籤，不能以原文手術結果當雙臂實證。

## 2027-01-01：失敗介入、連鎖故障與恢復驗證

### 175｜[Do Successful World Model Rollouts Survive Action Replay?](https://arxiv.org/abs/2612.47436)

v1 2026-12-30 06:43（臺北）。論文公開；官方程式與資料未核實。在 LIBERO 模擬，世界模型畫面被視覺獎勵模型判成成功的動作序列，27.0% 實際重播失敗；從同一批失敗重播的起始狀態改讓原策略依模擬觀測閉迴路執行，71.3% 成功，不是從失敗終點恢復。雙臂可固定同一起點比較世界模型預選的動作重播、短步閉迴路修正；需要配對初始狀態、記錄動作、物件觀測與獨立完成標籤。可先固定策略；別用預測畫面直接替代真實扣合或抓穩驗證。

## 2027-01-02：重試換招、事件進度與失敗負例

### 178｜[CFG-DAgger: Learning from Corrections, Steering Away from Mistakes](https://arxiv.org/abs/2612.51021)

v1 2027-01-01 02:02（臺北）。論文公開；未核實官方訓練程式或權重。截取錯誤前分岔，將失敗動作段當負例、人工修正當正例，訓練條件流策略；推論時把生成方向推離失敗段，不是當場改權重，也不是通用偵測器。三項雙臂真機任務在 12.5% 遙操作設定下平均 66.7%，HG-DAgger 53.3%。雙 xArm 應同步影像、命令、兩臂狀態與失敗分岔標籤；固定修正資料量，比只學正例與加入頂槽／抓空負例，另量同類再犯率。

### 179｜[Ora: Real-Time, Long-Context Robot Intelligence](https://arxiv.org/abs/2612.49210)

v1 2026-12-31 03:04（臺北）。官方權重與推論程式公開；未實跑。[官方程式](https://github.com/amazon-far/Ora)。[官方資源](https://huggingface.co/lerobot/ora)。以同一自回歸模型交替推理與生成雙臂動作；作者報告可從抓取失敗恢復，沒有據此宣稱能普遍避免重試迴圈。YAM 釋出權重不能直接驅動雙 xArm，需配對影像、狀態與動作資料，並依官方指引適配動作編碼器與微調。可比用長任務歷史的策略與外部失敗記憶，但先固定本地策略完成無效重試對照。
