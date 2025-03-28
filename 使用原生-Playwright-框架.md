# 使用原生 Playwright 框架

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