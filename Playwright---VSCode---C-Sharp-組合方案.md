# Playwright + VSCode + C Sharp 組合方案

* STEP

1 . 基礎的 VSCode MSTest

2 . 再加上 playwright 套件

3 . 運行 playwright MSTest

4 . GAI 轉換 Robot Framework 代碼 => C# 代碼

5 . 測試 C# Playwright 的 MSTest 

6 .查看 Test Report

***

## STEP 1 .基礎的 VSCode MSTest

查看 目前安裝 .NET SDK 版本

```
dotnet --list-sdks
```

打開 VSCode 終端機，輸入以下指令建立測試專案：

```
dotnet new mstest -n PlaywrightTestDemo

cd PlaywrightTestDemo
```
這會產生以下結構：

```
PlaywrightTestDemo/
├── PlaywrightTestDemo.csproj
├── UnitTest1.cs
```

* 編譯與執行 MSTest 測試

試著先跑一下 MSTest：

```
dotnet test
```

你會看到類似：

```
Passed!  - Failed: 0, Passed: 1, Skipped: 0
```

## STEP 2：加入 Playwright 套件到 MSTest 專案（C#）

* 1 . 安裝 Playwright for .NET 套件

在你的專案資料夾（PlaywrightTestDemo）中，執行以下指令：

```
dotnet add package Microsoft.Playwright
```

成功後會在 .csproj 裡看到：

```
<PackageReference Include="Microsoft.Playwright" Version="X.X.X" />
```

其實應該會有這些

```
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.12.0" />
    <PackageReference Include="Microsoft.Playwright" Version="1.51.0" />
    <PackageReference Include="MSTest" Version="3.6.4" />
  </ItemGroup>
```

* 2 . 初始化 Playwright

Playwright 有一個初始化動作（會下載瀏覽器引擎），執行一次即可：

```
playwright install
```
如果你是在 Windows 且 playwright 指令無法執行，可以加上前綴：

```
npx playwright install
```

* 3 . 建立簡單的 Playwright 測試

打開 **UnitTest1.cs**，改成下面這段：

```
using Microsoft.Playwright;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Threading.Tasks;

namespace PlaywrightTestDemo
{
    [TestClass]
    public class UnitTest1
    {
        [TestMethod]
        public async Task Test_GoogleSearch()
        {
            using var playwright = await Playwright.CreateAsync();
            var browser = await playwright.Chromium.LaunchAsync(new BrowserTypeLaunchOptions { Headless = true });
            var page = await browser.NewPageAsync();
            await page.GotoAsync("https://www.google.com");
            await page.FillAsync("input[name='q']", "Playwright C#");
            await page.PressAsync("input[name='q']", "Enter");
            await page.WaitForTimeoutAsync(2000); // 簡單等待 2 秒
            await browser.CloseAsync();
        }
    }
}
```
***

C#： 強型別的特性使得 C# 程式碼更易於理解和維護，編譯時的類型檢查可以減少很多潛在的錯誤。這對於需要長期穩定運行的 Jenkins 監控系統來說是一個重要的優勢。

考慮到 Jenkins 通常用於自動化和長期監控，C# 在穩定性和可維護性方面可能更具優勢，這得益於其強型別的特性。如果你的團隊熟悉 .NET 生態系統，並且你的應用程式也有 .NET 的背景，那麼 C# 會是一個穩健的選擇。