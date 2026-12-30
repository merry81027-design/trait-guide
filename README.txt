Life Pitch Deck V20

內容
- index.html：網站完整程式碼

更新方式
1. 將 index.html 放到原本 GitHub Repository 的根目錄。
2. 取代舊版 index.html。
3. Commit changes。
4. Vercel 會依原本的 GitHub 連線自動重新部署。

本版修正
- 修正第一張封面在手機版被壓成窄直欄的 CSS Grid 欄位設定。
- 修正圖片產生失敗時，預覽層空白且錯誤訊息被成功訊息覆蓋的問題。
- 圖片轉檔失敗時顯示完整網頁版成果卡作為備援，並提供重新產生按鈕。
- 保留原本學生在瀏覽器的 localStorage 資料鍵，不主動清除既有填答。

備註
- PNG 下載依賴 html2canvas，程式會依序嘗試 jsDelivr、cdnjs、unpkg 三個 CDN。
- 若學生所在網路無法載入圖片工具，仍可在預覽視窗查看網頁版卡片，並可使用網站原有的 PDF 輸出功能保存成果；此時無法長按網頁版 HTML 預覽作為 PNG 儲存，請使用重試、下載 PNG 或 PDF 備援。
- 建議部署後在實際使用的 iOS / Android 瀏覽器各測試一次 PNG 產生與長按儲存。
