# CLAUDE.md：大樹總會 The Games of the Tree

給在這個 repo 工作的 Claude（以及人）看的共同規則。開始改之前請先讀完。

## 專案是什麼

- 瀏覽器放置遊戲「大樹總會」：種一棵 3D 大樹，周圍的小遊戲（疊疊樂、地心挖礦、樹靈、樹靈冒險）產出的資源都回頭幫大樹長大。
- 製作人：Howard（GitHub `chouhug`，Google 帳號 chouhug@gmail.com）。
- 正式版：https://chouhug.github.io/The-Games-of-the-Tree/ （GitHub Pages，從 `main` 自動發布）。
- 介面全部用**繁體中文**，跟製作人溝通也用繁體中文。

## 協作流程（很重要）

- **不要直接推 `main`。** 每次改動都開新分支（例如 `feat/島民對話`、`fix/手機按鈕`），改完發 Pull Request。
  - **Howard 自己（或替 Howard 工作的 Claude）的改動**：發完 PR、測試通過後直接合併，不用等確認（Howard 的指示）。
  - **朋友的改動**：發 PR 後等 Howard 看過、由 Howard 合併。
- 動手前一定先 `git pull`，因為有兩個人（兩個 Claude）同時在改。
- 整個遊戲只有一個 `index.html`，衝突很常見：一次 PR 只做一件事，改動範圍盡量小，不要順手重排或重新格式化不相關的程式碼。
- GitHub 上的 `main` 是唯一的正式版本。claude.ai 上的 artifact 只是 Howard 那邊的預覽，不要以它為準。
- Commit 訊息用繁體中文，一句話寫清楚改了什麼。

### 互相知道對方改了什麼（每次都要做）

**開始工作前：**
1. `git pull` 之後，讀 `CHANGELOG.md` 最上面的幾則，再看 `git log` 和 GitHub 上還沒合併的 Pull Request。
2. 先用幾句話告訴你的使用者：「上次之後，對方更新了……；目前還有誰的 PR 在進行中、動到哪裡」。然後才開始改。
3. 如果你要改的地方跟對方進行中的 PR 是同一塊，先提醒使用者，讓兩人協調好再動。

**改完、發 PR 時：**
1. 在 `CHANGELOG.md` 最上面加一則（日期、誰、改了什麼、動到哪些函式、要注意的事）。
2. PR 的說明也寫同樣的內容，對方在 GitHub 上一看就知道。

## 設計原則（製作人定下的）

- **美術**：扁平幾何、低多邊形（flat geometric / low-poly）風格。原創 IP，不要幼稚、不要像典型 AI 生成圖，不用外部圖片素材，全部用程式畫。
- **循環**：每個小遊戲的產出要是另一個遊戲需要的東西，加新玩法時要說清楚它接在循環的哪裡。
- **前期不能難**：新玩家前幾分鐘要能輕鬆賺到東西、看到大樹長大。調整數值時，前期的節奏維持不變。
- **數值不能爆**：任何貨幣都不能指數級失控（以前星塵、轉生倍率都出過問題）。加新的倍率之前，先模擬到後期看會不會爆。
- **成本 vs 收益**：疊疊樂升級價格 Lv 15 前每級 x1.48、之後 x1.33（`costAt`）；收益約每級 x1.15 加里程碑 x3。調整時成本成長要比收益快，但不要快到一次升級要上千塊；轉生類加成要用開根號這種會收斂的公式；改數值要用 `vNote` 這類方式告訴舊玩家。
- **手機版不能捲動**：所有畫面都要在一個螢幕內完成，不能讓頁面捲動。按鈕不能擋住大樹。
- **遊戲時間**：現實 30 秒 = 遊戲 1 小時（`gameHourF()`、`hourNow()`），天色和島民作息都跟它走。

## 程式架構速覽

單一檔案 `index.html`：CSS、HTML、一個大的 `<script>`。沒有建置流程，也沒有相依套件（Firebase 是執行時從 gstatic 動態載入）。

