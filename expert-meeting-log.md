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
Ponytail 原則併入派工（2026-12-30 使用者拍板）：寫程式前先問需要嗎/技能lib或專案裡有現成嗎/瀏覽器內建嗎，能用現成不重寫、能少寫就少寫；資安/錯誤處理/無障礙不砍；落地前 review 本輪修改會不會弄壞其他功能。

## 2026-12-30 12:40 第四輪（循環，今日第4輪）
專家：結構/活世界專家A交貨（P0 9:16適配+V摺/扇形）、雲影/生物專家B交貨（P0雲影、風險提醒統一rAF/不用blur）；無逾時、無扣伙食。
P0落地：①壓榨【結構庫】V摺鋸齒屋脊約20%＋扇形紙牆約15%（穹頂約10%維持、ExtrudeGeometry薄紙片共用材質、換城dispose）；②壓榨【活的世界】雲影：canvas柔邊雲影平面緩慢平移wrap、透明度晝夜0.16↔0.04、併入既有迴圈；③壓榨【格式玩法】9:16直屏format-fit：fov64/52/42、aimY-1.2、body.tall安全區。
壓榨勾選：結構庫-V摺/扇形✓、活的世界-雲影✓、格式玩法-9:16✓。未用待壓榨：match cut/地面移動/伸縮圖層/場景搬運/鏡頭穿物件、WalkField行走、捲動世界/種子無限地圖、季節/生物行為、旋轉件、聲音作曲/離線渲染、影片輸出、AI圖轉紙卡、方形/4K。
jcode交貨：~/workspace/jcode-lab/work/round4/（fold-structures.js、cloud-shadow.js、format-fit.js、test.mjs），皮皮重跑 node test.mjs 21/21通過。
驗證：空間audit pass（console error空、手機390px零溢出、V摺/扇形/穹頂可見、雲影覆街道、直屏按鈕不溢出、換城成功無error）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署deadb799，942643 bytes，標題/非官方標註驗證，標記字串grep 11處）。
P1待辦：伸縮圖層、旋轉件（風車/摩天輪）、生物行為（紙鳥盤旋）、捲動世界鏡頭滑行。
P2待辦：WalkField行走、季節、影片輸出、AI圖轉紙卡、match cut、城市種子網址分享。

## 2026-12-30 13:13 第五輪（循環，今日第5輪）
專家：旋轉件/紙鳥專家A Qwen 交貨、伸縮圖層專家B原派 Qwen 逾時換 Super 交貨（扣伙食記 Qwen）。
P0落地：①壓榨【結構庫-旋轉件】紙風車：種子約12%建築、最多3座至少1座、屋頂中心軸+4片薄紙葉片共用幾何材質、angle+=0.9*dt（dt clamp 0.05）、reduced-motion/busy停轉、換城dispose；②壓榨【活的世界-生物行為】紙鳥盤旋：桌機24/手機12隻、雙三角翅膀共用材質不投影、圓形盤旋+flap拍翅、雨雪與busy隱藏、reduced-motion固定；③壓榨【電影轉場-伸縮圖層】換城前景紙層：pointer-events none、進度前半scale1→1.18/opacity0→0.55/translateY0→-12px後半反向、reduced-motion只淡入淡出峰值0.35、共用citySwapBusy不另建計時器。
壓榨勾選：結構庫-旋轉件✓、活的世界-生物行為✓、電影轉場-伸縮圖層✓。未用待壓榨：match cut/地面移動/場景搬運/鏡頭穿物件、WalkField行走、捲動世界/種子無限地圖、季節、聲音作曲/離線渲染、影片輸出、AI圖轉紙卡、方形/4K。
jcode交貨：~/workspace/jcode-lab/work/round5/（windmill.js、paper-birds.js、telescoping.js、test.mjs），皮皮重跑 node test.mjs 39/39通過。
驗證：空間audit pass（console error空、手機390px零溢出、風車與紙鳥可見、換城後紙層消失、雨天紙鳥隱藏、rAF僅1處）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署ad61179c，953231 bytes，主網域驗證windmill標記39處、標題/非官方標註在）。
P1待辦：捲動世界鏡頭滑行、季節變化、match cut轉場、WalkField行走。
P2待辦：影片輸出、AI圖轉紙卡、方形/4K格式、聲音作曲、城市種子網址分享。

