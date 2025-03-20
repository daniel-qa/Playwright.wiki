# playwright 的測試框架


| **特點**         | **node test.js**                           | **npx playwright test**                               |
|------------------|-------------------------------------------|------------------------------------------------------|
| **用途**         | 執行單一檔案的腳本                        | 執行基於 Playwright 測試框架的完整測試套件           |
| **測試架構支持** | 無（需自行處理瀏覽器啟動等）               | 有（內建測試工具，如 `test()` 和 `expect()`）         |
| **執行範圍**     | 單檔案                                    | 自動發現並執行多個測試檔案                           |
| **額外功能**     | 無（僅執行代碼本身）                       | 提供報告生成、平行測試、測試分組等功能               |


您使用 @playwright/test 撰寫測試時，Playwright 的測試框架會自動將此測試視為 test suite 的一部分。您提供的代碼片段是一個單獨的測試案例 (test)，它會作為測試套件的一部分執行。

以下是 Playwright 測試框架的運作方式：

**1 自動發現測試檔案： Playwright 會自動搜索測試目錄（例如 tests/ 或 specs/），並執行所有帶有 .test.js 或 .spec.js 擴展名的檔案。**

**2 執行測試**： 您的代碼中每個 test() 函數都被 Playwright 測試框架視為一個單獨的測試案例。如果有多個測試檔案或測試案例，它們會構成一個測試套件（test suite）。

**3 指令**： 

**如果執行單個測試檔案**，命令如下：

```
npx playwright test path/to/your-test-file.test.js
```

如果您**執行所有測試套件：**

```
npx playwright test
```

**4 報告**： Playwright 會在終端中輸出測試結果，並提供內建測試報告工具。

如果需要對套件內測試案例進行更多組織，您可以使用 describe() 來分組測試案例，例如：

```
import { test, expect } from '@playwright/test';

test.describe('使用者登入測試', () => {
    test('教師身份登入', async ({ page }) => {
        await page.goto('https://ies5-rc.teammodel.net/login');
        // 其餘測試內容...
    });

    test('錯誤登入測試', async ({ page }) => {
        // 測試其他登入場景...
    });
});
```
這樣測試框架會將所有相關的測試案例歸類為同一組，方便您管理和執行。