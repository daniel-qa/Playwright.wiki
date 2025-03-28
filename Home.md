# Playwright

> 考慮簡單，易用，一致性，皆以 VSCODE C# 代碼為主

[ 暗黑執行緒 - Playwright for .NET 筆記](https://blog.darkthread.net/blog/playwright-notes/)

[官網: playwright.tw](https://playwright.tw)

手動模式

測試框架

VSCODE 開發

結合 OpenAI


***

## [錄製](https://github.com/daniel-qa/Playwright/wiki/%E9%8C%84%E8%A3%BD)

***



[#](https://azure.microsoft.com/zh-tw/products/playwright-testing)

* [playwright 的測試框架](https://github.com/daniel-qa/Playwright/wiki/playwright-%E7%9A%84%E6%B8%AC%E8%A9%A6%E6%A1%86%E6%9E%B6)

* **新增 palywright 專案**

```
npm init playwright
```
```
npx playwright test    // 會執行 test 資料夾下的程式,  --headed
```

* **執行指令**
```
node test.js
```

* **執行 test suit**

```
npx playwright test login.test.js
```

* **錄製指令**

```
npx playwright codegen <URL>
```
替換 <URL> 為想訪問的網頁。例如， Google

```
npx playwright codegen https://www.google.com
```

## **用 VSCODE 開發 Playwright**

* [在 VSCode 中設置 Playwright 項目](https://github.com/daniel-qa/Playwright/wiki/%E5%9C%A8-VSCode-%E4%B8%AD%E8%A8%AD%E7%BD%AE-Playwright-%E9%A0%85%E7%9B%AE)

* [用 VSCode 開發 Playwright](https://github.com/daniel-qa/Playwright/wiki/%E7%94%A8-VSCode-%E9%96%8B%E7%99%BC-Playwright)

***

* [playwright 說明](https://github.com/daniel-qa/Playwright/wiki/Playwright_%E8%AA%AA%E6%98%8E)