## 2026-12-30 13:41 第六輪（循環，今日第6輪）
專家：專家A Qwen 交貨（P0季節tint/五聲作曲/錄影）、專家B Qwen 交貨（風險：季節勿與天氣共寫、作曲關閉即靜音、錄影先能力偵測不過就隱藏）；無逾時、無扣伙食。
P0落地：①壓榨【活的世界-季節】季節按鈕春夏秋冬循環，applyMood 內 bg/fog/hemiSky/key 往季節 tint 插值＋hemi 強度縮放，不新增幾何/draw call、不與天氣共寫；②壓榨【聲音-作曲】紙聲開後 LCG 種子 16 步五聲樂句（約35%休止、850ms/步、沿用 feltPianoNote voice cap/去重），樂句走完換 seed，關閉 clearInterval 即停；③壓榨【影片輸出】錄影5秒按鈕，captureStream+MediaRecorder 能力偵測（vp9→webm→mp4）不過整顆隱藏，錄滿自動下載、連點忽略、失敗還原按鈕。
壓榨勾選：活的世界-季節✓、聲音-作曲✓、影片輸出✓。未用待壓榨：match cut/地面移動/場景搬運/鏡頭穿物件、WalkField行走、捲動世界/種子無限地圖、聲音離線渲染、AI圖轉紙卡、方形/4K。
jcode交貨：~/workspace/jcode-lab/work/round6/（season.js、compose.js、record.js、test.mjs），皮皮重跑 node test.mjs 37/37通過（檔名整合時改本地時間）。
驗證：空間audit pass（console error空、手機390px四排不溢出、季節鈕95x45/錄影鈕89x44、季節連按回春且秋色有變、紙聲開關作曲啟停、錄影5秒自動下載 webm、天氣/老闆模式/換城/踩車起火正常；makePhrase 500 seed 單元驗證休止比0.362、音差≤2級）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署8adb620f，960000 bytes，主網域大小一致、btnSeason 標記5處、標題/非官方標註在）。
P1待辦：捲動世界鏡頭滑行、match cut轉場、WalkField行走、FPS自適應降級。
P2待辦：AI圖轉紙卡、方形/4K格式、聲音離線渲染、城市種子網址分享。
使用者定案（2026-12-30）：繼續挖功能面，壓榨清單挖完再轉畫面精緻化（紙紋/光影/建築細節/哥吉拉精度/鏡頭構圖）。
使用者回饋（2026-12-30 14:28）：穿模問題＋哥吉拉應該隨意行走（不要只走固定巡遊路線）。下一輪優先修：碰撞避免穿建築/穿地面、自由漫遊（隨機選目標點走街道、避障、轉向自然），老闆模式與手動控制保留。
使用者補充（2026-12-30 14:28）：哥吉拉撞到建築物要破壞建築＋相關特效（紙片碎屑飛散、摺倒/塌陷、紙聲、塵煙；破壞後一段時間紙片重組恢復或換城重置；不要穿模、不要卡住）。
使用者補充（2026-12-30 14:29）：哥吉拉太無聊，金剛、基多拉、摩斯拉都上場。紙雕怪獸陣容擴編：金剛（攀爬建築/捶胸）、基多拉（三頭、飛行盤旋、閃電特效）、摩斯拉（飛行、鱗粉光點、唇下小痣+右耳小銀環+髮間小蝴蝶髮飾人設或怪獸形態擇一呈現）；各自自由漫遊/飛行、撞建築破壞特效比照；非官方同人標註保留。排入後續輪次逐隻上場，不要一次全塞壞效能。

