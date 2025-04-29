# Playwright + VSCode + C Sharp 組合方案

* STEP

1 . 基礎的 VSCode MSTest

2 . 再加上 playwright 套件

3 . 運行 playwright MSTest

4 . GAI 轉換 Robot Framework 代碼 => C# 代碼

5 . 測試 C# Playwright 的 MSTest 

6 .查看 Test Report

***

```
dotnet test
```
```
# 除錯(可下中斷點)
dotnet test --no-build --filter Name~Test_GoogleSearch

# 放在程式裡的中斷點
System.Diagnostics.Debugger.Launch();
```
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


* [P.V.C 組合方案的優點](https://github.com/daniel-qa/Playwright/wiki/P.V.C-%E7%B5%84%E5%90%88%E6%96%B9%E6%A1%88%E7%9A%84%E5%84%AA%E9%BB%9E)

* Debug

```
用 dotnet test 純執行報告產出： 適合 CI/CD，但不能中斷。
```
如果你在 VS Code 裡用 dotnet test 但想中斷，就可以這樣搭配：

```
dotnet test --no-build --filter Name~Test_GoogleSearch
```
並在測試裡加上：

```
System.Diagnostics.Debugger.Launch();
```
然後手動選擇「Visual Studio 附加」，你就能像高手一樣中斷執行了


* [P.V.C 的 launch.json 檔](https://github.com/daniel-qa/Playwright/wiki/P.V.C-%E7%9A%84-launch.json-%E6%AA%94)