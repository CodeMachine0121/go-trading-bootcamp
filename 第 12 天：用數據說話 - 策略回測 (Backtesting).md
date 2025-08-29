# 第 12 天：用資料說話 - 策略回測 (Backtesting)

昨天，我們精心設計並實現了一個結合趨勢與動能的複合交易策略。它在邏輯上看起來很完美，但作為一個嚴謹的量化交易者，我們絕不能僅僅滿足於「看起來不錯」。在將任何策略投入哪怕一分錢的模擬資金之前，我們都必須回答一個靈魂拷問：「這個策略在過去的市場中，真的能賺錢嗎？」

今天，我們將正式進入量化交易最核心、最關鍵的環節之一：策略回測 (Backtesting)，我們將搭建一個迷你的回測引擎，讓我們的複合策略在長達數月甚至數年的歷史資料上運行，模擬每一次買入和賣出，並最終生成一份客觀的「成績單」，用冷冰冰的資料來評估策略的歷史表現。

## 第一部分：交易策略 Domain Knowledge

### 1. 什麼是回測？為何它如此重要？

回測，就是利用歷史市場資料，來模擬一個策略在過去某段時間內的表現，從而評估其盈利能力和風險水平的過程。
回測的重要性體現在：

- **策略驗證**: 它是我們驗證一個交易思想是否有效的第一道關卡，一個無法在歷史資料上盈利的策略，很難讓人相信它能在未來賺錢。
- **參數優化**: 我們的策略有許多參數（例如均線週期、RSI 週期）。通過回測，我們可以測試不同參數組合的表現，找到可能最優的設定。
- **風險評估**: 盈利不是唯一指標。回測能告訴我們策略在過去經歷了多大的虧損，即最大回撤 (Max Drawdown)，這有助於我們評估其風險是否在可接受範圍內。
- **建立信心**: 一個經過充分回測並表現良好的策略，能讓交易者在真實市場的波動中，更有信心堅持執行策略，而不是被短期的情緒所左右。

### 2. 避免陷阱：未來函數 (Look-ahead Bias)

未來函數是回測中最隱蔽、也最致命的錯誤。 它指的是在模擬某一天的交易決策時，無意中使用了當天收盤後才能知道的資訊。

舉個例子： 假設你在回測一個「日線」級別的策略，你在模擬 2024年8月10日 的決策時，如果你的程式碼能讀取到 8月10日 的收盤價來決定是否在 8月10日 開盤時買入，你就使用了未來函數。因為在真實世界的 8月10日 開盤時，沒有人能預知當天的收盤價。

如何避免？
我們的回測引擎在模擬第 i 根 K 線的決策時，所有用於計算指標的資料，都必須來自第 i-1 根 K 線以及之前的所有資料。我們昨天的策略邏輯正是遵循了這個原則，所以是安全的。

### 3. 關鍵的績效指標 (Performance Metrics)

一份好的回測報告，至少應該包含以下幾個核心指標：

- **總報酬率 (Total Return)**: 整個回測期間，最終資產相對於初始資產的增長率。
- **夏普比率 (Sharpe Ratio)**: 衡量每承受一單位風險，能夠帶來多少超額回報。這是學術界和業界最常用的衡量策略優劣的指標，越高越好。
- **最大回撤 (Max Drawdown)**: 在整個回測期間，資產淨值從最高點到最低點的最大跌幅。它衡量了策略可能讓你經歷的最痛苦的虧損過程，是評估風險的關鍵指標。

## 第二部分：Coding 實作

我們的目標是搭建一個簡單的回測迴圈。

- **資料準備**: 我們需要從幣安獲取更長的歷史資料，例如過去一年的日線資料，並將其保存為 CSV 檔案，這樣可以避免每次回測都重新請求 API。
- **回測迴圈**: 我們將遍歷每一根歷史 K 線（從某個起始點開始）。
- **模擬帳戶**: 我們會建立一個簡單的變數來模擬我們的帳戶餘額和持倉狀態。
- **執行邏輯**: 在迴圈的每一步，都呼叫我們昨天的複合策略函式來產生交易訊號。
- **更新帳戶**: 如果產生 BUY 訊號且我們是空倉，就模擬買入；如果產生 SELL 訊號且我們是持倉，就模擬賣出。
- **計算績效**: 回測結束後，計算最終的總報酬率。

### 程式碼片段 1：獲取並保存歷史資料 (一次性執行)

我們可以創建一個單獨的 data_fetcher.go 檔案來完成這個任務。

```golang
// in data_fetcher/main.go (一個臨時的工具)
package main

import (
    "encoding/csv"
    "fmt"
    "log"
    "os"
    "go-quant-binance/exchange"
)

func main() {
    // 獲取 365 根日線資料
    klines, err := exchange.GetKlines("BTCUSDT", "1d", 365)
    if err != nil {
        log.Fatalf("獲取 K 線失敗: %v", err)
    }

    // 創建 CSV 檔案
    file, err := os.Create("historical_data.csv")
    if err != nil {
        log.Fatalf("創建 CSV 檔案失敗: %v", err)
    }
    defer file.Close()

    writer := csv.NewWriter(file)
    defer writer.Flush()

    // 寫入表頭
    writer.Write([]string{"OpenTime", "Close"})

    // 寫入資料
    for _, k := range klines {
        writer.Write([]string{
            k.OpenTime.Format("2025-08-26"),
            fmt.Sprintf("%.2f", k.Close),
        })
    }
    fmt.Println("歷史資料已成功保存到 historical_data.csv")
}
```