## 2026-12-30 14:15 第七輪（循環，今日第7輪）
專家：專家A Qwen 交貨（P0 match cut+方形1:1）、專家B Qwen 交貨（風險：seed先行、viewport單入口、錄影中鎖換城）；無逾時、無扣伙食。
P0落地：①壓榨【電影轉場-match cut】換城先存相機錨點（camAz/camTargetAz/camDist/focus），遮罩下generateCity後原值寫回同機位揭幕，錄影中換城忽略並提示，state.matchCut{count,anchor}；②壓榨【格式玩法-方形】btnSquare撕紙鈕95x45、formatMode收斂applyFormatFit單入口（正方形邊長=min(寬,高)置中、aspect=1、body.square紙色底）、resize只呼叫applyFormatFit、錄影中忽略；③城市種子網址分享?seed=（base36 1-7字元、髒輸入fallback隨機、generateCity後replaceState同步、state.seedParam）。
壓榨勾選：電影轉場-match cut✓、格式玩法-方形✓。未用待壓榨：地面移動/場景搬運/鏡頭穿物件、WalkField行走、捲動世界/種子無限地圖、聲音離線渲染、AI圖轉紙卡、4K。
jcode交貨：~/workspace/jcode-lab/work/round7/（match-cut.js、square-format.js、seed-url.js、test.mjs），皮皮重跑 node test.mjs 全過（46處assert）。
驗證：空間audit pass（console error空、手機390px零溢出、方形開關實測、換城兩次、老闆模式正常、踩車起火可見、?seed= reload重現同城；matchCut數值與錄影守衛以原始碼驗證）；公開站部署ed4ef1dc（964347 bytes，btnSquare標記6處、標題/非官方標註在；主網域無參數版快取待更新、加參數已新版）。
P1待辦：捲動世界鏡頭滑行、地面移動、WalkField行走、FPS自適應降級。
P2待辦：AI圖轉紙卡、4K格式、聲音離線渲染、場景搬運/鏡頭穿物件。

## 2026-12-30 14:40 第八輪（循環，今日第8輪）
專家：專家A Qwen 交貨（自由漫遊路口目標＋AABB碰撞＋破壞狀態機＋碎屑池）、專家B Qwen 交貨（摩斯拉最小規格≤12件/鱗粉池/先砍鱗粉不砍拍翅）；無逾時、無扣伙食。
P0落地（回應使用者14:28-14:29回饋）：①壓榨【WalkField可玩行走】自由漫遊取代固定waypoints：65%街道點（連續座標）/35%城市隨機點、距離≥12、到達或16秒換目標、angleLerp自然轉向、不卡住，手動優先；②撞建築破壞：半徑2.1圓vsAABB（rot PI/2互換）觸發、collapsing1.1s朝遠離方向傾倒+squash→rubble18s（哥吉拉離開footprint才重組）→rebuilding1.6s彈性重組→intact，紙片碎屑Points池360/手機200＋塵煙Sprite池24（重用puffTex）＋紙聲flap/felt低音＋狀態列短訊，換城重置；③摩斯拉首飛（怪獸擴編第一隻）：橢圓軌道y≈13.5高空盤旋不穿樓、≤12件、4片斑紋紙翅sin拍動、鱗粉Points池160/手機90。
壓榨勾選：WalkField行走✓。未用待壓榨：地面移動/場景搬運/鏡頭穿物件、捲動世界/種子無限地圖、聲音離線渲染、AI圖轉紙卡、4K。怪獸待上場：金剛、基多拉（逐隻）。
jcode交貨：~/workspace/jcode-lab/work/round8/（roam-destroy.js、test.mjs），皮皮重跑39/39通過；review抓2處已在整合規格修正（街道點改連續座標、rubble計時累積）。
驗證：空間audit pass（console error空、手機overflow0、摩斯拉入鏡、狀態列「撞倒一棟紙房子（已撞倒3棟）」、換城計數重置後再撞倒1棟、老闆入夜、踩車起火正常）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署a34ba890，982979 bytes，主網域大小一致、smashNearestBuilding標記在）。
P1待辦：金剛上場（攀爬/捶胸）、捲動世界鏡頭滑行、地面移動轉場、FPS自適應降級。
P2待辦：基多拉、AI圖轉紙卡、4K格式、聲音離線渲染、場景搬運/鏡頭穿物件。

