Life Pitch Deck V19

本版修正：
1. 六張成果卡的 PNG 改採 html2canvas foreignObjectRendering 優先擷取，盡量由瀏覽器原生排版繪製，降低旋轉文字與版面差異。若瀏覽器不支援，會自動退回標準擷取方式。
2. 預覽圖與下載圖共用同一個 PNG Blob，避免兩條輸出路徑產生不同版面。
3. 第一張封面移除左側 01、2027 與垂直裝飾文字，避免邊緣裁切及垂直文字擷取問題。
4. PNG 輸出固定為 1080 × 1920 px。

部署：以本專案 index.html 取代 GitHub Repository 根目錄中的 index.html，Commit 後由 Vercel 自動部署。

注意：圖片產生仍需載入 html2canvas CDN；學生作答資料仍保存在本機瀏覽器。
