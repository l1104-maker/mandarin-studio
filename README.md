# 華語備課所 Mandarin Studio

## 立即試用
在電腦雙擊另附的 MandarinStudio.html，建議用 Chrome 或 Edge。按「載入示範」，選程度與時間，再按「開始備課」。獨立單檔的十項工具可離線操作，官方查詢需連網。手機檔案預覽器可能不支援 JavaScript，請用瀏覽器開啟部署網址。

## GitHub Pages
1. 解壓縮後，把包含 index.html 的這一層所有檔案放到 GitHub 儲存庫根目錄。勿只上傳 ZIP。採用不含姓名、學號的帳號與儲存庫名稱，注意 GitHub 提交紀錄與公開網址可能揭露身分。
2. 在儲存庫 Settings → Pages 選 Deploy from a branch，指定 main 和 / (root)，儲存。等候部署後，開啟 Pages 顯示的網址。
3. 從首頁進入 tool1.html 至 tool10.html。各頁共用 studio.js，在同分頁以 sessionStorage 傳遞教材。請勿直接以 file 協定測試多頁資料傳遞。也可在這一層執行 python -m http.server 8000，開啟 http://localhost:8000 。
4. 首頁與工具都不顯示姓名或學號。交作業前用無痕視窗檢查所有連結。

## Streamlit Community Cloud
1. 使用有權讀取該儲存庫的 GitHub 帳號登入 https://share.streamlit.io/ ，建立應用，選擇該儲存庫、main 分支及 streamlit_app.py。依賴列在 requirements.txt。
2. 部署成功後，將 config.js 第一行的空字串換成完整應用網址，例如 window.AI_URL = "https://your-app.streamlit.app/"; 並提交。重新整理 Pages，點頁尾「開啟 AI 進階版」。單檔體驗版不會讀取 config.js。
3. 預設免金鑰，使用者可產生並下載提示詞。若要直接生成文字及圖片，請在 Streamlit 的 Secrets 新增 OPENAI_API_KEY = "你的金鑰"。不要把金鑰寫入 GitHub、HTML 或 config.js。公開盲測建議維持免金鑰，以免陌生人使用付費額度。有金鑰時請限制應用存取並確認模型權限及費用。外部服務需另貼教材，按生成後才會送交 OpenAI。
4. 本機測試可執行 pip install -r requirements.txt 再執行 streamlit run streamlit_app.py 。

## 教學與測試
- 01、02 產生生詞或語法簡報用的完整提示詞，可貼到生成式 AI。輸入課文後請檢查斷詞及語法選擇。
- 03 用內建或自訂 emoji 製作 PNG 情境圖卡。任意詞義的 AI 插圖在 Streamlit。04 是官方查詢連結與紀錄表，未自動判級。
- 05 選取至少兩個互不重疊的詞。只挖每詞首次配對的位置，重複詞可能留下線索。先檢查 A、B 卷和教師解答，再分發前兩份。長課文會自然跨頁。
- 06 以六組規則提示可能的問題，未涵蓋所有情況。07 依程度調整挖空數與提示，實際改寫在雲端版。08 有五組語法，09 有五組形近字，10 有三個角色任務。這些工具可單獨操作，依題庫或個別輸入出題。程度為備課設定，未經官方認證。
- 輸出可複製、下載 TXT 或列印成 PDF。變更課文時會重設工具欄位，切換前請先保存成品。

## 三分鐘展示建議
第 1 分鐘載入市場故事，從同一篇課文產生兩張互補工作單，請現場兩人交換訊息。
第 2 分鐘以「我昨天沒去了學校」說明語病診療室怎麼從學生原句設計補救練習，再改用「我昨天有去學校了」討論口語語境。
第 3 分鐘比較 A1 和 B2 的閱讀提示，再展示市場任務卡。讓同學用 90 元買兩種水果，回答總價與找零，說明教師如何從對話觀察學習成果。
