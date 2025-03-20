# 用 VSCode 開發 Playwright

## 1 . 初始化 Playwright 專案：

在 VS Code 的終端機中，使用以下指令初始化專案：

```
npm init playwright@latest
```

依照提示選擇瀏覽器和設定。

## 2 . 撰寫測試：

**在 tests 資料夾中，建立 .spec.js 或 .spec.ts 檔案**。

使用 Playwright 的 API 撰寫測試程式碼。

## 3 執行測試：

* 使用 VS Code 的 Playwright 擴充套件，在測試視窗中執行測試。

* 或在終端機中執行：

```
npx playwright test (無頭模式)
```
```
npx playwright test --headed (可視化模式)
```

## 4 . 偵錯測試：

在 VS Code 中**設定中斷點**，使用 Playwright 擴充套件進行偵錯。

**或在測試程式碼中加入 page.pause()** 指令，暫停測試，以便檢查瀏覽器狀態。

這些步驟涵蓋了 Playwright 開發的基本流程。