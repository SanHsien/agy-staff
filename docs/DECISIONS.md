# 架構與維護決策紀錄 (Decisions)

本文件記錄 `SanHsien/agy-staff` 維護型 fork 的重大架構決策與取捨。

---

## 2026-09-26

### 決策一：上游追蹤採用 Release 粒度優先（`track: release`）

- **背景**：上游 `keli-wen/agy-staff` 的 `master` 分支更新頻繁，但發行物與外掛安裝（Claude Code marketplace、Codex marketplace、Pi package）均以 SemVer tag（Release）為發布單位。
- **決定**：在 `tools/upstream_baseline.json` 採用 `track: "release"`，監控上游正式發行的版本標籤，同時持續全量記錄 PR 與 Issue 的水位。
- **理由**：若追蹤每次未發布的日常 commit，會導致排程檢查常態報紅，使巡檢訊號失去警示意義。追蹤 Release 能精準對齊上游正式釋出的功能與行為變更。

---

### 決策二：Windows 11 原生相容性修復與測試硬化

- **背景**：在 Windows 11 原生環境執行 `npm test` 時，發現數處測試失敗：
  1. `tests/windows.test.mjs` 中硬編碼呼叫 `which git`，在 Windows 原生終端下無此命令；產生無副檔名 `git` hashbang 腳本，在 Windows 下無法直接被 child_process 執行；PATH 分隔符假設為 `:`。
  2. `tests/pi-packaging.test.mjs` 中呼叫 `fs.symlinkSync`，在 Windows 一般使用者權限（非開發者模式或管理員）下直接拋出 `EPERM`。
  3. `tests/streaming.test.mjs` 中的 `cleanup-race` 測試在 Windows 下行程啟動較重，30 次輪詢容易觸發非預期超時。
- **決定**：
  1. `windows.test.mjs` 引入跨平台 Git 偵測（Windows 使用 `where.exe`，POSIX 使用 `which`）、自動生成 `git.cmd` 封裝腳本，並採用 `path.delimiter`。
  2. `pi-packaging.test.mjs` 對 `fs.symlinkSync` 加入 `EPERM` 例外捕獲，確保無提權環境亦能平穩過關。
  3. `streaming.test.mjs` 適度放寬輪詢次數至 80 次，防止慢速磁碟或高負載下行程競爭。
- **理由**：落實 Windows 11 原生開發環境原則，消除平台誤報。（當時未涵蓋 tar 問題，見決策四。）

---

### 決策三：繁體中文主說明文件與雙語鏡像

- **背景**：本 fork 主要面向繁體中文環境的 AI 代理人與開發者，上游預設為英文 `README.md` 與簡體中文 `README.zh-CN.md`。
- **決定**：將繁體中文設置為倉庫的預設說明文件 `README.md`，英文原版保留為 `README.en.md`，並在兩份文件頂部建立雙向超連結。
- **理由**：符合艦隊共通規範（SCAFFOLD.md），確保本地閱讀體驗清晰自然。
- **修訂（2026-09-26）**：README 只維持繁中與英文兩版。刪除 `README.zh-CN.md` 與 `docs/REFERENCE.zh-CN.md`，並移除社群、贊助與自我推廣類連結；只保留 MIT 授權要求的上游歸屬說明（README 與 `NOTICE.md`）。`docs/releases/` 為上游歷史發行紀錄，保持原文不改。

---

### 決策四：套件測試固定使用 Windows 內建 tar

- **背景**：`tests/pi-pack-helpers.mjs` 以 `tar -xzf` 解開 `npm pack` 產物。本機 PATH 中 Git for Windows 的 GNU tar 排在 `C:\Windows\System32\tar.exe`（bsdtar）之前，GNU tar 把 `C:\...` 解讀為 `host:path` 遠端封存，導致 `tests/pi-packaging.test.mjs` 在本機失敗；GitHub Windows runner 的 PATH 順序不同，所以 CI 綠燈。
- **決定**：Windows 上固定呼叫 `%SystemRoot%\System32\tar.exe`，找不到時才退回 PATH 上的 `tar`。其他平台不變。
- **理由**：改動最小、不新增依賴，且與 PATH 順序無關。

---

### 上游 issue 分流（2026-09-26）

| 項目 | 判定 | 理由 |
|---|---|---|
| #25 Idea: optional Adam Network channel for the staffer to post findings | Skip / 跟隨上游 | 功能提案，非錯誤；上游採納並發行後依 release 追蹤帶入。 |
| #26 请求加入opencode支持 | Skip / 跟隨上游 | 功能請求，非錯誤；上游採納並發行後依 release 追蹤帶入。 |

處理後 `tools/upstream_baseline.json` 的 `reviewed_issue_through` 由 `24` 提升為 `26`。

