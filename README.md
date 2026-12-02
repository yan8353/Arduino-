# Arduino 電子實作與程式控制作品集

本作品集整理 Arduino Uno 電子電路與程式控制實作，透過 Tinkercad Circuits 進行電路設計及模擬，涵蓋 LED 控制、輸入輸出應用、七段顯示器、矩陣鍵盤及 RGB LED 動態燈效等實驗。

## 開發與模擬環境

| 項目 | 使用工具 |
|---|---|
| 開發板 | Arduino Uno |
| 程式語言 | C++ |
| 模擬平台 | Tinkercad Circuits |


## 作品列表

### 1. LED 控制與燈光效果

| 作品名稱 | 功能說明 | 模擬連結 |
|---|---|---|
| 紅綠燈號誌 | 模擬交通號誌燈號切換與控制。 | [Tinkercad](https://www.tinkercad.com/things/3wxjgx5EM3F-?sharecode=RNicrmXHClhhAKjM3FLM29UIicyihgg-N12r0w53TxA) |
| Arduino 雙 LED 交替閃爍控制 | 控制兩顆 LED 交替亮滅，實現定時切換效果。 | [Tinkercad](https://www.tinkercad.com/things/jzI26SAEIY0-arduino-led-) |
| LED 跑馬燈 | 利用循序控制方式，使多顆 LED 依照指定順序點亮。 | [Tinkercad](https://www.tinkercad.com/things/1TphX8dzAFN-led-?sharecode=dYrSGWKfrkde82wRbUm-tLGQcdbsOjL6wg8Qb0nC4yg) |
| Arduino 可變電阻調速八顆 LED 往返流水燈 | 透過開關控制啟停，並利用可變電阻調整八顆 LED 往返移動的速度。 | [Tinkercad](https://www.tinkercad.com/things/kD6Mo6Rio9C-arduino-led-) |
| Arduino NeoPixel 11 顆 RGB LED 循序點亮控制 | 使用 NeoPixel 函式庫控制 11 顆 RGB LED，依序點亮粉紅色燈珠，呈現循序累積效果。 | [Tinkercad](https://www.tinkercad.com/things/hsf9LLKljZS-magnificent-albar) |
| Arduino NeoPixel 15 顆 RGB LED 循環點亮控制 | 控制 15 顆 RGB LED，利用索引與循環運算，使多組燈珠同步移動，呈現環狀追逐燈效。 | [Tinkercad](https://www.tinkercad.com/things/bdqqH6HpzJ9-copy-of-magnificent-albar) |

### 2. 數位輸入與輸出控制

| 作品名稱 | 功能說明 | 模擬連結 |
|---|---|---|
| Arduino 八組開關與 LED 對應控制 | 讀取八組開關狀態，分別控制對應 LED 的亮滅。 | [Tinkercad](https://www.tinkercad.com/things/f2fIiHovD1c) |
| Arduino 類比／數位輸入切換與四位數顯示控制 | 整合類比與數位輸入，透過模式切換及資料轉換，將輸入數值顯示於四位數七段顯示器。 | [Tinkercad](https://www.tinkercad.com/things/2it4JWUdC5h-arduino-?sharecode=kbhlsxwNo6pyob9InLH-4qYFepuOljtkcTS0ExE45fM) |
| Arduino 類比／數位輸入切換與七段顯示器控制 | 整合不同輸入來源與顯示模式，透過 Shift Register 傳輸資料至四位數七段顯示器。 | [Tinkercad](https://www.tinkercad.com/things/2DvAabcbXW3-) |

### 3. 七段顯示器與資料處理

| 作品名稱 | 功能說明 | 模擬連結 |
|---|---|---|
| 顯示末 4 碼學號 | 使用七段顯示器呈現指定的四位數學號。 | [Tinkercad](https://www.tinkercad.com/things/0U2tdK0fB8m-4?sharecode=0jqpotfHemkKUyevga1MacuqYh3CX_EX9GwvqhIkwdc) |
| Arduino 4×4 矩陣鍵盤四則運算計算機 | 整合矩陣鍵盤與四位數七段顯示器，支援加、減、乘、除運算，並透過 74HC595 移位暫存器傳輸顯示資料。 | [Tinkercad](https://www.tinkercad.com/things/dAzuy3ukfcW-arduino-44-) |
| Arduino 可變電阻數值控制與四位數顯示暨 LED 指示 | 讀取可變電阻數值並映射至 0～9999，透過七段顯示器呈現，同時依數值區間控制 LED 指示狀態。 | [Tinkercad](https://www.tinkercad.com/things/2ZIgGkB90CM-) |

## 學習重點

- GPIO 數位輸入與輸出控制
- 類比訊號讀取與類比數位轉換（ADC）
- LED 循序控制與動態燈效設計
- RGB LED 色彩控制與 NeoPixel 應用
- 七段顯示器段碼編碼與多工顯示
- Shift Register 移位暫存器應用
- 矩陣鍵盤掃描與按鍵輸入
- 陣列、迴圈與條件判斷
- 數值轉換與基本運算邏輯

## 使用技術

- Arduino 程式開發
- C++ 程式邏輯與流程控制
- 電子電路設計與模擬
- 數位訊號與類比訊號處理
- 輸入輸出裝置整合
- 顯示器控制與資料傳輸