## 2026-12-30 15:14 第九輪（循環，今日第9輪）
專家：專家A原派Qwen逾時、Super逾時、Inkling Mini交貨（扣伙食記Qwen/Super；狀態機timeout/貼牆偏移/屋頂捶胸，造型預算有串到基多拉三頭已剔除）；專家B原派Qwen/Super/Inkling/GLM/Lightning連環逾時、Ultra交貨（扣伙食記五台；推鏡頭穿物件但尺度180m不合本城、穿模風險高，改採捲動世界滑行、穿物件留待後輪）。
P0落地：①金剛上場（怪獸擴編第二隻）：16件深棕毛紋紙片、指節行走自由漫遊、選高樓（h>=4.5、離哥吉拉>=7、評分h*0.6-距離*0.08）approach→climb貼牆上升1.6/s→roof捶胸3下（紙聲+felt低音45+塵煙、狀態列只講一次）→descend下樓，各狀態timeout防卡、目標樓倒塌/哥吉拉逼近abort、換城重置計數歸零；漫遊撞樓破壞比照（startCollapse一般化來源參數、rubble重組加查金剛位置、smashedTotal共用）；②壓榨【捲動世界/鏡頭滑行】老闆模式焦點依哥吉拉16s→金剛12s→摩斯拉8s循環滑行巡遊、切換後3.5s慢速滑過城市、拖曳/暫停/reduced-motion/換城回哥吉拉，state.glide。
壓榨勾選：捲動世界/鏡頭滑行✓。未用待壓榨：地面移動/場景搬運/鏡頭穿物件、種子無限地圖、聲音離線渲染、AI圖轉紙卡、4K。怪獸待上場：基多拉（下一隻）。
jcode交貨：~/workspace/jcode-lab/work/round9/（kong-logic.js、test.mjs），皮皮重跑node test.mjs全過（63處assert）；review抓wallPoint最近面判定錯誤（東側置中會選前後面），整合規格改主導軸|dx|/hw vs |dz|/hd。
驗證：空間audit pass（console error空、手機390px零溢出、無新按鈕、金剛入鏡、即時狀態「金剛撞倒一棟紙房子」、踩車起火、換城成功金剛重置；狀態機原碼模擬approach→climb→roof(y=h+0.1)→descend→roam、pounds=3、自主180s模擬4次攀爬；glide排程t=0/16/28/36切換驗證；探針無JS eval、state以模擬+畫面交叉驗證）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署0e355035，1000396 bytes，主網域大小一致、paper-kong標記在、標題/非官方標註在）。
P1待辦：基多拉上場（三頭飛行+閃電）、地面移動轉場、FPS自適應降級。
P2待辦：鏡頭穿物件、場景搬運、AI圖轉紙卡、4K格式、聲音離線渲染、種子無限地圖。

## 2026-12-30 16:11 第十輪（循環，今日第10輪）
專家：基多拉專家原派Qwen逾時、Super交貨（扣伙食記Qwen）；地面移動專家原派Qwen逾時、Super交貨（扣伙食記Qwen）。
P0落地：①基多拉上場（怪獸擴編第三隻，四怪獸齊）：16件金色紙片、三頭（角冠卡＋印刷紅眼）雙翼雙尾雙腿、橢圓軌道rx30/rz21/y17.5反向盤旋高於摩斯拉分層、翅膀拍動＋三頭相位錯開2π/3擺動（reduced減半）、閃電物件池3條Line每4-7s自中間頭劈向下方地面0.18s純特效不破壞、換城不劈、狀態列20s限頻提示、state.ghidorah＋ghidorahStrikeNow hook；老闆鏡頭滑行36s擴44s納基多拉段[36,44)。②壓榨【電影轉場-地面移動】換城期間ground mesh依sin(π·swapT)包絡滑動峰值x2.4/z1.2起訖歸零、reduced恆0、只移mesh不動紋理/碰撞、state.groundMove。
壓榨勾選：電影轉場-地面移動✓。未用待壓榨：場景搬運/鏡頭穿物件、種子無限地圖、聲音離線渲染、AI圖轉紙卡、4K。怪獸陣容齊：哥吉拉/摩斯拉/金剛/基多拉。
jcode交貨：~/workspace/jcode-lab/work/round10/（ghidorah-logic.js、test.mjs），皮皮重跑13/13通過；review抓yaw慣例差（jcode atan2(dz,dx) vs 場景 atan2(vx,vz)）整合規格已明示改場景慣例。
驗證：空間audit pass（console error空、手機390px零溢出、無新按鈕、基多拉入鏡、自動閃電狀態列實測、換城地面歸零、天氣/季節/方形/踩車起火/老闆模式正常、rAF僅1處；state數值以源碼＋純函數驗算佐證）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署5ab2a3e6，1011831 bytes，主網域大小一致、paper-ghidorah標記在、標題/非官方標註在）。
P1待辦：FPS自適應降級、鏡頭穿物件、場景搬運、畫面精緻化（壓榨清單將盡，功能面續挖）。
P2待辦：AI圖轉紙卡、4K格式、聲音離線渲染、種子無限地圖。
使用者定案（2026-12-30 16:50，看《哥吉拉 -0.0》主預告後）：把預告氛圍做進紙雕城市開場電影感——低角度仰拍哥吉拉、背鰭逐節亮起、標題紙卡砸下、黑幕/壓暗開場再揭幕城市；原創呈現不複製預告畫面/音樂/台詞，非官方同人標註保留。排入後續輪次優先。
使用者補充（2026-12-30 16:50）：怪獸不小心遇到就開始 PK、四處破壞。遭遇戰系統：怪獸距離接近觸發對峙→PK（哥吉拉熱線/金剛捶擊跳撲/基多拉閃電/摩斯拉鱗粉，各自招式特效）→打鬥波及建築倒塌起火、紙片碎屑；打一陣子分開或一方退場，冷卻後再漫遊；效能上限與不卡死守則照舊。

