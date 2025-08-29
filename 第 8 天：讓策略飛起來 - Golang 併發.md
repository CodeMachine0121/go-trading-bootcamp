# 第 8 天：讓策略飛起來 - Golang 併發

上週，我們從零開始，成功地打造了一個能基於 **均線交叉策略**、在幣安測試網上自動執行模擬交易的機器人。

這是一個了不起的成就，但我們的機器人目前還存在一個巨大的瓶頸：它是一個「單線程」的思考者，一次只能做一件事，分析一個交易對。
加密貨幣市場是 7x24 小時不間斷的，數千種資產同時波動。一個專業的交易機器人必須能夠眼觀六路，耳聽八方。今天，我們將學習 Golang 的特性、也是它在高效能伺服器領域廣受青睞的核心原因——併發 (Concurrency)。

我們將使用 **Goroutines** 和 **Channels**，讓我們的機器人從一個只能走直線的士兵，進化成一個可以同時指揮多路大軍的將軍。

## 第一部分：交易策略 Domain Knowledge

為何交易機器人極度需要併發？
想像一下，一個人類交易員在他的工作站上通常會做什麼？他可能會同時打開好幾個螢幕：

- 螢幕一：顯示比特幣的 K 線圖。
- 螢幕二：顯示以太坊的市場深度。
- 螢幕三：滾動播放著最新的財經新聞。
- 螢幕四：掛著不同資產的下單介面。

他需要同時接收和處理來自不同來源的資訊，我們的交易機器人也一樣。併發能力允許我們的程式同時處理多個獨立的任務，例如：

- **同時監控多個交易對**： 不再局限於 BTCUSDT，我們可以同時分析 ETHUSDT, BNBUSDT, SOLUSDT 等，哪個交易對出現訊號就交易哪個。
- **資料獲取與策略計算分離**： 一個任務專門負責從交易所接收即時資料流，另一個任務則在資料到達時立即進行計算，互不干擾，極大提升反應速度。
- **執行與監控並行**： 在等待一個限價單成交的同時，程式可以繼續分析市場，尋找下一個交易機會。

### Golang 的併發模型：Goroutines 與 Channels

#### Goroutines

可以把它想像成一個極其輕量的「執行緒」。傳統的作業系統執行緒（Thread）是比較「重」的資源，創建和銷毀都有較大的開銷，而 Goroutine 由 Go 的運行時（runtime）自己管理，創建和銷毀的成本極低。你可以在一個程式中輕鬆開啟成千上萬個 Goroutine。

啟動一個 Goroutine 非常簡單，只需要在函式呼叫前加上一個 `go` 關鍵字即可。例如 `go myFunction()` 就會讓 myFunction 在一個新的 Goroutine 中非同步執行，而不會阻塞主程式的流程。

#### Channels

如果說 Goroutine 是獨立工作的員工，那麼 Channel 就是他們之間溝通和傳遞貨物的安全通道或傳送帶。

在併發程式設計中，最大的挑戰之一就是多個 Goroutine 同時讀寫同一個變數（共享記憶體）時可能造成的資料混亂，即 **「競爭條件 (Race Condition)」**。

Go 語言提倡一種哲學：
> "不要通過共享記憶體來通信，而要通過通信來共享記憶體。"

Channel 就是這個哲學的具體實現，它允許一個 Goroutine 安全地將資料發送給另一個 Goroutine，而無需使用複雜的鎖機制。

## 第二部分：Coding 實作

今天的目標非常清晰：編寫一個程式，使用 Goroutines 同時獲取三個不同交易對的最新價格，並通過一個 Channel 將結果匯總到主程式中進行列印。

請用以下完整程式碼替換你的 main.go 檔案。

