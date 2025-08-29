# 第 10 天：進階技術指標 - RSI 指標

昨天，我們成功地建立了一條 WebSocket 即時資料管道，讓我們的機器人能夠即時感知市場的脈搏，我們有了最快的資料，現在需要更聰明的大腦來解讀它。

到目前為止，我們的策略核心是**移動平均線 (Moving Average)**，它非常擅長告訴我們趨勢的方向。但它無法回答一個關鍵問題：「這個趨勢有多強？是不是已經漲得太多/跌得太深，快要反轉了？」

今天，我們將學習一個全新的、也是專業交易者最常使用的技術指標之一 —— **RSI (Relative Strength Index, 相對強弱指標)**，它是一個「動能震盪指標」，專門用來衡量價格變動的速度與強度，幫助我們判斷市場是否處於「超買」或「超賣」的極端狀態。

## 第一部分：交易策略 Domain Knowledge

### 1. 什麼是 RSI？

RSI 由技術分析大師 **J. Welles Wilder Jr**. 發明，它通過計算一段時間內價格上漲總幅度和下跌總幅度的比率，來判斷市場的內在強度。

- **「震盪指標 (Oscillator)」**: 它的值永遠在 0 到 100 之間來回擺動。
- **它衡量的是「動能 (Momentum)**: 它關心的是價格上漲或下跌的速度，快速且持續的上漲會推高 RSI，反之亦然。
- **標準週期**: 最常用的計算週期是 14 (例如 14 天、14 小時)。

### 2. 如何解讀 RSI 的訊號？

RSI 的核心用法是識別兩個關鍵區域：

| 狀態                  | RSI 數值範圍 | 定義                                                  | 解讀                                                                                                                                                                                 |
| --------------------- | ------------ | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **超買 (Overbought)** | 70 以上      | 當 RSI 值攀升到一個較高的水平時，市場被認為是「超買」 | 這並不意味著價格會立刻下跌，而是發出一個警示訊號：市場上漲的動能可能過於迅猛，買方力量可能正在衰竭，價格隨時有回檔或反轉的風險。聰明的交易者此時會考慮逐步獲利了結，而不是追高買入。 |
| **超賣 (Oversold)**   | 30 以下      | 當 RSI 值跌落到一個較低的水平時，市場被認為是「超賣」 | 同樣地，這是一個警示訊號：市場下跌的動能可能過於劇烈，賣方力量可能已近強弩之末，價格隨時有反彈或反轉的可能。這往往被視為尋找潛在買入機會的區域。                                     |

### 3. RSI 的進階用法：策略組合

單獨使用 RSI 的超買超賣訊號可能會產生很多雜訊，專業的交易者通常會將它與我們之前學過的 **趨勢指標（如均線交叉）** 結合，形成更強大的交易邏輯。

> 例如： 「當均線形成黃金交叉（確認上升趨勢），並且 RSI 從 30 以下的超賣區回升時，執行買入操作。」

這個組合策略的優勢在於，它同時利用了趨勢和動能兩個維度的資訊，過濾掉了許多在震盪行情中的錯誤訊號，從而提高了策略的勝率。

## 第二部分：Coding 實作

今天的目標是編寫一個 Go 函式 calculateRSI，它能接收一個價格序列和一個週期，並回傳最新的 RSI 值。
RSI 的計算比 SMA 稍微複雜一些，它涉及到計算平均漲幅和平均跌幅。我們將在程式碼中一步步實現它。

今天我們將暫時回到「拉取式」的 REST API 來獲取一批歷史資料，因為這更有利於我們驗證 RSI 計算的準確性，請用以下完整程式碼替換你的 main.go 檔案。