## 2026-12-30 16:50 第十一輪（循環，今日第11輪）
專家：開場專家原派Qwen逾時、Super交貨；遭遇PK專家原派Qwen逾時、Super交貨（扣伙食記Qwen兩次）。專家B距離尺度25m不合本城，整合改觸發<9。
P0落地（使用者16:50兩定案）：①開場電影感約6.5s：黑幕漸退→低角度仰拍哥吉拉＋背鰭7排逐排材質尾至頸逐節亮→鏡頭穿街道紙門框推鏡（壓榨【電影轉場-鏡頭穿物件】，門框掃描避建築、事後摺平淡出不留碰撞）→標題紙卡「紙雕怪獸城市／非官方同人創作・紙片怪獸大亂鬥」砸下停留退場→鏡頭拉回老闆鏡頭揭幕；任意點擊/按鍵跳過、reduced-motion與?intro=0不播、state.intro＋skipIntro/replayIntro hook。原創呈現不複製預告。②遭遇PK：哥吉拉×金剛距離<9觸發standoff1.6s（金剛捶胸＋背鰭逐節亮）→fight9s每1.4s一招循環熱線（cylinder光束池）/金剛跳撲/基多拉閃電支援（ghidorahStrike加可選目標）/摩斯拉鱗粉爆（重用鱗粉池），招式波及5-7內最近建築startCollapse、繞圈走位撞樓→retreat2.5s各自退場、冷卻45s；手動接管即退場、老闆鏡頭焦點戰場中點、state.battle＋startBattleNow hook。
壓榨勾選：電影轉場-鏡頭穿物件✓。未用待壓榨：場景搬運、種子無限地圖、聲音離線渲染、AI圖轉紙卡、4K。
jcode：第一派被服務重啟吃掉無交貨；重派240s逾時推理打轉無檔案，記扣伙食，退回專家規格直接整合（無純邏輯檔）。
驗證：空間audit pass（console error空、手機390px零溢出、無新按鈕14顆、rAF僅1處、intro低角度＋門框入鏡、按鍵跳過veil消失、結束後城市/背鰭/閃電正常；桌機擷取audit基礎設施逾時、battle全流程以狀態機時序核對，probe無eval未實呼startBattleNow，屬未驗證項）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署5827e78f，1036285 bytes，主網域大小一致、introVeil/startBattleNow標記在、標題/非官方標註在）。
P1待辦：FPS自適應降級、場景搬運、畫面精緻化、battle實機驗證（下輪audit呼startBattleNow）。
P2待辦：AI圖轉紙卡、4K格式、聲音離線渲染、種子無限地圖。

## 2026-12-30 18:00 第十二輪（循環，今日第12輪）
專家：場景搬運專家原派Qwen逾時、Super交貨；效能專家原派Qwen逾時、Super交貨（扣伙食記Qwen兩次）。專家A搬運解讀偏世界偏移，整合改建築搬運入場；專家B建議FPS降級P0、4K放P1。
P0落地：①壓榨【電影轉場-場景搬運】建築搬運入場：generateCity完成後intact建築沿種子四斜向偏移3.5-5、依距中心delay0-0.45s、0.9s easeOutCubic滑回精確原位，只動視覺position.x/z、邏輯座標/碰撞/倒塌用原位、撞倒取消偏移、reduced-motion直接原位、state.transport＋transportNow hook；②FPS自適應降級：rAF內2秒一窗、fps<28連2窗降一級（level+1上限2）、fps>55連4窗升一級、中間歸零、冷卻8s、只經applyFormatFit調pixelRatio上限2/1.5/1、?perf=0/1/2鎖定、錄影中延後、state.perf。
壓榨勾選：電影轉場-場景搬運✓。未用待壓榨：種子無限地圖、聲音離線渲染、AI圖轉紙卡、4K。
jcode：240s逾時只交transport-perf.js無test，且perf升降方向寫反、搬運ease因子錯誤，記扣伙食，退回專家規格直接整合（規格明示正確公式）。
驗證：空間audit pass（console error空、手機390px零溢出、無新按鈕、換城搬運重跑、天氣/季節/方形/老闆模式正常、建築回原位；搬運/perf邏輯Node實測通過；probe無eval未實呼transportNow/startBattleNow，屬未驗證項）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署57c72171，1042921 bytes，主網域大小一致、transportNow標記在、標題/非官方標註在）。
P1待辦：4K截圖（帶保險回退）、畫面精緻化、battle實機驗證。
P2待辦：AI圖轉紙卡、聲音離線渲染、種子無限地圖。

