### 1 在 VSCode 中設置 Playwright 項目

* 打開 VSCode

* 啟動 VSCode，點擊左上角「File」 -> 「Open Folder」，選擇一個空文件夾（比如 playwright-test），或者新建一個。

* 初始化 Node.js 項目

點擊 VSCode 左側的「Terminal」圖標（或按 `Ctrl + ``），打開內置終端。

在終端輸入：
```
npm init -y
```
**這會生成一個基本的 package.json 文件。**


### 2 安裝 Playwright

在終端輸入：

```
npm install playwright
```
安裝完成後，你會看到 **node_modules** 文件夾和**更新後的 package.json。**

```
這個指令，會將 Playwright 核心函式庫安裝到你專案的 node_modules 目錄中。
它還會更新你的 package.json 檔案，將 Playwright 加入依賴項。這確保了任何複製你專案的人都可以輕鬆安裝相同的依賴項。
```


### 3 編寫 Playwright 腳本

* 創建腳本文件

在 VSCode 中，右鍵文件夾，選擇「New File」，命名為 test.js。

輸入簡單測試代碼

在 **test.js** 中輸入以下內容：

```
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.launch({ headless: false }); // 顯示瀏覽器窗口
  const page = await browser.newPage();

  await page.goto('https://www.example.com');
  await page.screenshot({ path: 'screenshot.png' });

  await browser.close();
})();
```
```
// 使用 Chromium 啟動一個瀏覽器實例，並且顯示瀏覽器視窗（headless: false）。
const browser = await chromium.launch({ headless: false });

// 在啟動的瀏覽器實例中建立一個新的頁面（tab）。
const page = await browser.newPage();

// 在新建立的頁面中導航到指定的網址（https://www.example.com）。
await page.goto('https://www.example.com');

// 對當前頁面進行截圖，並將截圖儲存為名為 "screenshot.png" 的檔案。
await page.screenshot({ path: 'screenshot.png' });

// 關閉啟動的瀏覽器實例。
await browser.close();
```


### 4 在 VSCode 中運行代碼

* **1 使用終端運行**

在 VSCode 的終端中輸入：

```
node test.js
```
**運行後，你會看到 Chromium 瀏覽器打開，訪問 example.com，並在項目文件夾中生成 screenshot.png。**


* **2 設置快捷運行（可選）**

點擊 VSCode 頂部的「**Run」 -> 「Add Configuration**」，**選擇 Node.js**，這會**生成一個 launch.json 文件**。

**修改 launch.json 如下：**

```
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Run Playwright",
      "program": "${workspaceFolder}/test.js"
    }
  ]
}
```
**保存後，按 F5 或點擊「Run」按鈕即可直接運行 test.js。**