```golang
package main

import (
    "context"
    "fmt"
    "strconv"

    "github.com/adshao/go-binance/v2"
)

// calculateRSI 函式接收一個收盤價切片和一個週期，回傳最新的 RSI 值
func calculateRSI(prices []float64, period int) (float64, error) {
    // 確保有足夠的資料來計算
    if len(prices) <= period {
        return 0, fmt.Errorf("資料點不足，需要至少 %d 個，但只有 %d 個", period+1, len(prices))
    }

    var gains, losses []float64
    // 1. 計算每個週期的價格變化，並分離出上漲和下跌
    for i := 1; i < len(prices); i++ {
        change := prices[i] - prices[i-1]
        if change > 0 {
            gains = append(gains, change)
            losses = append(losses, 0)
        } else {
            gains = append(gains, 0)
            losses = append(losses, -change) // 我們關心的是跌幅的絕對值
        }
    }

    // 2. 計算第一個週期的平均漲幅和跌幅
    var avgGain, avgLoss float64
    for i := 0; i < period; i++ {
        avgGain += gains[i]
        avgLoss += losses[i]
    }
    avgGain /= float64(period)
    avgLoss /= float64(period)

    // 3. 使用 Wilder's Smoothing 方法平滑後續的平均值
    for i := period; i < len(gains); i++ {
        avgGain = (avgGain*float64(period-1) + gains[i]) / float64(period)
        avgLoss = (avgLoss*float64(period-1) + losses[i]) / float64(period)
    }

    // 4. 計算 RS (相對強度) 和 RSI
    if avgLoss == 0 {
        return 100, nil // 如果平均跌幅為0，代表一直在漲，RSI 為 100
    }
    rs := avgGain / avgLoss
    rsi := 100 - (100 / (1 + rs))

    return rsi, nil
}

func main() {
    client := binance.NewClient("", "")

    // 獲取足夠多的資料來計算 RSI，例如 100 根 4 小時 K 線
    binanceKlines, err := client.NewKlinesService().Symbol("BTCUSDT").
        Interval("4h").Limit(100).Do(context.Background())
    if err != nil {
        fmt.Println("獲取 K 線失敗:", err)
        return
    }

    // 提取收盤價
    var closingPrices []float64
    for _, k := range binanceKlines {
        closePrice, _ := strconv.ParseFloat(k.Close, 64)
        closingPrices = append(closingPrices, closePrice)
    }
    fmt.Printf("成功獲取了 %d 根 K 線的收盤價。\n", len(closingPrices))
    fmt.Println("--------------------------------------------------")

    // 設定 RSI 週期並進行計算
    rsiPeriod := 14
    latestRSI, err := calculateRSI(closingPrices, rsiPeriod)
    if err != nil {
        fmt.Println("計算 RSI 失敗:", err)
        return
    }

    fmt.Printf("最新的 %d 週期 RSI 值是: %.2f\n", rsiPeriod, latestRSI)

    // --- 解讀 RSI 訊號 ---
    if latestRSI > 70 {
        fmt.Println("市場狀態: 處於超買區間 (Overbought)。注意回檔風險！")
    } else if latestRSI < 30 {
        fmt.Println("市場狀態: 處於超賣區間 (Oversold)。可能存在反彈機會！")
    } else {
        fmt.Println("市場狀態: 處於中性區間 (Neutral)。")
    }
}
```

在終端機中執行 `go run main.go`，你將看到基於最近 100 根 4 小時 K 線計算出的最新 RSI 值及其解讀：

```text
成功獲取了 100 根 K 線的收盤價。
--------------------------------------------------
最新的 14 週期 RSI 值是: 55.81
市場狀態: 處於中性區間 (Neutral)。
```

(注意：你看到的 RSI 數值和市場狀態會因執行時間而異)

## 本日總結與預告

今天，我們掌握了一個非常強大的動能指標 RSI，不僅理解了它「超買超賣」背後的邏輯，還親手用 Golang 實現了它的計算過程。
現在，我們的機器人不僅能看懂趨勢，還能感知市場情緒的冷暖和動能的強弱。
隨著我們學習的策略和指標越來越多，你會發現我們的 main.go 檔案開始變得臃腫和混亂。所有的程式碼都擠在一起，既不優雅，也不利於未來的擴充和維護。

明天 (第 11 天)，我們將進行一次重要的「架構升級」。 我們將學習如何像專業軟體工程師一樣，重構我們的程式碼，將其拆分成不同的模組（在 Go 中稱為 package），打造一個清晰、可擴充的交易機器人框架。
準備好從寫「腳本」晉升到建「工程」了嗎？我們明天見！