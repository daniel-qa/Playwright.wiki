# playwright 與 VSCODE 的整合

[#](https://www.youtube.com/watch?v=t8Z1zntWzKg)

## 1 . 安裝 playwright 的 CLI

```
dotnet tool install --global Microsoft.Playwright.CLI
```


* 再建立一個 autotest 資料夾

```
md autotest

cd autotest
```

* **建立單元測試的專案**

```
dotnet new mstest
```

* **安裝 Playwright 套件**

```
dotnet add package Microsoft.Playwright
```

* **建置專案**

```
dotnet build
```

* **安裝 Browser**

```
playwright install
```

* **playwright codegen 錄製腳本**

```
playwright codegen
```
> 範例網頁: https://td-testplan.azurewebsites.net/

* 打開 VSCODE 

```
code .
```

* 把錄製腳本放入 Test1.cs，和加入驗證所需代碼  

  [Test1.cs](https://github.com/daniel-qa/Playwright/blob/main/code/Test1.cs)

* 執行單元測試

```
dotnet test
```