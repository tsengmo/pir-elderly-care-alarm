# 無線通訊專題實驗 Week14：PIR 獨居老人警報系統

- 課程：無線通訊專題實驗，week14 homework
- 姓名：曾世樺，學號：s26637101
- 線上展示：https://tsengmo.github.io/week14-pir-elderly-alarm/

## 檔案

- `index.html`：互動展示儀表板＋實作報告（四區 PIR 模擬、無活動警報、MQTT 訊息、LINE 推播模擬、30 項功能清單與實作狀態）
- `firmware-main.cpp`：ESP32 韌體原始碼（Wi-Fi 帳密為預留位置，使用前須填入實際帳密）

## 系統

- 主控：ESP32 DevKit V1；感測器：HC-SR501 PIR（GPIO 27）；蜂鳴器：GPIO 26
- 電源監測：18650 電池經 100k:100k 分壓接入 GPIO 34（ADC1）
- 通訊：MQTT broker.emqx.io，topic `t12/elderly_care/room01`，每 2 秒上傳狀態
- 儀表板：GitHub Pages 即時儀表板
- 實測：2026-12-11 端對端驗證，儀表板顯示「活動正常」、idle 0s、電池 70%（3.93V）

## 實作專案

https://github.com/tsengmo/t12-community-elderly-non-video-activity-sensing
