# playwright 與 Jenkins 的結合


 Jenkins 每日測試流程（Daily Test）
這些才是每天會跑的指令，建議你寫在 Jenkinsfile 裡（或 Shell script），用乾淨語法執行 Playwright 測試。

💻 Daily 測試要跑的指令

```
# 確保進入到你的專案資料夾
cd /path/to/your/project

# 1. 確保 node_modules 是乾淨的（如果你沒有開 caching 機制）
# npm ci     ← 可選，已經安裝過就不用每次跑

# 2. 執行 Playwright 測試（可加參數）
npx playwright test --project=chromium --reporter=html
```
你也可以加上產出報告：

```
# 產出報告，預設會存在 playwright-report/
npx playwright show-report
```

🧪 Daily 測試範例腳本（tests/example.spec.ts）
```
// tests/example.spec.ts
import { test, expect } from '@playwright/test'

test('首頁可以正常載入', async ({ page }) => {
  await page.goto('https://your-website.com')
  await expect(page).toHaveTitle(/Your Website/)
})

test('登入流程可以正常進行', async ({ page }) => {
  await page.goto('https://your-website.com/login')

  await page.fill('#username', 'testuser')
  await page.fill('#password', '123456')
  await page.click('button[type="submit"]')

  await expect(page).toHaveURL(/dashboard/)
})
```

🗂️ Jenkins Pipeline 簡版（Jenkinsfile）

```
pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps {
        git 'https://your-git-repo.git'
      }
    }

    stage('Run Tests') {
      steps {
        sh '''
          cd your-project
          npx playwright test --project=chromium --reporter=html
        '''
      }
    }

    stage('Publish Report') {
      steps {
        publishHTML(target: [
          reportDir: 'your-project/playwright-report',
          reportFiles: 'index.html',
          reportName: 'Playwright Test Report'
        ])
      }
    }
  }
}
```