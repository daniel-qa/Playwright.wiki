* Playwright_說明

* 與 robot framework 比較

| 工具              | 技術底層          | 特性                        | 最適合的場景                  |
|----------------|---------------|--------------------------|--------------------------|
| Playwright    | Node.js / C# / Python | 針對 Web 瀏覽器的 E2E 測試 | 現代 Web App (SPA、Vue、React) |
| Robot Framework | Python       | 可測試 Web、API、資料庫、桌面應用 | 企業流程、自動化驗證、UI & API 測試 |


* Playwright 其實是一個支援多瀏覽器的自動化測試框架，類似 Selenium 但更現代，速度更快。

當你執行：

```
playwright install
```

👉 Playwright 會幫你安裝這些瀏覽器：

| 瀏覽器        | 版本    | 作用            |
|-------------|-------|---------------|
| Chromium    | Chrome | Google 瀏覽器  |
| Firefox     | 最新版 | Mozilla Firefox |
| WebKit      | Safari | Apple 瀏覽器   |
| Microsoft Edge | 可選   | 微軟瀏覽器    |


* Create an agent

Then you can use the agent as follows:


**agent.py**

```
from langchain_openai import ChatOpenAI
from browser_use import Agent
from dotenv import load_dotenv

# 載入 .env 檔案中的環境變數，例如 OpenAI API Key。
load_dotenv()

import asyncio

# 建立 LLM (大語言模型)
llm = ChatOpenAI(model="gpt-4o")

async def main():
    agent = Agent(
        task="Compare the price of gpt-4o and DeepSeek-V3",
        llm=llm,
    )
    result = await agent.run()
    print(result)

asyncio.run(main())
```

* **設定您的 LLM API 金鑰**

**ChatOpenAI 和其他 Langchain 聊天模型需要 API 金鑰**。您應該將這些儲存在您的.env文件中。

例如，對於 OpenAI 和 Anthropic，您可以在.env檔案中設定 API 金鑰，例如：


.env

```
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
```
對於其他 LLM 模型，您可以參考[Langchain 文件](https://python.langchain.com/docs/integrations/chat/)來了解如何使用其特定的 API 金鑰進行設定。