- **存檔**：全域狀態 `S`，存在 localStorage `stackcash3`；`fresh()` 定義預設值、`load(o)` 讀進來、`save()` 存檔。**新增欄位一定要在 `fresh()` 給預設值**，舊存檔才不會壞。存檔碼是 base64 的 JSON。
- **大樹**：`S.tree.lv`，`STAGES` 是各階段名稱（最高 Lv 80 宇宙之樹）。樹的外觀由 `leafCols`、`trunkCol`、`treeExtras`、`treeGlow` 負責。
- **升級樹**：`TL` 天賦表，`TA(k)` 是加總加成、`TM(k)` 是乘算加成。
- **3D 繪圖**：自製的投影 `P / C / PJ`。模型用 `mkMesh`、`boxMesh`、`prismMesh`、`coneMesh`、`icoMesh` 做，再用 `emitMesh(items, mesh, ox, oy, oz)` 帶位移畫出來；平面用 `emitQuad`，貼地面的東西用 `polyW`。
  - **WebGL2 模式**（`GLON`，`GLR`＋`glFlush()`）：模型只交「原色」，光影由顯示卡即時算。流程是太陽陰影 → 天空雲海 → 地面、模型、樹葉、草 → 水 → 縫隙陰影 → 泛光 → 調色。**Canvas 2D** 是備用方案（不支援 WebGL2 或顯示卡太慢時自動切換），兩種都要能正常顯示。
  - 每幀重新填的清單：`A` 島的本體、`G` 貼地平面、`C` 其他模型、`B` 遠景（不投影子）、`W` 水。用 `glMesh(mesh,x,y,z,清單)`、`glPoly(清單,點,顏色,材質,發光)` 加東西；樹葉和草是大量重複的小片，只在大樹升級或畫質改變時由 `leavesGL()`、`grassGL()` 重建。
  - 材質編號（`mesh.mat`）：1 兩面、2 草地、3 水、4 樹皮、5 雲、6 樹葉、7 草、8 岩壁。面的亮度倍率超過 1.22 會變成自己發光。
  - 一天的顏色都在 `SKYK`（每個時間點一列，中間自動平滑）；夜裡的燈放進 `GLP`（`glowGL()`），小光點用 `glSpark()`。
  - WebGL 模式下，2D overlay 只畫有 `keep:1` 的項目（入口標籤），其他東西一律要做成模型或平面。
  - 畫質 `GQT` 分 0～3 級，`gqStep()` 會看順不順自動升降，玩家也能在設定裡指定。
  - 會重複用到的模型要快取（例如 `ISLEM`、`BRIM`、`TMESH`），不要每一幀重建大型模型。
- **小遊戲**：挖礦的區域叫 `ZONES`，冒險的區域叫 `AZ`（兩個名字分開，不要再撞名）。冒險相關狀態在 `S.adv`。
- **浮島與小鎮**：`islePos`、`isleMesh`、`isleLife`、`bridgeMesh` 負責浮島；`THOUSE`、`townItems`、`emitPerson` 負責主島小屋和島民。
- **建造**：`BLD` 是商店清單（`f:1` 是功能建築，加成算進 `TA/TM` 的 `BLDFX`）；`bCells()` 算出主島和浮島上可以蓋的格子；`bMesh` 做模型、`bldItems` 畫出來；存檔在 `S.bld`。
- **雲端存檔**：Firebase Google 登入，Firestore `saves/{uid}`，只在 `chouhug.github.io` 上啟用（`CLOUD_OK`）。
- **管理員工具**：🛠 側邊抽屜（`admUI`、`ADMF`），只給 `ADMIN_EMAILS` 裡的帳號（chouhug@gmail.com、yttanchen@gmail.com），本機打開檔案時也會出現。可以跳天色、開無敵、加速，測試很方便。

- **小遊戲的 2D 畫法**：共用 `tri`、`facets`（三角形漸層）、`ball`（多面球）、`hill`、`cloudOn`，靜態的圖一律用 `layer(名稱, 畫法, 寬, 高)` 存起來再貼。挖礦的明暗由 `mLight()` 一張小光圖疊上去，會發光的東西加進 `LT`。
- **介面配色**：全遊戲共用一套「深綠玻璃、奶油色字、金色重點」，寫在 `<style>` 最後面的「新介面」區塊，用 `--glass`、`--up`、`--gold` 這些變數。新面板請沿用變數，不要自己寫死顏色。標題用 Noto Serif TC，數字用 Barlow Semi Condensed。

## 測試

改完至少做到：

1. 在瀏覽器直接打開 `index.html`，開 DevTools console 確認沒有錯誤。
2. 手機尺寸（360×740、390×844）和桌機（1280×720 以上）都看一次：沒有捲動、文字沒有超出框、按鈕沒有擋住大樹。
3. 動到 3D 的話，WebGL 和 Canvas 2D 兩種模式都要看。用 headless Chrome 測時，可以把偵測軟體 GL 的那行和 `gqStep(raw)` 暫時拿掉，強制用最高畫質的 WebGL。
4. 動到數值的話，跑一遍從新存檔玩到後期的模擬，確認沒有 NaN、沒有爆掉。
5. 檢查語法：`npx eslint`（或至少用瀏覽器打開確認沒有 SyntaxError）。

如果能用 Playwright，建議寫腳本自動點過每個畫面並截圖，蒐集 `pageerror`。

## 不要做的事

- 不要拆成多檔案或加建置工具（webpack、npm 套件等），除非 Howard 同意。
- 不要改存檔 key `stackcash3`，也不要刪掉 `S` 裡已有的欄位（會讓玩家進度消失）。
- 不要把 Firebase 設定或管理員 email 換掉。
- 不要在 commit 裡放任何金鑰、密碼。Firebase 的前端設定本來就是公開的，這個可以留。