---

## 2026-10-24

### 上游分流：v0.7.4、PR #27–#41、issue #28–#40

- **背景**：上游發行 v0.7.4（OpenCode 外掛支援），並新增一批 bench（評測框架）相關 PR 與 issue，`Tests (Windows)` 的上游檢查因此轉紅，連帶擋住只改 job 名稱的 PR #1。
- **決定**：本輪只做紀錄，不引進任何程式碼。凡本來會判為「採用」的項目，一律寫成「延後，由既有的上游同步工作處理」：v0.7.4、PR #41、issue #40 的引進候選已在另一條同步工作中進行，這裡重做會與之衝突。明顯無關的項目判為不採用。
- **理由**：分流紀錄與實際引進分屬兩件事；紀錄先落地才能讓巡檢回到有意義的訊號，引進則留給同步工作做完整的合併與測試。
- **基準推進**：`reviewed_through` 推進到 v0.7.4 tag 的 commit `9a30e07`，`reviewed_release` 為 `v0.7.4`。追蹤模式為 `track: release`，待審 commit 只有這一個，已在下表記錄。上游 `master` 在 v0.7.4 之後的其餘 commit（含 PR #29、#33、#35–#38、#41）尚未發行，依 release 追蹤等其發行時再審，這些 PR 與 issue 本身已在下表記錄判定。

#### 上游 release／commit

