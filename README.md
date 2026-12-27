# Operating System Lab | 創意作業系統互動模擬器

**GitHub Pages 線上展示網址**：`https://<你的GitHub帳號>.github.io/OS-Simulator-Project/`

本專題為作業系統彈性學習週個人實作，將三個核心 OS 概念——**CPU 排程**、**程序同步**與**頁面置換**——轉化為無外部相依、可直接於瀏覽器操作的互動式網頁模擬器。

---

## 1. 已實作功能

### Task 1：CPU Scheduling 模擬器（`task1/`）
- 自訂行程 Arrival Time 與 Burst Time（支援新增、刪除、隨機產生）
- 支援 **FCFS**、**SJF（非搶先）**、**Round Robin（可調整 Time Quantum）**
- 動態呈現 **Gantt Chart** 與 **平均 Waiting Time / Turnaround Time / Response Time / CPU 使用率**

### Task 2：Process Synchronization 模擬器（`task2/`）
- 兩個 Thread（Thread A、Thread B）共用 `counter`（初值 0）
- 支援手動逐步選擇執行 `LOAD` / `ADD` / `STORE`
- 即時顯示共享變數 `counter` 與各 Thread 暫存器（`regA`、`regB`）
- 提供 **無鎖模式（No Lock）** 與 **Mutex 保護模式**

### Task 3：Page Replacement 模擬器（`task3/`）
- 自訂 Reference String 與 Frame 數量（1～8）
- 支援 **FIFO**、**LRU**（及加分項 **Clock**）
- 完整呈現每次存取後的 Frame 內容矩陣與 Page Hit / Page Fault 次數、Fault Rate

---

## 2. 簡要操作方式
1. 開啟首頁後，點選任一任務卡片即可進入對應模擬器。
2. 每個模擬器左上角皆提供「← 返回首頁」連結。
3. 可直接輸入自訂參數，或點擊頁面上的「測試組／案例／自動演示」按鈕快速觀察結果。

---

## 3. 創意設計（協助理解 OS 原理）
- **Task 1**：加入 **Ready Queue 執行順序摘要** 與 **「比較全部演算法」表格**，自動標示平均等待時間最低的演算法，讓學生一眼比較 FCFS / SJF / RR 的差異。
- **Task 2**：加入 **Mutex 持有者徽章**、**Waiting Queue 視覺化** 與 **一鍵自動演示（Lost Update 0→1 與 Mutex 保護 0→2）**，讓抽象的 Race Condition 與臨界區段鎖定過程直觀可見。
- **Task 3**：額外實作 **Clock（Second-Chance）演算法**、提供 **點擊任一欄位顯示「置換原因提示」**，並內建一鍵比較 FIFO / LRU / Clock 功能，清楚呈現不同策略為何產生不同 Fault 數。

---

## 4. 測試紀錄

### Task 1：CPU Scheduling
| 測試組 | 輸入參數 | 預期結果 | 實際結果 |
| --- | --- | --- | --- |
| 測試組 1 | P1(0,5), P2(1,3), P3(2,8), P4(3,2) | SJF 平均 WT 最低；FCFS 與 RR(q=2) 各有對應甘特圖 | 符合預期，比較表正確標示 SJF 最佳 |
| 測試組 2 | P1(0,8), P2(1,1), P3(2,2), P4(3,1) | 短行程被 P1 阻擋，FCFS 平均 WT 偏高，RR(q=2) 回應時間明顯優於 FCFS | 符合預期，動畫與數據一致 |

### Task 2：Process Synchronization
| 測試組 | 操作序列 / 模式 | 預期結果 | 實際結果 |
| --- | --- | --- | --- |
| 測試組 1（無鎖） | A:LOAD → B:LOAD → A:ADD → B:ADD → A:STORE → B:STORE | 重現 Lost Update，counter = 1 | counter = 1，系統顯示 Lost Update 警告 |
| 測試組 2（Mutex） | 同樣交錯點擊 Thread A / B，啟用 Mutex | Thread B 進入 Waiting Queue，完成後 counter = 2 | counter = 2，顯示同步正確 |

### Task 3：Page Replacement
| 測試組 | 輸入參數 | 預期結果 | 實際結果 |
| --- | --- | --- | --- |
| 測試組 1 | `7 0 1 2 0 3 0 4 2 3 0 3 2`，Frame = 3 | FIFO 與 LRU 產生不同 Page Fault 數（LRU 較少） | FIFO 10 次 Fault、LRU 9 次 Fault，結果不同 |
| 測試組 2 | `1 2 3 4 1 2 5 1 2 3 4 5`，Frame = 3 | 正確呈現每次 Frame 變化與置換原因 | 畫面、Hit/Fault 統計與手動推演一致 |

---

## 5. AI 使用說明
- **使用工具**：Google Gemini
- **使用用途**：協助規劃專案目錄架構、生成三個單頁 HTML/CSS/JS 模擬器初稿與版面樣式。
- **自行修改與驗證**：逐項檢查演算法邏輯（FCFS/SJF/RR 甘特圖、Mutex 鎖定與喚醒流程、FIFO/LRU/Clock 置換條件），並使用上述六組測試案例手動驗算結果一致後上傳。

---

## 6. 參考網站與來源
- 介面設計概念參考：NITK OS Simulator v2（僅參考視覺排版與互動理念，程式碼皆為獨立撰寫）