執行這個程式後，你的專案根目錄下就會有一個 historical_data.csv 檔案。

### 程式碼片段 2：主回測邏輯 main.go

現在，我們修改 main.go 來讀取這個 CSV 檔案並執行回測。

```golang
// in main.go

package main

import (
    "encoding/csv"
    "fmt"
    "io"
    "log"
    "os"
    "strconv"

    "go-quant-binance/strategy"
)

func main() {
    // 1. 從 CSV 讀取歷史資料
    file, err := os.Open("historical_data.csv")
    if err != nil {
        log.Fatalf("打開 CSV 檔案失敗: %v", err)
    }
    defer file.Close()

    reader := csv.NewReader(file)
    reader.Read() // 跳過表頭

    var closingPrices []float64
    for {
        record, err := reader.Read()
        if err == io.EOF {
            break
        }
        if err != nil {
            log.Fatalf("讀取 CSV 記錄失敗: %v", err)
        }
        closePrice, _ := strconv.ParseFloat(record[1], 64)
        closingPrices = append(closingPrices, closePrice)
    }

    fmt.Printf("成功從 CSV 載入 %d 條歷史資料。\n", len(closingPrices))
    fmt.Println("--- 開始回測 ---")

    // 2. 初始化模擬帳戶和參數
    initialBalance := 10000.0 // 初始資金 10000 USDT
    balance := initialBalance
    btcHoldings := 0.0 // 持有的 BTC 數量
    inPosition := false // 是否持倉

    fastPeriod, slowPeriod, rsiPeriod := 10, 20, 14
    
    // 3. 回測迴圈
    // 我們從 slowPeriod+1 的位置開始，確保有足夠資料計算所有指標
    for i := slowPeriod + 1; i < len(closingPrices); i++ {
        // --- 準備當前時間點的資料 ---
        currentPrice := closingPrices[i]
        pricesSoFar := closingPrices[:i]
        prevPrices := closingPrices[:i-1]

        // --- 計算指標 ---
        fastMA, _ := strategy.CalculateSMA(pricesSoFar, fastPeriod)
        slowMA, _ := strategy.CalculateSMA(pricesSoFar, slowPeriod)
        prevFastMA, _ := strategy.CalculateSMA(prevPrices, fastPeriod)
        prevSlowMA, _ := strategy.CalculateSMA(prevPrices, slowPeriod)
        rsi, _ := strategy.CalculateRSI(pricesSoFar, rsiPeriod)

        // --- 產生訊號 ---
        signal := strategy.CheckCompoundSignal(fastMA, slowMA, prevFastMA, prevSlowMA, rsi)

        // --- 執行交易模擬 ---
        if signal == "BUY" && !inPosition {
            btcHoldings = balance / currentPrice // 用全部餘額買入
            inPosition = true
            fmt.Printf("日期 %d: 買入 @ %.2f | 資產: %.2f BTC\n", i, currentPrice, btcHoldings)
        } else if signal == "SELL" && inPosition {
            balance = btcHoldings * currentPrice // 賣出全部 BTC
            btcHoldings = 0.0
            inPosition = false
            fmt.Printf("日期 %d: 賣出 @ %.2f | 餘額: %.2f USDT\n", i, currentPrice, balance)
        }
    }

    // 4. 計算最終績效
    finalBalance := balance
    if inPosition { // 如果回測結束時仍在持倉，按最後一天價格計算資產
        finalBalance = btcHoldings * closingPrices[len(closingPrices)-1]
    }

    totalReturn := ((finalBalance - initialBalance) / initialBalance) * 100
    fmt.Println("--- 回測結束 ---")
    fmt.Printf("初始資金: %.2f USDT\n", initialBalance)
    fmt.Printf("最終資產: %.2f USDT\n", finalBalance)
    fmt.Printf("總報酬率: %.2f%%\n", totalReturn)
}
```

## 本日總結與預告

今天，我們掌握了將交易思想轉化為可量化績效的核心技能！
我們學習了策略回測的根本重要性，了解了必須警惕的「未來函數」陷阱，並認識了評估策略優劣的幾個關鍵指標。最重要的是，我們親手搭建了一個雖然簡單但功能完備的回測引擎，從讀取歷史資料、模擬交易到計算最終報酬率，完整地走完了整個流程。現在，你擁有了一個可以用客觀資料來迭代和優化你的交易策略的強大工具。

我們的交易世界至今還局限於中心化交易所 (CEX) 的圍牆之內。然而，區塊鏈世界最激動人心的創新，往往發生在無需許可、完全透明的去中心化世界。

明天 (第 13 天)，我們將踏出進入新世界的第一步。 我們將開始探索去中心化交易所 (DEX)，了解 AMM（自動化做市商） 這一革命性的機制是如何運作的，並學習如何使用 Go 語言，跨過 API 的圍牆，直接與區塊鏈（幣安智能鏈 BSC）進行最底層的互動！
準備好迎接一場思維模式的轉變了嗎？我們明天見！