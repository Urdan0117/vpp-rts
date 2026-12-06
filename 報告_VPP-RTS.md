# 虛擬電廠即時排程系統（VPP-RTS）

> 國立成功大學「即時系統」課程小組專案。本文件說明整個系統的問題定義、設計與實際執行結果。
> 所有數字都來自目前版本程式的實際輸出，重現方式見[第 11 節](#11-如何重現本文數字)。
> 原始繳交的報告是 `報告_VPP-RTS.pdf`，本文件依交件後修正過的程式重新整理。

## 摘要

虛擬電廠（Virtual Power Plant, VPP）裡的發電設備可以視為即時系統中的**處理器**，有時間限制的用電需求則是**任務**；如此一來，電力調度就成為即時排程問題。系統在 72 小時、每格 1 小時的時間軸上完成四件事：

1. 產生符合規格的週期任務集。
2. 用混合整數線性規劃（MILP）解出日前排程。
3. 用排程留下的剩餘電力，對臨時任務做接收測試。
4. 計算所有效能指標。

Level 2 進一步放寬三個理想假設（再生能源預測必準、理想儲能、任務無先後順序），並實作滾動視窗再最佳化的動態排程器。

| 項目 | 結果 |
|---|---|
| 週期任務集 | 8 個任務、47 個 job、密度 1.53、frame size 4 |
| 硬截止任務（47 個週期 job + 6 個 sporadic） | 靜態、動態都 **0 逾時** |
| 非週期任務（10 個） | 靜態逾時 2 個 → 動態 **0 個** |
| 總目標值 | 靜態 −45,219.6 → 動態 **−55,660.6**（改善 10,441） |
| 自我檢核 | Level 1 62/62、Level 2 76/76；助教 checker 0 違規 |

---

## 1. 問題定義

### 1.1 處理器：三類發電設備

| 類別 | 設備 | 特性 |
|---|---|---|
| 傳統機組 $I_g$ | thermal\_1、thermal\_2 | 可控出力；有開關機、最小開／關機時間、爬升率、固定與變動成本 |
| 再生能源 $I_r$ | pv\_1（60 MW）、pv\_2（80 MW） | 出力上限 = 額定容量 × 日前預測比例 |
| 儲能 $I_b$ | battery\_1、battery\_2 | 可充可放但不能同時；受 SOC 上下限約束 |

| 機組 | 出力下／上限（MW） | 爬升 RU／RD | 最小開／關（h） | 固定成本（\$/h） | 變動成本（\$/MWh） |
|---|---|---|---|---|---|
| thermal\_1 | 15 / 80 | 15 / 15 | 3 / 2 | 1200 | 42 |
| thermal\_2 | 10 / 45 | 20 / 20 | 2 / 2 | 600 | 70 |

thermal\_1 變動成本低，適合當基載；thermal\_2 啟動便宜但每 MWh 較貴，適合當尖峰備用。每顆電池各有一個充電需求（battery\_1\_chg、battery\_2\_chg），充電只能由機組或太陽能供應，不能由另一顆電池放電供應。

### 1.2 任務：三類用電需求

| 類別 | 截止性質 | 處理方式 |
|---|---|---|
| 週期任務 $J_p$ | 硬截止 | 每隔週期 $p$ 釋放一次，必須在截止前執行滿 $e$ 格 |
| 零星任務 $J_s$（sporadic） | 硬截止 | 臨時出現，要先通過接收測試；接受了就一定要準時完成 |
| 非週期任務 $J_a$（aperiodic） | 軟截止 | 可以晚完成，晚了只記 miss 和 tardiness |

### 1.3 目標函數：三個互相衝突的目標

$$
\min F = \alpha f_1 + f_2 + f_3,\qquad \alpha = 10000
$$

$$
f_1 = \sum_{j\in J_a}\mathrm{Miss}_j,\qquad
f_2 = \sum_{i\in I_g}\sum_{t}\big(\mathrm{cost}^{\mathrm{fix}}_i\cdot\min(1,P_{i,t}) + \mathrm{cost}^{\mathrm{var}}_i\cdot P_{i,t}\big),\qquad
f_3 = -\sum_t \lambda_t\,\mathrm{Sell}_t
$$

- $f_1$：非週期逾時數，乘上罰款 $\alpha$ 換成金額。
- $f_2$：傳統機組成本。
- $f_3$：售電收益取負號，最小化 $f_3$ 就是最大化收益。

三個目標彼此拉扯：少漏任務要保留更多電，保留電就要多開機組（$f_2$ 上升），或少賣電（$f_3$ 變差）。

---

## 2. 系統架構

![系統流程：Phase 1 產生的同一份任務集，分別交給 Level 1 靜態排程與 Level 2 動態排程，最後比較兩者的指標](docs/pipeline.drawio.svg)

流程圖用 draw.io 繪製，原始檔是 [`docs/pipeline.drawio`](docs/pipeline.drawio)。`docs/pipeline.drawio.svg` 內嵌了圖的原始資料，用 draw.io 開啟就能直接編輯。

程式依單一職責拆分：

| 元件 | 負責 |
|---|---|
| `TaskSetGenerator` | 產生任務；計算交給 `FrameSizeCalculator`，驗證交給 `TaskSetValidator` |
| `VppMilpFormulator` | 建立決策變數、目標函數和 23 條限制式，以及 Level 2 的放寬限制 |
| `SchedulerResultExtractor` | 把 solver 解出的變數值逐格整理成 JSON |
| `AcceptanceTester` | 在日前排程的剩餘電力上接受或拒絕臨時任務 |
| `AdvancedScheduler` | 滾動視窗再最佳化 |
| `Evaluator` | 計算所有指標，定義與助教 checker 一致 |

資料模型用 Pydantic 定義，檔案讀寫集中在 `JsonIO`。

---

## 3. Phase 1：週期任務集生成

`TaskSetGenerator` 反覆「隨機產生 → 計算 frame size → 驗證」，直到通過所有規格限制。為了讓最難滿足的條件一定成立，生成順序是刻意安排的：

1. 先產生 $d = e$ 的任務（規格 1-6：至少 20% 的任務 $d = e$）。
2. 再產生 2 個 $e = 2$ 的非搶占任務（規格 1-7）。
3. 其餘隨機補足，並維持至少 3 種週期。

Frame size $f$ 取最小可行值，須同時滿足：

$$
f \ge \max_j e_j,\qquad 72 \bmod f = 0,\qquad 2f - \gcd(f, p_j) \le d_j\ \ \forall j
$$

### 3.1 Job 展開規則

第 $k$ 個 instance（從 1 起算）在 $r + (k-1)p$ 釋放，絕對截止是 $\text{release} + d - 1$。**所有 release ≤ 72 的 instance 都算數**，截止超過 72 的就截在 72，這和助教 checker 的展開方式相同。驗證器另外要求每個 instance 截斷後的視窗都至少有 $e$ 格；否則那個 job 不論怎麼排都不可能完成。這條規則是交件後補上的，見[第 10 節](#10-交件後的修正)。

### 3.2 本次任務集（seed 20260526）

| ID | $r$ | $p$ | $e$ | $d$ | $w$（MWh） | 搶占 | job 數 |
|---|---|---|---|---|---|---|---|
| p1 | 5 | 7 | 2 | 7 | 17 | 否 | 10 |
| p2 | 9 | 10 | 2 | 8 | 14 | 否 | 7 |
| p3 | 4 | 13 | 2 | 8 | 15 | 是 | 6 |
| p4 | 6 | 19 | 2 | 16 | 15 | 是 | 4 |
| p5 | 14 | 16 | 4 | 4 | 11 | 是 | 4 |
| p6 | 2 | 12 | 4 | 4 | 8 | 否 | 6 |
| p7 | 8 | 15 | 2 | 10 | 17 | 否 | 5 |
| p8 | 6 | 15 | 1 | 12 | 16 | 是 | 5 |

| 規格 | 要求 | 本次 |
|---|---|---|
| job 總數 | > 30 | 47 |
| 密度 $\sum e_j/p_j$ | ≥ 0.7 | 1.53 |
| 週期種類 | ≥ 3 | 7 種 |
| $d = e$ 的任務 | ≥ 20% | p5、p6（25%） |
| $e \ne 1$ 的非搶占任務 | ≥ 2 | p1、p2、p6、p7 |
| $w \ge 14$ 的任務 | ≥ 2 | 6 個 |
| frame size | 通過上式 | $f = 4$；最緊的是 p1（$2\cdot4-\gcd(4,7)=7 \le 7$） |

---

## 4. Phase 2：日前 MILP 排程

### 4.1 決策變數

| 變數 | 意義 |
|---|---|
| $P_{i,t}$ | 設備 $i$ 在 $t$ 的總出力 |
| $k_{j,i,t}$ | 設備 $i$ 在 $t$ 供給需求 $j$ 的能量 |
| $u_{i,t}$、$\mathrm{start}_{i,t}$、$\mathrm{stop}_{i,t}$ | 機組開機／啟動／停機（二元） |
| $\mathrm{charge\_b}_{i,t}$、$\mathrm{discharge\_b}_{i,t}$ | 電池充電／放電旗標（二元、互斥） |
| $\mathrm{SOC}_{i,t}$ | 第 $t$ 格結束時電池儲存多少能量 |
| $\mathrm{Sell}_t$ | 第 $t$ 格售電量 |
| $x_{j,t}$ | 需求 $j$ 在 $t$ 是否執行（二元） |

規格裡的 $\min(1,\cdot)$ 不是線性的。實作用二元變數 $u$（機組有沒有開）和 $x$（需求有沒有執行）把它線性化，模型才能交給 MILP solver。

### 4.2 核心限制式

$$
\begin{aligned}
&\text{(C1) 執行時收滿需求} && \textstyle\sum_i k_{j,i,t} = w_j\,x_{j,t} \\
&\text{(C3) 截止前累積 } e \text{ 格} && \textstyle\sum_{t=r_j}^{r_j+d_j-1} x_{j,t} = e_j \\
&\text{(C7) 爬升率} && P_{i,t}-P_{i,t-1}\le RU_i,\quad P_{i,t-1}-P_{i,t}\le RD_i \\
&\text{(C13) 太陽能上限} && P_{i,t}\le \mathrm{cap}_i\cdot\mathrm{forecast}_{i,t} \\
&\text{(C16) SOC 平衡} && \mathrm{SOC}_{i,t}=\mathrm{SOC}_{i,t-1}+\textstyle\sum_{\text{充電}}k - P_{i,t} \\
&\text{(C23) 供需平衡} && \textstyle\sum_i P_{i,t}=\sum_j\sum_i k_{j,i,t}+\mathrm{Sell}_t
\end{aligned}
$$

| 群組 | 編號 | 內容 |
|---|---|---|
| 任務 | C1–C3、C5 | 執行時收滿 $w$；釋放前不執行；截止前累積 $e$ 格；非搶占必須連續 |
| 非週期 | C4 | $\mathrm{Miss}_j$ 的定義 |
| 機組 | C6–C12 | 出力上下限、爬升率、最小開／關機時間、初始狀態延續 |
| 太陽能 | C13 | 出力 ≤ 容量 × 預測 |
| 儲能 | C14–C19、C21 | 充放電上限、SOC 平衡與上下限、不可同時充放、充電不能由電池供應 |
| 售電與平衡 | C20、C22、C23 | 各設備供給 ≤ 出力；售電 ≥ 0；每小時總發電 = 需求 + 充電 + 售電 |

### 4.3 求解設定與取捨

用 PuLP 內建的 CBC 一次解完整個 72 小時。Level 1 的 MILP 只放週期 job 和充電 job，臨時任務交給 Phase 3，所以 solver 內的 $f_1 = 0$。

CBC 設定 **時限 120 秒、相對 gap 1%**，先達到哪個就停，回傳目前最好的可行解。理由如下：

- 週期任務的截止是硬限制，任何可行解都滿足，時限只影響目標值好壞，不影響正確性。
- 難的任務集要證明最佳可能要 5 分鐘以上，但很早就有接近最佳的解。

| seed 11（最難的一組） | 目標值 | 與最佳差距 |
|---|---|---|
| 60 秒 | −83,897 | 2.0% |
| **120 秒（採用）** | **−85,416** | **0.27%** |
| 217 秒 | −85,639.6 | 0.005% |
| 290 秒（證明最佳） | −85,643.6 | 0 |

seed 1–20 中有 17 組在 9–50 秒內就證明最佳；本文的任務集 42 秒內達到 1% gap。

---

## 5. Phase 3：接收測試與保留策略

### 5.1 保留量從哪裡來

MILP 解完後，原本要賣到市場的剩餘電力 $\mathrm{Sell}_t$ 就是保留量。它可以拆成各設備的剩餘出力：

$$
\mathrm{spare}_{i,t} = P_{i,t} - \textstyle\sum_j k_{j,i,t},\qquad \sum_i \mathrm{spare}_{i,t} = \mathrm{Sell}_t\ \ (\text{由 C23})
$$

接受一個任務時，把它每格的需求 $w$ 從 spare 轉給這個任務，同時把 $\mathrm{Sell}_t$ 扣掉一樣多。總發電不變，所以 C20、C23 仍然成立，不需要重解 MILP。

### 5.2 決策規則

- **Sporadic（硬截止）**：只有在 $[r, r+d-1]$ 內找得到 $e$ 格、每格保留量都 ≥ $w$ 時才接受，否則拒絕。
- **Aperiodic（軟截止）**：盡量在 72 前排完；完成時間超過軟截止就記為 miss。
- **搶占**：可搶占的任務可以用不連續的時槽；不可搶占的任務必須是一段連續視窗。

每個決策（接受或拒絕、時槽、完成時間、理由）都寫進 `acceptance_test_log.json`。

### 5.3 靜態結果（6 個 sporadic、10 個 aperiodic）

- **Sporadic**：6 個全部接受，sporadic value rate = 1.0。例如 s2 在 $[14, 23]$ 內排到第 21–23 格。
- **Aperiodic**：10 個都排進去了，但有 2 個晚於軟截止：
  - a2 在第 22 格完成，軟截止是 17。
  - a5 在第 47 格完成，軟截止是 42。

  所以軟逾時率是 0.2，最大 tardiness 是 5。

原因是 Phase 3 只能用 MILP 剛好剩下的電，沒辦法要求 MILP 為臨時任務預留。在 a2、a5 的視窗裡，剩餘電力被前面的任務用掉了。Level 2 就是要解決這件事（第 7 節）。

---

## 6. Phase 4：效能指標

| 指標 | 定義 |
|---|---|
| hard\_deadline\_miss\_rate | 逾時的（週期 + 已接受 sporadic）／總數；被拒絕的 sporadic 不計入分子和分母 |
| soft\_deadline\_miss\_rate | 逾時的 aperiodic／aperiodic 總數 |
| average / max\_tardiness | $T_j = \max(0, C_j - d_j)$ |
| average / max\_response\_time | $R_j = C_j - r_j$ |
| completion\_time\_jitter | 每個週期任務各 instance 完成時間的母體標準差，再對任務取平均 |
| sporadic\_value\_rate | 在硬截止前完成的 sporadic 執行格數／所有 sporadic 執行格數 |
| generator\_cost、market\_revenue | $f_2$；$\sum_t \lambda_t\,\mathrm{Sell}_t$ |
| objective\_value | $\alpha\cdot$ 軟逾時數 + 機組成本 − 售電收益 |

$C_j$ 是最後一個執行格的時間；job 要執行滿 $e$ 格才算完成。這些慣例都和助教 checker 一致。

---

## 7. Level 2-A：放寬三個假設

規格規定：可以改符號、加參數，但**不能新增決策變數**。下面每條限制都只用 Level 1 原有的 $P$、$k$、$\mathrm{SOC}$、$\mathrm{Sell}$、$x$。參數放在 `runtime_config.json`，全部設回預設值時，模型和 Level 1 完全相同。

| 參數 | 符號 | 本次值 | 放寬的假設 |
|---|---|---|---|
| charge\_efficiency | $\eta_c$ | 0.95 | 理想儲能 |
| discharge\_efficiency | $\eta_d$ | 0.95 | 理想儲能 |
| self\_discharge\_rate | $\sigma$ | 0.002 | 理想儲能 |
| cycle\_limit | $N$ | 3.0 | 理想儲能 |
| soc\_power\_floor | $\varphi$ | 0.5 | 理想儲能 |
| aging\_cost | $c_{\mathrm{age}}$ | 2.0 \$/MWh | 理想儲能 |
| renewable\_uncertainty\_margin | $\beta$ | 0.15 | 預測必準 |
| precedence | — | 自動挑選（本次 p6\_1 → p3\_1） | 任務無先後順序 |

**再生能源不確定性**

$$
\text{(R1)}\quad P_{i,t} \le \mathrm{cap}_i\cdot\mathrm{forecast}_{i,t}\cdot(1-\beta)
$$

日前計畫不完全相信預測，保留 15% 的邊際。

**真實儲能**（直接改寫 C16、C18）

$$
\begin{aligned}
&\text{(R2–R4)} && \mathrm{SOC}_{i,t} = (1-\sigma)\,\mathrm{SOC}_{i,t-1} + \eta_c\,\mathrm{charge}_{i,t} - P_{i,t}/\eta_d \\
&\text{(R5)} && P_{i,t}/\eta_d \le (1-\sigma)\,\mathrm{SOC}_{i,t-1} - \mathrm{soc}^{\min}_i \\
&\text{(R6 循環上限)} && \textstyle\sum_t P_{i,t} \le N\,(\mathrm{soc}^{\max}_i - \mathrm{soc}^{\min}_i) \\
&\text{(R7 放電隨 SOC 縮減)} && P_{i,t} \le \mathrm{dis}_i\big[\varphi + (1-\varphi)\tfrac{\mathrm{SOC}_{i,t-1}-\mathrm{soc}^{\min}_i}{\mathrm{soc}^{\max}_i-\mathrm{soc}^{\min}_i}\big] \\
&\text{(R8 充電隨 SOC 縮減)} && \mathrm{charge}_{i,t} \le \mathrm{chg}_i\big[\varphi + (1-\varphi)\tfrac{\mathrm{soc}^{\max}_i-\mathrm{SOC}_{i,t-1}}{\mathrm{soc}^{\max}_i-\mathrm{soc}^{\min}_i}\big] \\
&\text{(R9 老化成本)} && F \mathrel{+}= \textstyle\sum_{i\in I_b}\sum_t c_{\mathrm{age}}\,P_{i,t}
\end{aligned}
$$

**任務先後順序**

$$
\text{(R10)}\quad e_a\,x_{b,t} \le \textstyle\sum_{s<t} x_{a,s}
$$

$a$ 全部執行完之前，$b$ 不能開始。

**保留下限**（供動態排程使用）

$$
\text{(R-reserve)}\quad \mathrm{Sell}_t \ge R_t
$$

用售電量的下限，強制 MILP 在指定時段留下可以轉給臨時任務的電。

---

## 8. Level 2-B：滾動視窗動態排程

### 8.1 方法

Level 1 在 $t = 0$ 一次決定整個 $[1, 72]$。`AdvancedScheduler` 則沿著時間往前走，在觸發點對剩下的時段重新最佳化。

1. **觸發時機**有三種：
   - 每 24 格一次。
   - 每個 sporadic 釋放時，因為硬截止任務要立刻決定接不接受。
   - 實際太陽能和預測偏差最大的時點，最多 3 個，且和其他觸發點至少相隔 12 格。

   本次這組資料沒有新增偏差觸發點。
2. **揭露任務**：每輪開始時，揭露 release 早於下一個觸發點的臨時任務。
3. **線上接收看能否預留**：對揭露的任務加上 R-reserve，檢查重新最佳化後，它的視窗內能否留出足夠電力。硬截止任務不可行就拒絕；接受的任務會隨區塊一起凍結，所以一定準時完成。
4. **凍結已執行的部分**（`pin_prefix`）：$[1, t_0)$ 內的變數固定為實際執行值，只重解 $[t_0, 72]$。被固定的變數會在 presolve 被消掉，所以每次重解都很快；機組開關機時間、爬升、SOC 也能正確接續。
5. **太陽能實現值**：用固定種子的隨機模型（標準差 0.2，seed 42）在預測附近產生「實際」出力。已承諾的區塊用實際值，尚未揭露的未來時段則用預測值打 85 折。

每次重解的設定是 gap 20%、時限 10 秒，確保線上決策能及時算完。

### 8.2 為什麼選這個方法

- **重用模型**：沿用 Level 1 的 MILP，正確性可以用同一套驗證器檢查。
- **頻率可控**：重排頻率由觸發規則決定，次數有上限（本次 9 輪）。
- **計算成本低**：因為前段被凍結，越後面的輪次模型越小。本次 9 輪合計約 9 秒。

**限制**：揭露規則是「下一個觸發點之前釋放的都先揭露」，等於在一個區塊內可以提早看到幾格後才釋放的任務。真正的線上系統要在 release 當下才知道。

---

## 9. 實際結果與三目標權衡

### 9.1 情境 A：6 個 sporadic + 10 個 aperiodic（`demo_jobs.json`）

**動態排程的 9 輪**

| 輪 | 觸發 $t_0$ | 觸發原因 | 承諾區間 | 本輪揭露 | 結果 |
|---|---|---|---|---|---|
| 1 | 1 | 起始 | [1, 1] | — | 建立初始計畫 |
| 2 | 2 | s1 釋放 | [2, 13] | s1、a1、a2 | 全部接受 |
| 3 | 14 | s2 釋放 | [14, 24] | s2、a3 | 全部接受 |
| 4 | 25 | 每 24 格 | [25, 27] | a4 | 接受 |
| 5 | 28 | s3 釋放 | [28, 39] | s3、a5 | 全部接受 |
| 6 | 40 | s4 釋放 | [40, 48] | s4、a6 | 全部接受 |
| 7 | 49 | 每 24 格 | [49, 52] | a7 | 接受 |
| 8 | 53 | s5 釋放 | [53, 65] | s5、a8、a9 | 全部接受 |
| 9 | 66 | s6 釋放 | [66, 72] | s6、a10 | 全部接受 |

9 輪都沒有拒絕，也沒有重排失敗。47 個週期 job 和 6 個 sporadic 都在硬截止前完成，10 個 aperiodic 都在軟截止前完成。

**靜態 vs 動態**

| 指標 | 靜態 L1 | 動態 L2 | 差異 |
|---|---|---|---|
| objective\_value | −45,219.6 | **−55,660.6** | −10,441.0（較好） |
| generator\_cost | 296,580.0 | 313,544.1 | +16,964.1 |
| market\_revenue | 361,799.6 | 369,204.7 | +7,405.1 |
| hard\_deadline\_miss\_rate | 0 | 0 | — |
| soft\_deadline\_miss\_rate | 0.2 | **0** | −0.2 |
| average / max\_tardiness | 0.16 / 5 | 0 / 0 | — |
| average / max\_response\_time | 3.95 / 14 | 3.37 / 11 | −0.59 / −3 |
| completion\_time\_jitter | 20.28 | 20.08 | −0.20 |
| sporadic\_value\_rate | 1.0 | 1.0 | — |

**能量去向**

| | 靜態 L1 | 動態 L2 |
|---|---|---|
| 太陽能使用（MWh） | 1,524.6（照預測） | 1,465.8（實際值，比預測少 3.9%） |
| 火力發電（MWh） | 4,520.0 | 4,765.3 |
| 電池放電（MWh） | 838.4 | 364.3 |
| 售電量（MWh） | 4,182.6 | 4,320.2 |
| thermal\_1／thermal\_2 開機時數 | 63 / 19 | 67 / 20 |

**解讀**

- **少漏任務**：動態法在任務到達時就為它預留電，避開了 a2、a5 的軟逾時，省下 $2\alpha = 20{,}000$ 的罰款。這是總目標改善的主要來源。
- **機組成本增加 16,964**：原因有兩個。
  - 太陽能實際比預測少，缺口要由火力補。
  - 電池加上效率損失、老化成本和循環上限之後，放電量從 838 MWh 降到 364 MWh，原本由電池供應的電也改由火力供應。
- **售電收益反而增加 7,405**：火力多發的電有一部分在高價時段賣出。
- **帳算起來**：20,000 − 16,964 + 7,405 = 10,441，就是總目標的改善幅度。

### 9.2 情境 B：助教範例 2 個 sporadic + 3 個 aperiodic

| 指標 | 靜態 L1 | 動態 L2 |
|---|---|---|
| objective\_value | **−84,803.6** | −71,489.1 |
| generator\_cost | 296,580.0 | 305,109.8 |
| market\_revenue | 381,383.6 | 376,598.9 |
| soft\_deadline\_miss\_rate | 0 | 0 |
| average\_response\_time | 3.83 | 3.62 |

這組任務少，靜態法本來就沒有漏任何任務，動態法沒有罰款可以省。剩下的只有放寬假設的代價：太陽能實際較少、電池變貴又有損耗。所以動態法的總目標**反而差了 13,315**。

### 9.3 三目標權衡的結論

- **sporadic value rate**：兩個情境、兩種方法都是 1.0。這組任務集的剩餘電力足以接下所有硬截止任務，權衡主要發生在 aperiodic miss、機組成本與售電收益之間。
- **動態法什麼時候值得**：它的價值在「能救回多少逾時」。任務多、會互相搶電時（情境 A），預留電力的效益大於多花的成本；任務少時（情境 B），沒有逾時可以救，只會因為物理限制更貼近現實而多花成本。
- **公平比較的前提**：L2 的模型比 L1 更貼近現實（太陽能有誤差、電池有損耗），兩者差距同時反映「動態決策」與「更嚴格的模型」兩個效果。L1 的數字其實偏樂觀。
- **為什麼兩個情境的靜態機組成本相同**（都是 296,580）：L1 的 MILP 只排週期 job 和充電 job，臨時任務只是從售電量中轉走電力，不會改變機組的排程。

---

## 10. 交件後的修正

交件後拿助教提供的 checker 和多組隨機種子重新驗證，找到並修正了四個問題：

| 問題 | 原因 | 修正 |
|---|---|---|
| 隨機種子中有 69% 會產生排不完的任務集，checker 判為 FAIL | 任務集最後一個 instance 的視窗被 72 截斷後比 $e$ 短；我們的驗證器又默默把這種 job 丟掉，所以沒發現 | 生成器加上「每個 instance 截斷後的視窗都塞得下 $e$」的檢查；job 數改用 release ≤ 72 計算，與 checker 一致；驗證器不再丟 job |
| 驗證器的 response time 和規格不同 | 定義寫錯 | 改成規格 5-4 的 $R_j = C_j - r_j$ |
| Level 2 在 Windows 上偶爾卡死，CPU 閒置、時限也失效 | 傳了 `threads=1` 給 CBC。只要有這個選項（即使是 1），CBC 就會進入平行分支模式，在 Windows 上會死結 | 拿掉這個選項。CBC 預設就是單一執行緒，結果也可以重現；原本會卡死的任務集現在 10–17 秒就解完 |
| Level 1 有些任務集要解 5 分鐘以上 | 程式要求證明最佳解 | 加上 120 秒時限與 1% gap，取捨見 4.3 節 |

修正後用固定種子和多組隨機種子驗證：Level 1 自我檢核 62/62、Level 2 76/76，助教 checker 0 違規，pytest 61 項全部通過。

---

## 11. 如何重現本文數字

```bash
pip install "pulp>=2.9" "pydantic>=2.13" pytest

# 情境 A（本文主要數字）：seed 20260526 + demo_jobs.json，L1 + L2 + 比較表
python -c "from src.config import config; config.task_seed = 20260526; config.demo_jobs_filename = 'demo_jobs.json'; from src.main import run_level2; run_level2()"

# 情境 B：改用預設的 aperiodic_n_sporadic.json（助教範例）
python -c "from src.config import config; config.task_seed = 20260526; from src.main import run_level2; run_level2()"

# 自我檢核
python -m src.validator
python -m src.validator --level 2
```

整個流程約 1 分鐘，其中 L1 約 42 秒、L2 約 9 秒。L1 在時限或 gap 內就會停止，所以在不同速度的機器上，目標值可能有些微差異。要逐位元重現，把 `src/config.py` 的 `l1_time_limit` 設成 `None`。

## 12. 程式結構

```
src/
├── main.py                 # 管線入口：main() 跑 L1；run_level2() 跑 L1 + L2 + 比較
├── config.py               # 路徑、常數、task_seed、L1 求解時限
├── task_generator.py       # Phase 1 入口
├── scheduler.py            # Phase 2 + 3 入口
├── evaluator.py            # Phase 4
├── advanced_scheduler.py   # Level 2 動態排程
├── validator.py            # 依評分表自我檢核（只用標準函式庫）
├── generator/              # 任務生成、frame size、驗證
├── rt_scheduler/           # MILP 建模、接收測試、放寬參數、結果解析
├── model/                  # Pydantic 資料模型
└── utils/                  # JSON 讀寫
input/                      # 設備參數、電價、demo 臨時任務
runtime_config.json         # Level 2 放寬參數與動態排程參數
test/                       # pytest
```
