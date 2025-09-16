# GitCode File Icons 安裝指南

## 概述

GitCode File Icons 是一個瀏覽器擴展，為 GitCode、GitHub、GitLab、Gitea 和 Gogs 平台上的文件提供不同類型的圖標。

## 安裝步驟

### 1. 下載擴展文件

確保您已經構建了項目：
```bash
npm install
npm run build
```

構建完成後，`build` 目錄將包含所有必要的擴展文件。

### 2. 在 Chrome 中安裝

1. 打開 Chrome 瀏覽器
2. 在地址欄輸入 `chrome://extensions/` 並回車
3. 開啟右上角的「開發者模式」
4. 點擊「載入未封裝項目」
5. 選擇項目的 `build` 目錄
6. 點擊「選擇資料夾」

### 3. 在 Firefox 中安裝

1. 打開 Firefox 瀏覽器
2. 在地址欄輸入 `about:debugging` 並回車
3. 點擊「此 Firefox」
4. 點擊「載入臨時附加元件」
5. 選擇 `build` 目錄中的 `manifest.json` 文件

### 4. 在 Edge 中安裝

1. 打開 Edge 瀏覽器
2. 在地址欄輸入 `edge://extensions/` 並回車
3. 開啟左下角的「開發人員模式」
4. 點擊「載入未封裝項目」
5. 選擇項目的 `build` 目錄

## 使用方法

### 基本功能

安裝完成後，擴展會自動在以下網站上工作：
- GitCode (gitcode.com)
- GitHub (github.com)
- GitLab (gitlab.com)
- Gitea (*.gitea.io)
- Gogs (*.gogs.io)

### 自定義設置

1. 右鍵點擊瀏覽器工具欄中的擴展圖標
2. 選擇相應的選項：
   - **更改圖標顏色**：在彩色和單色圖標之間切換
   - **切換暗色模式**：在暗色主題下讓圖標更亮更易讀

### 在自定義域名上啟用

如果您有自託管的 Git 站點：
1. 導航到您的自託管 Git 站點
2. 右鍵點擊瀏覽器欄中的擴展圖標
3. 點擊「在此域名上啟用 GitCode 和 GitLab 文件圖標」

## 支持的平台

- ✅ GitCode (gitcode.com)
- ✅ GitHub (github.com)
- ✅ GitLab (gitlab.com)
- ✅ Gitea (*.gitea.io)
- ✅ Gogs (*.gogs.io)

## 故障排除

### 擴展無法正常工作

1. 確保您訪問的是支持的網站
2. 檢查擴展是否已啟用
3. 嘗試重新載入頁面
4. 檢查瀏覽器控制台是否有錯誤信息

### 圖標不顯示

1. 確保頁面已完全載入
2. 檢查網絡連接是否正常（需要載入字體文件）
3. 嘗試刷新頁面

## 開發信息

- 基於 [github-file-icons](https://github.com/homerchen19/github-file-icons) 開發
- 靈感來源於 [file-icons/atom](https://github.com/file-icons/atom)
- 使用 MIT 許可證

## 更新日誌

### v1.0.0
- 初始版本
- 支持 GitCode 平台
- 支持 GitHub、GitLab、Gitea 和 Gogs
- 支持彩色/單色圖標切換
- 支持暗色模式
