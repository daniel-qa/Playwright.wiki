# dotnet test 設定中斷點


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