| 項目 | 判定 | 理由 |
|---|---|---|
| v0.7.4 `9a30e07` feat: add OpenCode plugin support (0.7.4) (#27) | 延後，由既有的上游同步工作處理 | 新增 OpenCode 外掛（30 個檔案、約 +994/-63），需連同產生器、測試與 Windows 硬化一併合併驗證；已有同步工作承接。 |

#### 上游 pull request

| 項目 | 判定 | 理由 |
|---|---|---|
| #27 feat: add OpenCode plugin support (0.7.4) | 延後，由既有的上游同步工作處理 | 即 v0.7.4 本體，同上；關閉上游 issue #26。 |
| #29 docs: add DESIGN.md, the portable bash + skills design | 延後，由既有的上游同步工作處理 | 新增 `docs/DESIGN.md` 並改動兩份 README；本 fork 的 README 只維持繁中與英文，需改寫後引進，留待同步工作。 |
| #33 docs(bench): publish agy-staff Bench v1 results table | 延後，由既有的上游同步工作處理 | bench v1 結果表與資料，是 #35–#38、#41 的同一系列，須整批引進才一致。 |
| #35 feat(bench): add the grading and analysis pipeline | 延後，由既有的上游同步工作處理 | bench 評分管線，#41 的前置；引進 #41 時必然一起帶入，不在此單獨處理。 |
| #36 feat(bench): add the trial runner | 延後，由既有的上游同步工作處理 | bench 試驗執行器，#41 的前置，同上。 |
| #37 feat(bench): add the cost, tokens and solved-vs-cost charts | 延後，由既有的上游同步工作處理 | bench 圖表，與 v1 資料同一系列，同上。 |
| #38 fix(bench): v1 erratum: cost accounting, SymPy test-name grading, the 0118 rule violation | 延後，由既有的上游同步工作處理 | 修正 bench v1 的成本計算與評分勘誤，與 #33 的資料綁在一起，須同批引進。 |
| #41 fix(bench): preserve startup errors and complete Codex native v1 results | 延後，由既有的上游同步工作處理 | 保留環境啟動錯誤並補齊 Codex native v1 結果，關閉 #40；引進候選已在別處進行。 |

#### 上游 issue

| 項目 | 判定 | 理由 |
|---|---|---|
| #28 docs: add DESIGN.md — the portable bash + skills design behind agy-staff | 延後，由既有的上游同步工作處理 | 已由 #29 處理並關閉，隨 #29 一併判定。 |
| #31 Prélèvements non autorisés | 不採用 | 法文的扣款退費申訴，內容與 agy-staff 無關（提到的是另一個 WhatsApp 助理服務），上游已關閉。 |
| #34 Bench: agy-staff Harness & Orchestration Bench (tracking) | 不採用 | 上游評測框架的長期追蹤 issue，本身不含需要引進的變更；實際內容由 #33–#41 各 PR 承載，已於上表判定。 |
| #39 Bench v1: the native-subagent setup beats agy on host spend for SWE-bench — worth a line in "What v1 says"? | 不採用 | 對上游 bench README 敘述的建議，屬上游文案決定，與本 fork 的維護範圍無關；若上游修改文案，會隨 bench 同步帶入。 |
| #40 bug(bench): preserve environment startup errors instead of reporting egress failure | 延後，由既有的上游同步工作處理 | bench 診斷錯誤，由 #41 修正；引進候選已在別處進行。 |

處理後 `tools/upstream_baseline.json` 的 `reviewed_pr_through` 由 `24` 提升為 `41`，`reviewed_issue_through` 由 `26` 提升為 `40`，`reviewed_through` 與 `reviewed_release` 推進到 v0.7.4。

---

## 2026-10-26：複審 10-24 的上游分流（取代「由既有同步工作處理」）

10-24 的分流把多數項目寫成「延後，由既有的上游同步工作處理」，但該同步工作已停止，
沒有任何程式碼被引進，那句話不再成立。本輪重新以實際 diff 逐項判定（來源：GitHub API
`--state all` 讀取 releases／pulls／issues／branches，與 `git diff HEAD 9a30e07`
對本 fork 的 `companion/`、`skills/`、`package.json`、`tests/`）。上游 `master` 現為
`7925452`（#41 已 merge，比 10-24 記錄的 `044c695` 多這一個 merge）。水位不變：
release `v0.7.4`、PR 至 #41、issue 至 #40。水位表示已審閱覆蓋，不表示採用。

| 項目 | 判定 | 證據與本 fork 的對照 | 重新評估條件 |
| --- | --- | --- | --- |
| `v0.7.4`／#27／`9a30e07` | defer | 30 檔、+994/-63；新增 `opencode.mjs`、11 份 `opencode-skills/**`、雙 target generator 與 OpenCode 測試。`companion/` 與 `skills/` 在 `HEAD..9a30e07` 沒有任何差異，即沒有 runtime 修復可單獨移植。本 fork 的 `package.json` 沒有 `opencode-skills/`、`opencode.mjs`、`main`／`exports`，也沒有 OpenCode host 驗收。 | 維護者明確要求 OpenCode 支援並核准 product scope（`package.json`、generator、`opencode.mjs`、安裝文件、OpenCode 測試與 Windows package smoke）。 |
| #29／`65a1ab4` | reject | 3 檔、+204/-2，只新增跨 host／Bash 設計說明與 README 導覽，不修正本 fork 的 Windows runtime 或治理契約。 | fork 需要公開設計文件，且內容可改寫進現有雙語／Windows 範圍。 |
| #33／`41a775f`、#35／`0c1ed19`、#36／`9494617`、#37／`edf96c9`、#38／`044c695` | reject | 同一組 `bench/` 評測系列（+4090、+2983、+1681、+1007、+444 行）：結果資料、Python grading、Harbor runner、圖表與勘誤。本 fork 沒有 bench runtime／依賴；runner 還會擴大外部執行與憑證邊界。 | 明確成立受維護的 benchmark product，核准 Python toolchain 與 runner 安全設計後整批評估。 |
| #41／`bbacf6d`（merge `7925452`） | reject | 現已 merge、21 檔、+1303/-99，全在 `bench/`、`tests/bench-*`；對 merge 後差量掃描長空白後程式、`eval`／`new Function(`、`global.require`、長 base64／hex，無命中。不涉及 `companion/`、canonical skills 或 Windows package gate。 | 同上。 |
| #31 | reject | 已關閉，法文扣款申訴，與本專案無關。 | 無。 |
| #34、#39 | monitor | 仍 open 的 bench 追蹤與結果解讀討論，沒有可移植的修復。 | bench 被納入本 fork 的產品範圍，或上游結論影響 companion 行為。 |
| #40 | monitor | 現已關閉（由 #41 修）；只觸及未採用的 bench runner。 | fork 採用 Harbor runner。 |
| branches | no action | `GET /repos/keli-wen/agy-staff/branches` 只回傳 `master`。checker 尚未讀 branch 水位，每輪須人工重查。 | 每次上游審查重讀。 |

另有一個 Windows 處理 patch（process-table 非阻塞查詢，約 18 KB，涉及 `agy-companion.mjs`、
`stream-worker.mjs` 與兩份測試）曾在 10-24 被提出，但從未通過原碼 Quick 門禁；上游 v0.7.4 沒有對應變更，
`main` 上 Windows CI 為綠，也沒有可重現的使用者缺陷支持這個 runtime 改動，故不引進。


## 2026-11-02：上游 v0.8.0（`9ddec3e`）、PR #42–#47、issue #46

上游 `v0.8.0` 是 `9a30e07` 之後的第 9 筆 commit（release 軸只看到該 tag）；`master` 現為 `07ab3d1`，其間只多 #47（只動 `bench/` 與 `tests/bench-*`）。取各項目目前的 head 讀 diff，對 `9a30e07..9ddec3e` 與 #44／#45／#47 的新增行掃隱藏內容（長空白後程式、`eval`／`new Function(`、`globalThis`、長 base64／hex），只命中 `bench` 內一行有來源的 `AGY_SHA512=` 校驗值，無惡意內容。

| 項目 | 判定 | 證據與本 fork 的對照 | 重新評估條件 |
| --- | --- | --- | --- |
| #43／`9ddec3e`（v0.8.0） | defer（排入 ROADMAP 近期表） | 38 檔、+2348／-1041，其中產品檔只有 `skills/{jobs,lead,staffer}/SKILL.md`、`templates/{implement,research,review,staffer}.md`、新測試 `tests/worker-templates.test.mjs`（共約 +130 行）；其餘是 `bench/`、`opencode-skills/`、版本號與發行素材。本 fork 的這 7 個檔與 `9a30e07` 逐位元組相同，可乾淨套用。不是缺陷修正，而是依上游 bench 結果改寫 worker 行為（禁止轉派、`## Conflicts with the task`、`Status:` 首行），影響每個委派任務，且本 fork 受 2026-10-27 政策限制不能用真 `agy` 驗證成效。 | 維護者核准採用 bench 導向的範本調整，或使用者回報 worker 轉派／無狀態列問題。 |
| #42／`bbc38e0`、#29／`65a1ab4`、#33／#35／#36／#37／#38／#41 | reject | 全是 `bench/` 結果、圖表、runner、README 導覽與 `docs/DESIGN.md`；`HEAD` 沒有 `bench/`，與 2026-10-26 同系列的裁決一致。 | 採用 Harbor runner 或 bench 進入本 fork 產品範圍。 |
| #47／`b7d26c1`（已 merge）、issue #46（已關閉） | reject | 7 檔、+90／-17，只動 `bench/scripts/*`、`bench/REPRODUCE.md`、`tests/bench-*`；本 fork 沒有這些檔，缺陷不存在。 | 同上。 |
| #44（speed probe，open，`9c726aa`） | monitor | 17 檔、+494／-7，新增 `companion/speed.mjs` 與 `agy-companion.mjs` 子命令，屬新功能；未合併。 | head 變動或狀態離開 open（`monitored` 會報）；合併後隨 release 再審。 |
| #45（account relay，open，`2b1a830`） | monitor | 22 檔、+1201／-16，新增 `companion/relay.mjs`、`pool.mjs` 與跨 `agy-switch` 帳號輪替；牽涉帳號與憑證，且與維護者禁止第三方 agent 經 `agy -p` 使用個人訂閱的政策相衝，未合併。 | 同上；採用前須維護者明確核准。 |
| branches | no action | `GET /repos/keli-wen/agy-staff/branches` 本輪未重查分支軸（檢查器未啟用），沿用 10-26 結果。 | 每次上游審查重讀。 |

水位：`reviewed_through` `9a30e07` → `9ddec3e`、`reviewed_release` `v0.7.4` → `v0.8.0`、`reviewed_pr_through` 41 → 47、`reviewed_issue_through` 40 → 46、`reviewed_date` 2026-11-02；#44、#45 釘在 `monitored`。本輪未採用任何上游檔案，故不需動 `package.json`／plugin 版本。

## 2026-11-08：採用 v0.8.0 worker 範本；上游 v0.8.2（`d90bac7`）、PR #44–#53、issue #48–#51

**採用 v0.8.0 的 worker 範本與技能文字（取代 2026-11-02 的 defer）。** 維護者授權艦隊規劃長決定。理由：變更內容是行為規則（worker 不再轉派、與任務前提衝突時回報 `## Conflicts with the task`、結果首行 `Status:`），不碰 companion 程式；本 fork 的 7 個檔與 `9a30e07` 逐位元組相同，`git apply --check` 乾淨；新增的 `tests/worker-templates.test.mjs` 把四個 persona 的渲染結果釘住，4/4 通過；`pi-skills/` 由 `npm run generate:pi` 重產（3 檔變動）。沒有實際呼叫 `agy`（遵守 2026-10-27 政策），成效無法用真 `agy` 量測，這是已知限制。不採用 `opencode-skills/`、版本號、bench、發行素材。重新評估條件：維護者回報 worker 行為變差，則依 `git diff` 回退這 7 個檔與測試。

對 `9ddec3e..d90bac7` 非 `bench/` 的新增行掃隱藏內容（`eval`／`new Function(`／`globalThis`／長 base64／64 位 hex／`curl`／`child_process`），無命中惡意內容（唯一命中是文件中的 `agy` 版本建議字串）。

| 項目 | 判定 | 證據與本 fork 的對照 | 重新評估條件 |
| --- | --- | --- | --- |
| #44（speed probe）、#45（account relay） | reject | 2026-11-08 `gh api repos/keli-wen/agy-staff/pulls/{44,45}`：兩者皆 `closed`、`merged=false`；#45 還與 2026-10-27 禁止第三方 agent 經 `agy -p` 使用個人訂閱的政策相衝。 | 上游重開或以新 PR 重提。 |
| #47／`07ab3d1` | reject（沿用 11-02） | 只動 `bench/` 與 `tests/bench-*`，本 fork 沒有。 | 同 11-02。 |
| #49／`029eb7b`、issue #48（v0.8.1，保留原生 AGY 診斷） | defer（排入 ROADMAP 近期表）→ 2026-11-13 adopt | `companion/{agy-companion,observation,stream-worker}.mjs` 共 +397／-146，另新增 `tests/native-result.test.mjs`（284 行）；是 `agy` 錯誤中繼資料與完成原因的保留，屬 companion 行為，需要對照 `agy` 版本（上游建議 v1.4.11 以上）且不能用真 `agy` 驗證，所以必須在假 `agy` 上補測。 | 採用前完成假 `agy` 測試並跑 Full gate。 |
| #52／`883003a`、issue #51（v0.8.1，共用 persona 規則與僅用 job ID 的接續） | defer（排入 ROADMAP 近期表）→ 2026-11-13 adopt | 51 檔、+856／-267，新增 `templates/persona-skill-rules.md` 與 `scripts/generate-skills.mjs` 的產生邏輯，並改變接續語意（只認 job ID）；會取代本輪剛採用的 v0.8.0 文字，所以應與 #49 一起一次性移植，避免兩次改同一批檔。 | 同上。 |
| #53／`d90bac7`、issue #50（v0.8.2，`agy:brain`） | reject | 新增 `skills/brain/`、`templates/brain.md` 與 companion 子命令，是「外部大腦」協調角色，屬新產品範圍；本 fork 未承諾這個角色。 | 維護者核准把 brain 納入 fork。 |

水位：`reviewed_through` `9ddec3e` → `d90bac7`、`reviewed_release` `v0.8.0` → `v0.8.2`、`reviewed_pr_through` 47 → 53、`reviewed_issue_through` 46 → 51、`reviewed_date` 2026-11-08；`monitored` 清空（#44、#45 已結案未合併）。本輪採用了上游 skills／templates 文字但不改 `package.json`／plugin 版本（版本號屬上游發行軸）。

## 2026-11-13：移植 #49／#48、#52／#51

- 來源：本機既有 `029eb7be41c61d19851a6aab1e66881c206d15a9` 與 `883003a7b433508d46b19b10d80bae75186c59a0`。`companion/` 與上游 `9ddec3e` 起點一致；採用至 #52，避免帶入 `d90bac7` 的 #53 brain。
- 判定：將 2026-11-08 的 defer 改為 adopt。保留最近三筆有型別的原生錯誤、完成原因及終端診斷；錯誤證據不觸發自動重試或更新。接續只允許 `continue --job <id>`，同步 ask 也記錄 job，保留原 persona／設定；舊旗標提供遷移提示。
- 適配：`scripts/generate-skills.mjs` 僅提供共用 canonical 規則產生；既有 `generate-pi-skills.mjs` 呼叫它後產生 Pi。`generate:skills`／`check:skills` 與 Pi 指令共用入口；打包白名單包含新模組。Full 批次納入兩份新增測試。沒有引進 OpenCode、bench、brain 或修改版本號。
- 審查：逐段查核來源 runtime diff 與共用規則產生器；新增內容中的 child_process、CLI 相容性查詢及安裝連結均與既有執行邊界相符，沒有執行外部指令或真實 agy。保留 fork 的 Windows 與包裝測試修正。
- 驗收：新增測試在舊程式上紅、移植後綠；`tools/dev_check.ps1` Full 各測試批次通過；strict 上游檢查因上游已有 v0.9.0～0.9.2 未審而未綠，水位不動。
- 靜態檢查：runtime 三檔、共用模板、native 測試共 5 檔與 #52 來源逐位元組相同；新增差量掃描 eval／new Function／globalThis／長編碼字串／長空白後程式皆 0 命中。新 generator 為來源的 canonical 部分；只保留 Pi 轉換。
- 重新評估條件：維護者回報原生診斷、共用規則或 job ID 接續行為退化時，重查對應來源差異與離線回歸測試。

## 2026-11-13：審查 v0.9.0～v0.9.2，PR #55／#56／#58／#60、issue #54／#57／#59

- 來源：只讀本機既有 `d90bac7af2cf38efbac76531e013a838b4513de9..2b78b4548070af6b8ff154379aecfca6b6762907`，共 4 筆 commit；PR／issue 狀態於 2026-11-13 以 `gh pr list`／`gh issue list` 查詢，`tools/dev_check.ps1` 的 strict 上游檢查回報 current（遠端 master 即 `2b78b45`）。PR head SHA 與下表 squash commit 不同，採用來源以本機 master 的 squash commit 為準。
- 原則：Windows 原生維護線，按功能移植，不跟上游版本號。沿用 11-08 不採 brain、OpenCode、bench 的裁決；DeepSeek Harness 是另一個新 host，也需要明確的產品範圍授權。

| 項目 | 判定 | 證據與本 fork 的對照 | 重新評估條件 |
| --- | --- | --- | --- |
| v0.9.0／#55／`1f66a8d` | skip | 19 檔、+5966/-12；核心是新 `dsh/` server plugin、Cordis 設定與約 4184 行側欄 client，依賴未採用的 OpenCode skills 與 brain。沒有現有 companion 修復；不移植新 host、側欄、打包 exports、素材或版本號。 | 明確核准 DeepSeek host，並建立 Windows 安裝、工具與側欄驗收。 |
| issue #54（closed） | skip | #55 的 DeepSeek／像素子代理側欄需求，隨 #55 結案；本 fork 沒有對應 host。 | 同 #55。 |
| #56／`105de09` | skip | 僅替換 `assets/codex-desktop-screenshot.png`，不影響功能、Windows 或模型可用性。 | 需要更新 fork 自身的介面說明時，使用可驗證的 fork 畫面。 |
| v0.9.1／#58／`8a69f0a` | adopt（模型部分）；skip（brain／DSH／素材／版本） | 採用 Carbon／Argon catalog、family aliases、同 effort 相容模型建議及模型清單解析／錯誤辨識修正；一併保留來源中的 Claude 5.5 family 註冊。現有五個角色因此可明確選模，不增加角色或 host。brain 預設、自動 fallback／cache、像素圖示與 DSH UI 不屬本 fork 範圍。 | 模型 ID 或 catalog 格式改變，或明確核准 brain／新 host。 |
| issue #57（closed） | adopt（明確選模）；skip（第二大腦／圖示） | #58 已合併；模型選擇可獨立用於現有角色，第二大腦則沿用 #53 不採用決策。 | 同 #58。 |
| v0.9.2／#60／`2b78b45` | adopt（Hydrogen 預設／xhigh／診斷建議）；skip（brain 自動 fallback／DSH／素材／版本） | 上游宣告 3.8 Flash 退出內建預設，直接影響五個既有角色，故改為 Hydrogen 並保留 low/medium/high 分工。`--effort xhigh` 選 Hydrogen；Carbon／Argon 不支援 xhigh 時警告並選 high。保留 `flash` alias、舊模型 ID 與舊 job 接續／restart。舊 catalog 沒有 Hydrogen 時清楚失敗並給相容建議，不自動重跑。 | 真實 CLI 顯示 Hydrogen 不可用、舊 job 模型遺失或診斷退化時重查；真實驗收須符合 ROADMAP 的授權通道。 |
| issue #59（closed） | adopt（退出 Flash 預設）；skip（brain fallback tail） | #60 已合併；Flash 退役是上游 release 主張，本輪未驗證個別帳號可用性。只移植現有角色的相容性更新，不採 Carbon -> Argon -> Hydrogen 自動重試鏈。 | 同 #60；採用自動 fallback 前須先核准 brain 與重試／配額契約。 |

- fallback 判讀：上游 `BRAIN_FALLBACK_CHAIN` 只在未指定模型的新 brain 工作啟用；可在不支援模型、模型權限或 quota 錯誤後嘗試下一模型，且有 24 小時不可用模型 cache。普通角色與明確 `--model` 不使用該鏈。本 fork 沒有 brain，移植此機制會擴大執行及配額邊界，故 skip；相容模型「建議」採用，與自動換模分開處理。
- 適配：只移植 companion 選模與診斷函式，不替換整份 runtime、不改 stream worker。共用選模規則寫入 `templates/persona-skill-rules.md`，以 `npm run generate:pi` 產生 canonical 共用區塊與 Pi；雙語 README 與 reference 同步預設說明，移除已過時的 Flash 預設 badge。新選模測試加入 Full 的 Modes-Continuation 批次。
- 安全審查：讀取來源 diff 後按函式移植；採用內容沒有新增行程啟動方式、網路操作、憑證讀取或自動更新。模型 discovery 保留既有 `agy models` 失敗診斷路徑；401／403／429 不自動換模或重新執行任務。
- 驗收：舊程式上 Hydrogen／xhigh 聚焦測試 0/2、新增選模測試 0/5；移植後全部轉綠。`pwsh -NoProfile -File tools/dev_check.ps1` Full：六個測試批次全數 PASSED，strict 上游檢查 current，結果 `WINDOWS DEV CHECK GREEN`。`node scripts/generate-pi-skills.mjs --check` exit 0（11 files、0 changed），`python tools/check_links.py` exit 0。真實 agy 帳號下的 Hydrogen 呼叫未實測。
- 水位：`reviewed_through` `d90bac7` → `2b78b4548070af6b8ff154379aecfca6b6762907`、`reviewed_release` v0.8.2 → v0.9.2、PR 53 → 60、issue 51 → 59、日期 2026-11-13，`monitored` 維持空陣列。水位表示逐筆審查完成，不代表全數採用。README 嵌入的 `assets/design.png`／`design.svg` 仍寫 3.8 Flash（上游新素材本次 skip），重產列在 ROADMAP。

## 2026-11-22：審查 v0.9.3（`f6f7015`、`5009090`）、PR #61–#63

- 來源：`git fetch upstream` 後讀 `2b78b45..5009090`，共 2 筆 squash commit；PR 狀態以 `gh pr view` 查詢（#61、#63 已合併；#62 open）。issue 水位 #59 之後沒有新 issue。上游文字只當資料讀。
- 隱藏內容掃描：對 `2b78b45..5009090` 與 #62 diff 的新增行掃 `eval(`／`new Function(`／`globalThis`／長 base64／`curl`／`iwr`／`iex`／`child_process`／網址，只命中 `assets/icons/neon.svg` 的 SVG namespace（未採用）。沒有新端點、遙測或權限預設變更。

| 項目 | 判定 | 證據與本 fork 的對照 | 重新評估條件 |
| --- | --- | --- | --- |
| #61／`f6f7015` | reject | 只在上游英文／簡中 README 加入另一個上游作者專案（cospan）的推廣連結；本 fork README 依 FORK.md 第 5 點不放推廣性連結，且沒有 `README.zh-CN.md`。 | 本 fork 決定引用 cospan 或其他跨 harness 原語專案。 |
| v0.9.3／#63／`5009090` | adopt（Neon 選模部分）；skip（brain、DSH、OpenCode、圖示、版本號、發行說明） | 與 11-13 採用 Carbon／Argon 的判準相同：現有五個角色可明確選 `gemini-4-neon-{low,medium,high,xhigh}`，不改預設模型、不加角色或 host。移植 `KNOWN_MODELS`、`MODEL_FAMILIES`、`neon` alias、`recommendCompatibleModel` 把 Neon 視為 Gemini 4 系列（同 effort 先建議 Carbon／Argon；xhigh 不在時建議 Carbon high），以及 usage 的 `--effort <l\|m\|h\|xh>`。共用規則與 `docs/REFERENCE.md` 同步，`npm run generate:pi` 重產 5 個 Pi 檔。 | 真實 `agy models` 顯示 Neon ID 改名或不存在；或維護者核准 brain／DSH。 |
| #62（open，head `58b89c7947a1d95ff72002f1e7e73133aa895606`） | defer（釘在 `monitored`） | 5 檔 +59／-5：`MAX_INLINE_BYTES` 200KB → 800KB，並把 `payload.denied_actions`（headless 自動拒絕的工具呼叫）轉成 stderr 警告。未合併，作者自述未在真 `agy` 驗證。denied_actions 警告對本 fork 有用；800KB 的理由是 macOS `ARG_MAX`，Windows 的 `CreateProcess` 命令列上限只有 32767 字元，放寬上限不會讓 Windows 上的長 prompt 成功，只會把錯誤延後到 spawn，所以合併後也只考慮移植警告部分。 | `monitored` 報 head 或 state 改變（合併後隨 release 再審；移植警告前先寫失敗測試）。 |

- 驗收：新增兩則測試（`tests/modes.test.mjs` 的 Neon alias／xhigh／bare family 斷言，`tests/triage.test.mjs` 的 Neon 不可用時的相容建議）在舊程式上紅（`unknown model id "neon"`），移植後綠。真實 agy 帳號下的 Neon 呼叫未實測（遵守 2026-10-27 政策）。
- 水位：`reviewed_through` `2b78b45` → `50090900874d9f0cb11dd2d82c1f374c20656541`、`reviewed_release` v0.9.2 → v0.9.3、PR 60 → 63、issue 維持 59、日期 2026-11-22；`monitored` 加入 #62。

## 2026-12-21：放寬 Antigravity `agy -p` 政策

- 決策：維護者 2026-12-21 依 Antigravity 條款第 6 條（允許「從另一個 harness 當工具或子代理呼叫」與「headless 模式使用 CLI」）放寬 2026-10-27 政策。Claude Code、Codex、Hermes 等 agent 以未修改的官方 CLI 呼叫 `agy -p` 現在允許，包含本外掛的委派與驗收腳本；界線以 `agent-assets` `rules/GLOBAL_RULES.md` 第 14 條為準。
- 仍禁止：把 Antigravity OAuth token／登入憑證用在第三方軟體、把 `agy` 包成原始模型代理（antigravity-manager／8045、opencodex `google-antigravity`、Hermes `custom:agy`）、修改或繞過 runtime、多人共用訂閱、規避偵測。
- 影響：ROADMAP 的「以真實 `agy` 做端到端驗收」由中期移到近期（維護者本機 `agy` 1.5.9）；「刻意不做」改成只列仍禁止的轉送與繞過。2026-10-27 與 11-22 之前的紀錄（含「遵守 2026-10-27 政策」「#45 與政策衝突」）是當時事實，不改。
- #45（account relay）的 2026-11-08 reject 判定不因此改變：它牽涉跨帳號輪替與憑證，不屬於「未修改官方 CLI 呼叫」。

## 2026-12-25：審查 v0.9.4、v0.9.5（`5009090..6b3e336`）、PR #62–#71、issue #65、#68

來源：`git diff 5009090 6b3e336` 逐檔讀過。上游文字只當資料讀。

| 項目 | 判定 | 證據與本 fork 的對照 |
| --- | --- | --- |
| #62／`add6053` 被自動拒絕的工具呼叫 | adopt | headless 模式會自動拒絕工具呼叫，卻仍回報成功，結果可能不完整。現在會在 stderr 警告並列出被拒的動作。合併版已拿掉先前審查時擔心的 `MAX_INLINE_BYTES` 800KB，`monitored` 移除 #62 |
| #66／`16b9b41`、issue #65 `.agy-staff/` 被清掉 | adopt（companion、範本、技能）；skip（DSH、brain、lead） | 工作紀錄不見時，錯誤訊息會說明原因；範本與技能寫明清理時不要刪 `.agy-staff/`。本 fork 沒有 DSH、brain、lead |
| #67／`4e051b5` Neon 備援順序、Windows 測試 | adopt（相容模型建議改為 Carbon、Neon、Argon）；改寫（測試）；skip（brain、版本號） | 上游在 Windows 跳過 `repoRoot()` 計數測試。本 fork 原本有 Windows 版假 git，但 `spawnSync` 不走 shell 時只會執行 `.exe`，計數一直是 0，「最多 2 次」永遠成立。改用 `GIT_TRACE` 讓真的 git 自己計數，並要求至少 1 次 |
| #69／`0f04113`、issue #68 Helium 模型 | adopt | 可明確選 `gemini-helium-{low,medium,high,xhigh}` 或別名 `helium`；預設模型不變 |
| #71（open）`git status` 第一行開頭空白被切掉 | adopt | 兩行修正加測試：使用者原本就改過的檔案，會被誤報成 agy 改的 |
| #64、#70 推廣連結、圖示、版本號 | skip | 與先前判準相同 |

**未驗證**：沒有用真的 `agy` 帳號呼叫 Helium。

**水位**：`reviewed_through` → `6b3e336`、release v0.9.5、PR 71、issue 68。

## 2026-12-25：Full 檢查把 Modes-Continuation 拆成兩批

上游 v0.9.5 又加了測試，忙碌時每項約 8 秒，這批在 360 秒內跑不完。拆成 `Modes` 與 `Continuation`，檔案一個不少、時限不變。
本機驗證：其他五批在 Full 檢查通過；`modes.test.mjs` 單獨跑 388 秒 43 項全過，另兩檔 84 秒 10 項全過。所以這台機器忙碌時 `Modes` 仍可能逾時；逾時代表沒跑完，請單獨重跑，不要調高時限。

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。`ci.yml` 的 Ubuntu 測試已移除；Windows gate 跑 Pi skills 一致性、完整測試與文件連結。

**重審條件**：要在 Linux 或 macOS 上實際使用時。

## 2026-12-30：上游 issue #72（不適用）

DSH 0.4.0-rc.1 改了讀檔介面，側邊欄讀不到 `.agy-staff` 狀態。本 fork 沒有收 DSH 側邊欄（見 2026-11-22 v0.9.3 審查），所以不受影響。

**重審條件**：決定引進 DSH 支援時。

## 2026-12-30：減少不必要的 Actions 執行

維護者有 fork 因為推送時執行太多流程而被 GitHub 停用 Actions。本 fork 改為：只改維護紀錄的推送不跑 CI，只改文件的推送不跑 CodeQL。PR、排程與手動執行不變，所以必過檢查不受影響。維護紀錄的連結由推送前的本機檢查把關。

**重審條件**：文件類修改弄壞檢查卻沒被發現時。
