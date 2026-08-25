# Dual-Arm VLA Training — From Single-Arm Sim-to-Real to Dual-Arm Multi-Task

雙臂協作機器人的 Vision-Language-Action（VLA）模型訓練完整紀錄，涵蓋從單臂 Sim-to-Real 驗證，到雙臂多任務語言驅動切換的完整研究歷程。

## 目標

驗證 VLA 模型能否：
1. 在雙臂協作場域（12-DoF）下完成比單臂單任務更複雜的連續動作序列
2. 依據語言指令內容，正確判斷並執行對應任務（語言驅動任務切換），而非僅依賴視覺場景差異做反應

## 專案階段

### Phase 0 — 單臂 Sim-to-Real（SO-101）
- SO-101 機械手臂的模擬到真機轉移驗證
- 詳見 `docs/00_single_arm_sim2real/`

### Phase 1 — 任務 A：六模型訓練與評估
訓練並比較六種 VLA 架構於雙臂交接任務（handoff）上的表現：

| 模型 | 訓練步數 | Batch Size | 真機表現 |
|---|---|---|---|
| ACT | 400,000 | 8 | 最佳，流暢精準 |
| Multitask DiT | 50,000 | 8 | 輕微震動，出乎意料良好 |
| GR00T N1.7 | 20,000 | 4 | 抖動明顯，未完成任務 |
| Diffusion Policy | 200,000 | 32 | 停頓不精準，未完成 |
| π0 | 3,000 | 4 | 僅左手動作正常 |
| MolmoAct2 | 20,000 | 4 | 三個大模型中最流暢 |

關鍵發現：**訓練 Loss 無法直接預測真機表現**（Diffusion Policy Loss 最低但表現最差）。詳見 `docs/01_task_a_six_models/`

### Phase 2 — 任務 B：更難更長的任務驗證
僅用表現最好的 ACT、Multitask DiT 驗證更複雜任務（抓取低摩擦力杯子 → 跨臂交接 → 送達指定位置）：兩者皆成功完成。詳見 `docs/02_task_b_harder/`

### Phase 3 — A+B 合併多任務語言驅動訓練
合併 372 集資料（171任務A + 201任務B），任務A標記三種語意變體指令，驗證：
- **語言泛化**：三種講法皆能觸發正確任務（✅ 成功）
- **交叉測試**（場景/指令刻意錯位）：驗證模型是否真的依語言而非視覺行動

詳見 `docs/03_multitask_language_switching/`

## 結論

- 語言泛化能力可獨立於任務切換能力成功建立
- 多任務合併訓練對個別任務精細度有可測量的負面干擾（非資料不平衡所致，A:B=46:54已排除）
- Multitask DiT 展現部分語言驅動證據，但尚未穩定壓過視覺線索
- **延長訓練步數會導致過擬合、語言依賴度不增反減**（70K步版本比50K版本更依賴視覺捷徑）——與訓練資源分配、資料設計相關，非單純訓練不足

## 資料夾結構

```
docs/
  00_single_arm_sim2real/     — SO-101 sim-to-real 技術文件
  01_task_a_six_models/       — 六模型訓練配置、loss曲線、真機評估影片連結
  02_task_b_harder/           — 任務B設計與評估
  03_multitask_language_switching/  — 合併訓練、交叉測試設計與結果
configs/                       — 各模型訓練用 config 檔
scripts/                        — 訓練/評估腳本
results/                         — Loss曲線圖、比較表格
reports/                          — 完整技術報告（docx/pdf）
```

## 環境需求

- LeRobot（含 GR00T、Multitask DiT、Diffusion Policy 等 policy 實作）
- SO-101 雙臂機械手臂
- Server: RTX 6000 Ada ×2；本機: RTX 3080

## 相關專案

- [vla-benchmark-system](../vla-benchmark-system) — 用於量測本專案六模型的推論效能
- [isaac-sim-agent](../isaac-sim-agent) / [amr-autonomous-navigation](../amr-autonomous-navigation) — 同期實習的數位孿生延伸專案
