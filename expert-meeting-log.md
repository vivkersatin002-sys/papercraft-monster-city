# 紙雕怪獸城市專家會議紀錄
空間 slug: zhi-diao-guai-shou-cheng-shi-zhan-shi
Cloudflare 專案（待首次發布後填）: papercraft-monster-city

## 2026-12-30 11:00 第一輪（手動）
專家：玩法/視覺/成長，Qwen三連逾時、Super補位交貨。
P0落地：全自動老闆模式（自動巡城+晝夜循環+鏡頭跟隨）、背鰭呼吸發光、種子隨機佈局+換一座城、分享截圖PNG。
P1待辦：隨機微事件、季節變化、哥吉拉破壞痕跡累積、景深虛化、紙紋粒子。
P2待辦：紙雕UI、色調漸變過渡、訪客熱點、城市種子網址分享。
P0已落地並發布：https://papercraft-monster-city.pages.dev （2026-12-30 11:13，部署 4494647c，標題/UI驗證載入；WebGL畫面由空間audit驗證）。
使用者定案：專家會議每2小時、建議直接落地、吃免費模型額度、皮皮盡量不燒額度（cron papercraft-expert-meeting-2h）。
使用者加碼：多多壓榨 xikhar/papercraft 能呈現到什麼程度——每輪至少挑一項未用技能能力落地（壓榨清單已寫入 cron）。
使用者定案：有部署上網站的一併通報小妹、併入豬老爺入口網（已通報紙雕怪獸城市＋摩斯拉小說站；本城市更新同一網址，入口網連結免改）。
使用者定案：jcode 併入專家會議，之後寫程式派 jcode 免費模型苦力（隔離目錄+本機key中轉），皮皮驗收整合。踩車起火已修並發布（部署 f5811d6c）。
使用者定案改連續循環：會議→選項→分派→核定上線→自續下一輪（冷卻10分鐘、每日上限16輪、深夜停到07:05、連續2輪發布失敗停並回報、免費模型全掛冷卻1小時）。2小時排程已停用，首輪循環 2026-12-30 11:36。
GitHub 版控上線：vivkersatin002-sys/papercraft-monster-city（使用者建空 repo，首推 commit f557e93）。每輪 commit 後用 github push-files 同步快照（sync record 在 repo 旁 .muse-github-snapshot-sync.json，勿刪）。

## 2026-12-30 11:36 第二輪（循環首輪，今日第2輪）
專家：玩法/視覺 Super 交貨（原派 Qwen 逾時換台，扣伙食記 Qwen）、成長/效能 Inkling Mini 交貨（原派 Qwen 逾時換台）。
P0落地：①壓榨【電影轉場-巢狀摺疊】「換一座城」左右紙面板0.45s摺入合攏→遮罩下換城（只換一次、連點忽略）→0.45s展開，reduced-motion改淡入淡出；②壓榨【紙雕UI】全部控制改撕紙邊紙片按鈕＋兩層剪紙圖示、觸控≥44px、按下紙片下沉、focus-visible外框、手機三排換行不溢出不遮搖桿。
壓榨勾選：電影轉場-巢狀摺疊✓、紙雕UI-撕紙按鈕/剪紙圖示✓。未用待壓榨：match cut/地面移動/伸縮圖層/場景搬運/鏡頭穿物件、WalkField行走、捲動世界、活的世界進階、結構庫、聲音進階、影片輸出、AI圖轉紙卡、格式玩法。
jcode交貨：~/workspace/jcode-lab/work/round2-paper/（paper-ui.css、fold-transition.js、test.mjs），皮皮重跑 node test.mjs 5/5通過。
驗證：空間audit pass（console error空、手機overflow 0、按鈕44-45px、換城後吼叫/老闆模式正常；連點只換一次以citySwapBusy守衛為據、reduced-motion未probe實測）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署19b12d85，919679 bytes，標題/非官方標註/clip-path守衛標記驗證）。
P1待辦：捲動世界鏡頭滑行、結構庫穹頂/V摺/扇形、活的世界（天氣/雲影/紙紋粒子）、毛氈鋼琴。
P2待辦：WalkField行走、影片輸出、AI圖轉紙卡、多格式框、晝夜色溫聯動背鰭。

## 2026-12-30 12:06 第三輪（循環，今日第3輪）
專家：視覺/玩法結構/成長聲音三位皆 Qwen 交貨（探針合格，無扣伙食）。
P0落地：①壓榨【活的世界進階】天氣紙紋粒子：撕紙按鈕「天氣」循環晴→紙屑→雨→雪，單一Points上限桌機500/手機300、canvas自製alpha貼圖、原地回收、切回晴消失、預設晴不自動飄；②壓榨【結構庫】穹頂屋蓋：種子挑選約10%（≤15%、至少1棟）建築加8x4半球flatShading摺面穹頂+鼓座頂珠、夜間微亮、不進車道、換城重生舊材質dispose；③壓榨【聲音進階】毛氈鋼琴獎勵音階：D五聲[62,64,65,69,72]、踩車起火上行4音80ms間隔、換城完成下行3音、主音量0.18/最多4 voices/60ms去重、跟隨紙聲開關、手勢後才建AudioContext、無背景loop。
壓榨勾選：活的世界進階-天氣/紙紋粒子✓、結構庫-穹頂✓、聲音進階-毛氈鋼琴/獎勵音階✓。未用待壓榨：match cut/地面移動/伸縮圖層/場景搬運/鏡頭穿物件、WalkField行走、捲動世界、季節/雲影/生物行為、V摺/扇形/旋轉件/built ground、影片輸出、AI圖轉紙卡、格式玩法。
jcode交貨：~/workspace/jcode-lab/work/round3/（weather.js、dome.js、felt-piano.js、test.mjs），皮皮重跑 node test.mjs 23/23通過。
驗證：空間audit pass（console error空、手機390px零溢出、天氣四態probe實測可見、按鈕44px、穹頂桌面/手機可見、換城與踩車起火無error；鋼琴音訊參數以原始碼核對、probe無法實際聽音）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署5ad03532，934898 bytes，標題/天氣/非官方標註驗證，大小與本地一致）。
P1待辦：捲動世界鏡頭滑行、V摺/扇形/旋轉件、雲影/季節、WalkField行走。
P2待辦：影片輸出、AI圖轉紙卡、多格式框、晝夜色溫聯動背鰭、城市種子網址分享。
