# P.V.C 的 launch.json 檔


* **.vscode/launch.json**

```
{
  "version": "0.2.0",
  "configurations": [
    {
      // 任意顯示名稱，你要跑哪個測試就改 filter
      "name": "Debug MSTest: Test_教師登入",
      "type": "coreclr",
      "request": "launch",

      // 指向 dotnet 可執行檔
      "program": "dotnet",

      // 透過 args 傳入 dotnet test 命令
      "args": [
        "test",
        // 如果你只想跑 Test_教師登入，就用這行：
        "--filter", "Name~Test_教師登入",
        // 如果你要跑所有測試，就拿掉 --filter 這兩個元素
      ],

      // 工作目錄設成解決方案根
      "cwd": "${workspaceFolder}",

      // 避免一開始就停在入口
      "stopAtEntry": false,

      // 內建 Terminal 顯示輸出
      "console": "internalConsole",

      // 讓 VS Code 自動 rebuild（可省略）
      "preLaunchTask": "build"
    }
  ]
}
```