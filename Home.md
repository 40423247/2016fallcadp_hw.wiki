
2016FallCADP 課程倉儲: https://github.com/mdecourse/2016fallcadp

2016FallCADP 上課筆記: https://github.com/mdecourse/2016fallcadp/wiki

2016Fall 電腦輔助設計實習的課程, 其分組評分規劃的內容與計算機程式 相同, 每一個修課學員都必須擁有一個 github 帳號, 而且在其帳號下建立個人的課程作業倉儲 2016fallcadp_hw, 並且自選組員 6 人一組, 最後不足 4 人之組員則可依學號序, 從第1組每組一員依序納入分組.

一旦組長與組序確定後, 各組組長必須在其 github 帳號下, 建立自己的 2016fallcadp_hw 倉儲外, 還需要建立一個分組的對應倉儲 2016fallcadp_ag1 (以甲班第1組為例, 其餘各班各組則依班別與組序修改), 而且各組的個人作業倉儲與分組倉儲都必須以 gh-pages 分支為主, 因此可以直接將 branch default 設為 gh-pages, 且各倉儲資料可以直接透過瀏覽器擷取

為了明確區隔個人倉儲與分組倉儲的評分內容, 各組組長必須將各組員的作頁倉儲, 以其 github 帳號命名, 作為 submodule, 且必須在期中與期末週進行評分期限前, 將 submodule 的對應版本更新, 修課期間各組員每週筆記按照規定, 必須寫在個人的 2016fallcadp_hw 倉儲中的 wiki 區, 並透過 pull requests 機制共同維護各分組的對應倉儲 2016fallcadp_ag1 (以甲班第1組為例, 其餘各班各組則依班別與組序修改) 中的內容.

各學員的作業倉儲與分組倉儲中的 gh-pages 分支內容, 建議採用 https://github.com/scrum-1/2016fallcp_ag100 中的架構, index.html 為 reveal.js 簡報, 而 blog 子目錄則為 pelican 靜態網誌, 相關資料的維護與轉檔, 則利用 users 目錄中的 .leo 專案檔進行.

以下則為各修課組員在 github 登入後, 必須完成的動作:

fork https://github.com/mdecourse/2016fallcadp 倉儲, 所有學員都必須透過 pull request 修改倉儲內容, 各組組長將設為此倉儲的 collaborators, 負責審核處理各組員所提出的拉回請求.
在自己的 github 帳號下, 建立 2016cadp_hw 個人作業倉儲, 並將個人上課筆記, 寫在此倉儲的對應 wiki 中, 且將 default branch 設為 gh-pages.
各組自選組員後, 將透過 https://github.com/mdecourse/2016fallcp/blob/master/2016springgrouping.py 程式, 直接在瀏覽器中進行定組序與排座位流程, 各組組長須透過 pull requests, 將各組名單送到 2016fallcadp 倉儲後進行.
組序確定後, 各組組長在自己的 github 帳號下, 建立分組的評量倉儲, 2016fallcadp_ag1 (以甲班第1組為例, 其餘各班各組則依班別與組序修改), 且將各組組員的作業倉儲設為 submodule, 子目錄名稱為各組員的 github 帳號. 有關 submodule 的用法與維護, 請參考 https://github.com/mdecourse/2016fallcpa/wiki 中的說明. 設定範例, 請參考 https://github.com/scrum-1/2016fallcp_ag100.
上述動作完成後, 請依照課程規劃與上課筆記中的說明, 進行課程的研習.