## 2026-12-30 18:27 第十三輪（循環，今日第13輪）
專家：4K專家原派Qwen逾時、Super交貨；離線渲染專家原派Qwen逾時、Super交貨（扣伙食記Qwen兩次）。
P0落地：①壓榨【格式玩法-4K】截圖鈕長按600ms/Shift+點下載4K PNG：captureSize依aspect長邊3840（方形3840x3840、9:16 2160x3840）、setSize(w,h,false)不改CSS、toBlob後applyFormatFit還原尺寸/pixelRatio、失敗回退2560→1920（deviceMemory<4直接2560起）、錄影中拒絕、state.capture4k＋capture4kNow hook；②壓榨【聲音-離線渲染】紙聲鈕長按/Shift+點以OfflineAudioContext渲染目前16步作曲樂句約15.5s WAV下載：音色逐字複用feltPianoNote參數、手寫44-byte PCM16 header、不切換紙聲開關、state.audioRender＋renderWavNow hook。無新按鈕，長按抑制click、contextmenu阻止、title/aria-label說明。
壓榨勾選：格式玩法-4K✓、聲音-離線渲染✓。未用待壓榨：種子無限地圖、AI圖轉紙卡。壓榨清單將盡，之後轉畫面精緻化。
jcode交貨：~/workspace/jcode-lab/work/round13/（export-logic.js、test.mjs），皮皮重跑node test.mjs全過。
驗證：空間audit pass（console error空、手機390px零溢出、無新按鈕、短按截圖/紙聲/方形照舊、captureSize與WAV header函數級實測；probe無長按/eval，capture4kNow/renderWavNow未瀏覽器實下載，屬未驗證項）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署c781680f，1052925 bytes，主網域大小一致、capture4kNow標記在、非官方標註在）。
P1待辦：畫面精緻化（紙紋/光影/建築細節/哥吉拉精度/鏡頭構圖）、battle實機驗證。
P2待辦：AI圖轉紙卡、種子無限地圖。

## 2026-12-30 18:56 第十四輪（循環，今日第14輪）
專家：紙卡專家原派Qwen/Super逾時、Inkling Mini交貨；無限地圖專家原派Qwen/Super逾時、Inkling Mini交貨（扣伙食記Qwen/Super各兩次）。
P0落地（壓榨清單最後兩項）：①壓榨【AI圖轉紙卡 extract_cutouts/imageCard】長按「換一座城」600ms/Shift+點選檔、拖放、貼上三路匯入，縮至512px邊緣洪水填充去背（透明>30%直用、keptRatio<5%或>95% fallback還原原圖、非圖片/失敗只提示不炸城），奶油背板立牌南緣6格（x=-15+i*6,z=29.5）、繞底邊摺起+輕sway、上限6張取代最舊dispose、換城保留、不存localStorage，state.paperCards＋importPaperCardFile hook；②壓榨【種子無限地圖】遠景紙片剪影環：mulberry(seed)兩排剪影canvas貼半徑74圓柱內側（1 draw call、無碰撞），applyMood以fog色混深45%染色跟日夜季節，換城新種子重建dispose，state.horizon。
壓榨勾選：AI圖轉紙卡✓、種子無限地圖✓。壓榨清單全數挖完，下一輪起轉畫面精緻化（紙紋/光影/建築細節/哥吉拉精度/鏡頭構圖）。
jcode交貨：~/workspace/jcode-lab/work/round14/cutout-logic.js（280s逾時無test，記扣伙食；皮皮自寫test.mjs重跑14/14通過，review修正種子色改不透明邊緣平均、slot z改29.5避建築列）。
驗證：空間audit pass（console error空、手機390px零溢出、無新按鈕、rAF僅1處、換城剪影環重建可見、去背純邏輯node實測全過；probe無檔案上傳/eval，瀏覽器端到端匯入未實測屬未驗證項）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署ce19ba2a，1069383 bytes，主網域大小一致、importPaperCardFile標記6處、非官方標註在）。
P1待辦：畫面精緻化（canvas紙紋貼圖零新draw call優先）、battle實機驗證、紙卡匯入端到端驗證。
P2待辦：外圈街區環升級、交叉卡造型、邊緣羽化。