```golang
package main

import (
    "context"
    "fmt"
    "sync"
    "time"

    "github.com/adshao/go-binance/v2"
)

// fetchPrice 函式會在一個 Goroutine 中執行
// 它獲取指定交易對的價格，並將格式化後的結果發送到 channel 中
func fetchPrice(pair string, client *binance.Client, ch chan<- string, wg *sync.WaitGroup) {
    // defer 語句確保在函式結束時，一定會呼叫 wg.Done()
    // 這就像是告訴 WaitGroup：「嘿，我這個任務完成了！」
    defer wg.Done()

    // 使用幣安 SDK 的 TickerPriceService 來獲取最新價格
    prices, err := client.NewListPricesService().Symbol(pair).Do(context.Background())
    if err != nil {
        // 如果出錯，也將錯誤訊息發送到 channel，以便主程式知道
        result := fmt.Sprintf("獲取 %s 價格失敗: %v", pair, err)
        ch <- result
        return
    }

    // 確保我們真的獲取到了一個價格
    if len(prices) > 0 {
        price := prices[0]
        result := fmt.Sprintf("交易對: %s, 最新價格: %s", price.Symbol, price.Price)
        ch <- result // 將結果字符串發送到 channel
    }
}

func main() {
    // 要監控的交易對列表
    pairs := []string{"BTCUSDT", "ETHUSDT", "BNBUSDT", "SOLUSDT"}

    // 初始化一個不需要金鑰的幣安客戶端，用於獲取公開資料
    client := binance.NewClient("", "")

    // 創建一個 string 型別的 channel。Goroutines 會通過它將結果傳回
    priceChannel := make(chan string)

    // WaitGroup 用於等待所有 Goroutines 都執行完畢
    var wg sync.WaitGroup

    fmt.Println("開始並發獲取多個交易對的價格...")
    startTime := time.Now()

    // --- 併發執行 ---
    for _, pair := range pairs {
        wg.Add(1) // 每啟動一個 Goroutine，計數器就 +1
        // 使用 go 關鍵字啟動一個新的 Goroutine
        go fetchPrice(pair, client, priceChannel, &wg)
    }

    // --- 結果匯總 ---
    // 另外啟動一個 Goroutine，專門用來等待所有任務完成後關閉 channel
    go func() {
        wg.Wait() // 阻塞，直到 WaitGroup 計數器歸零
        close(priceChannel)
    }()

    // 使用 for...range 遍歷 channel，接收所有 Goroutine 發回的結果
    // 當 channel 被關閉後，這個迴圈會自動結束
    for result := range priceChannel {
        fmt.Println(result)
    }

    duration := time.Since(startTime)
    fmt.Printf("\n所有價格獲取完畢！總耗時: %s\n", duration)
}
```

### 程式碼解析

- `pairs := []string{...}`: 我們定義了一個想要同時監控的交易對列表。
- `priceChannel := make(chan string)`: 我們創建了一個list of 通道，這個通道只能傳輸 string 型別的資料。
- `var wg sync.WaitGroup`: 我們引入了一個新的工具 `sync.WaitGroup`，它像一個計數器，我們用它來確保主程式會等待所有背景執行的 Goroutine 都完成任務後再結束。
- `wg.Add(1)`: 在 for 迴圈中，每當我們要啟動一個新的 Goroutine 時，就讓計數器加 1。
- `go fetchPrice(...)`: 這是魔法發生的地方，go 關鍵字讓 `fetchPrice` 函式在一個新的 Goroutine 中立刻開始執行，而 for 迴圈會立即繼續下一次迭代，去啟動下一個 Goroutine，實現了真正的併發。
- `defer wg.Done()`: 在 fetchPrice 函式中，defer 確保無論函式是正常結束還是出錯返回，`wg.Done()` 都會被執行，讓計數器減 1。
- `ch <- result`: Goroutine 將獲取到的價格結果（一個字串）發送到 priceChannel 通道中。
- `go func() { wg.Wait(); close(priceChannel) }()`: 我們啟動了一個「監工」Goroutine，它的唯一任務就是等待 `(wg.Wait())` 直到所有任務都完成（計數器歸零），然後安全地關閉 (close) channel。關閉 channel 是一個非常重要的信號，它告訴接收方：「不會再有新的資料發過來了」。
- `for result := range priceChannel`: 主程式在這裡等待接收結果。for...range 會自動地從 channel 中取出資料，直到 channel 被關閉，迴圈才會結束。這是一種非常優雅的匯總併發結果的方式。
運行程式：

在終端機中執行 `go run main.go`，你將看到多個交易對的價格幾乎是同時被印出來，順序可能每次都不同，因為哪個 API 請求先返回是不確定的。

```text
開始並發獲取多個交易對的價格...
交易對: ETHUSDT, 最新價格: 3850.12000000
交易對: BNBUSDT, 最新價格: 610.50000000
交易對: BTCUSDT, 最新價格: 69180.90000000
交易對: SOLUSDT, 最新價格: 165.45000000
所有價格獲取完畢！總耗時: 250.154208ms
```

你會發現，總耗時約等於所有請求中最慢的那一個的時間，而不是所有時間的總和，這就是併發的威力！

## 本日總結與預告
今天，我們掌握了 Go 語言最核心、最強大的特性——併發，學會了使用 `go` 關鍵字來啟動 Goroutines 以執行背景任務，並使用 Channels 來安全地在它們之間傳遞資料。你的交易機器人現在已經具備了同時處理多個任務的底層能力。
然而，目前我們的資料獲取方式仍然是「拉取式」的（我們主動去向幣安要資料）。這種方式會有延遲，且頻繁請求會受到 API 的頻率限制。要做到真正的低延遲，我們需要讓交易所「推送」資料給我們。

明天 (第 9 天)，我們將學習一種更高級的資料通訊技術——WebSocket。 我們將建立一條從幣安到我們程式的持久化連接，讓市場行情在發生的瞬間就被推送到我們的機器人手中，為實現更高頻的交易策略打下基礎！
準備好接收源源不斷的即時資料流了嗎？我們明天見！