## 2026-12-30 19:24 第十五輪（循環，今日第15輪）
專家：紙紋光影專家A原派Qwen逾時、Super交貨；建築怪獸細節專家B原派Qwen/Super逾時、Inkling Mini交貨（扣伙食記Qwen兩次、Super一次）。壓榨清單已全挖完，本輪轉畫面精緻化。
P0落地（零新按鈕、零新draw call，只改印刷貼圖）：①共用近白紙紋paperFibreTex 256x256（底色rgb246、纖維灰階232-255、RepeatWrapping）掛plainMat map，所有純色紙片（肚皮/爪/車/燈桿等）帶紙紋、顏色乘法保留、共用貼圖不隨材質dispose；②立面印刷升級：頂部trim簷帶+深色簷影線+淺高光、每窗trim窗台+深色下影、底部26px plinth接觸暗化漸層（畫在窗/招牌/門前不遮擋），日夜版共用；③屋頂瓦列交錯offset短豎線+每列淺色上緣高光。state.refine標記。
jcode交貨：~/workspace/jcode-lab/work/round15/（refine.js、test.mjs），皮皮重跑node test.mjs 10/10通過。
驗證：建置audit pass（源碼核對paperFibreTex定義在plainMat首次呼叫前、plinth不遮門窗、窗台間距無重疊、rAF僅1處、node --check通過、功能邏輯未動）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署49a350cf，1071763 bytes，主網域大小一致、paperFibreTex標記3處、標題/非官方標註在）。
P1待辦：畫面精緻化續（哥吉拉背鰭V摺/爪、招牌emissive、鏡頭構圖）、battle實機驗證、紙卡匯入端到端驗證。
P2待辦：外圈街區環升級、交叉卡造型、邊緣羽化。

## 2026-12-30 19:46 第十六輪（循環，今日第16輪，達每日上限）
專家：背鰭爪牙專家A原派Qwen逾時、Super交貨；招牌鏡頭專家B原派Qwen逾時、Super交貨（扣伙食記Qwen兩次）。壓榨清單已全挖完，本輪畫面精緻化續。專家B建議整棟材質emissive會全樓發光，改採lit印刷層光暈；fov橫屏已42不動。
P0落地（零新按鈕、零新draw call）：①哥吉拉背鰭V摺：finCard幾何頂點z+=min(|x|*0.45,w*0.24)同向偏移成脊線+computeVertexNormals，尾鰭/側鰭同享、逐節發光照舊；②爪/牙印刷：共用clawTex 64x64漸層（灰階168根→255尖）換clawMat map，牙/手爪/腳爪同享；③商店招牌夜光印刷：lit版底#c8541e字#ffe9a8+shadowBlur14光暈（save/restore不外漏）+上緣9顆燈泡，白天原樣，不加燈不開整棟emissive；④鏡頭near 0.1→0.35。state.refine加finFold/clawShade/signGlow/camNear。
jcode交貨：~/workspace/jcode-lab/work/round16/（refine16.js、test.mjs），皮皮重跑node test.mjs全過；review抓finFoldZ帶正負號會扭曲背鰭，整合改絕對值同向。
驗證：空間audit pass（console error空、手機390px零溢出、按鈕14顆不變、rAF僅1處、夜版lit與背鰭V摺入鏡、換城/日夜/老闆模式正常；招牌燈泡俯瞰距離為印刷小點）；公開站 https://papercraft-monster-city.pages.dev 已更新（部署eecb665f，1073924 bytes，主網域大小一致、finFold/clawTex標記在、標題/非官方標註在）。
P1待辦：畫面精緻化續（金剛/基多拉/摩斯拉細節、地面印刷、陰影色溫）、battle實機驗證、紙卡匯入端到端驗證。
P2待辦：外圈街區環升級、交叉卡造型、邊緣羽化。
今日已達16輪上限，下一輪改2026-12-31 07:05。
