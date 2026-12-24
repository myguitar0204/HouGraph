# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案性質

房屋平面圖繪圖工具：取代手工在方格紙上畫房屋平面圖並計算面積的工作。介面採左右分欄：左側是圖形範本按鈕與輸入欄位，右側是方格畫布。整個應用就是單一檔案 `index.html`（HTML + CSS + 原生 JS + SVG），沒有建置步驟、沒有外部依賴，UI 文字一律繁體中文。

**分支與部署**：`main` 是固定圖面、使用者自選比例的版本（下方「固定圖面」，由 `fixed-canvas` 合併而來），由 GitHub Pages 從 `main` 根目錄直接發佈，push 到 `main` 即更新線上版。舊的自動挑比例版本（無限畫布，列印時自動選 1:200／1:300／1:400）保留在 tag `v2-auto-scale`。`versions/` 存放各版的完整 `index.html`（`v1-auto-scale.html`、`v2-auto-scale.html` 取自同名 tag；v3.4.0 起每版一份 `房屋平面圖繪圖工具_v版本號_日期.html`，見下方版本資訊），只供參考與展示，不再維護；唯一改動是 `STORE` 改成各自的 localStorage key，避免在同一網域下與正式版互相覆蓋暫存。push 前先 `git fetch`：使用者會直接在 GitHub 網頁上改檔（例如 README），遠端可能多出 commit，要先 rebase。

**版本資訊**：`index.html` 開頭的 `VERSION`／`VERSION_DATE` 是唯一來源，顯示在左側面板最下方（`#verInfo`）。每次發佈到 `main` 前依 `CHANGELOG.md` 的規則升版號，並在 `CHANGELOG.md` 補一筆。升版後把當時的 `index.html` 另存為 `versions/房屋平面圖繪圖工具_v<版本號>_<VERSION_DATE 去掉連字號>.html`（例如 `房屋平面圖繪圖工具_v3.4.0_20261207.html`，使用者指定的檔名），唯一改動是 `STORE` 改成 `'hougraph-v<版本號>'`。改到使用者看得到的行為時，同步更新使用手冊 `manual.html`（使用者篇 §1–15、維護篇 §16）與 `README.md` 的功能列表。

**這是 Public repo**：清查單照片（`*.jpg`）、表單 PDF 與截圖（`截圖/`、`螢幕擷取畫面*.png`，可能含稅籍編號）只留在本機，已由 `.gitignore` 排除；`git add` 只加指定檔案，不用 `git add .`。不要把實際案件資料（稅籍編號、坐落地址）、機關內部路徑或作業細節寫進程式、範例或本檔。

## 執行與測試

- 使用：瀏覽器直接開啟 `index.html`。
- Playwright MCP 會擋 `file://`，測試時要先起本機伺服器（背景執行），再連到 `http://127.0.0.1:8765/index.html`（用 `localhost` 會連不上）：
  ```
  uv run python -m http.server 8765
  ```
- 也可以不起伺服器：用 Python Playwright（`uv run --with playwright python -I -X utf8 <腳本>`）直接開 `file:///C:/.../index.html`。頁面頂層的 `doc`、`view`、`render()` 等可在 `page.evaluate` 內直接存取。
- 沒有自動化測試，靠 Playwright 驗證。注意：
  - 用 `dispatchEvent(new PointerEvent(...))` 模擬拖曳會因 `setPointerCapture` 找不到 active pointer 而失敗，拖曳要用 `page.mouse`。
  - 目標元素必須在 viewport 內，滑鼠事件才會命中。
  - 屬性表單的按鈕（`#rotBtn`、`#vtxBtn` 等）在參數窗開啟時位於 `#popup`，否則在左側 `#props`；要測參數窗可用 `popup = id; select({kind:'shape', id})`。
  - 雙擊開參數窗後焦點會落在窗內輸入框，此時 `keydown` 不攔截，Delete／Esc 無效；測快捷鍵前先 `document.activeElement.blur()`。
  - 驗證面積要拿已知答案比對（例如 4.7×19 = 89.30），不能只看有沒有輸出。
  - 測完要刪掉 Playwright 在專案目錄產生的 `.playwright-mcp/`。

## 架構重點

**座標系**：文件內容一律用公尺（世界座標，y 軸朝下）。畫面轉換由 `view = {s, tx, ty}` 決定，`s` 是每公尺的像素數，`BASE = 40` 代表 100%；開啟與 ⟳ 重設時由 `fitView()` 讓整張圖面置中填滿畫布。拖曳以 0.1 m 吸附（`snap`）。

**固定圖面**：畫布不是無限延伸，而是一張固定的紙 `paper()`＝寬 `PAPER_C`（19）× 高 `PAPER_R`（17）個大格，從世界座標 (0,0) 起算。使用者在工具列選列印比例 1:N（`SCALES`：1:200～1:800 每 100 一級，存在 `doc.meta.scale`，預設 200），一大格 `cell()` = N/100 m，所以改比例會改變圖面代表的實際公尺數，紙上大小不變。
- 新增、複製、貼上、拖曳物件時由 `clampIn()` 推回圖面內（`objBox()` 對圖形四周多算 1.2 m，留給外側尺寸數字）；不規則形的頂點也限制在圖面內。頂點編輯與改比例不會自動搬移物件，超出時工具列 `#outWarn` 顯示警告。
- `clampView()` 在每次 `render()` 時限制平移，圖面不會被拖離畫面。
- 文字大小以 1:200 為基準，所有文字（圖形內文字、邊長數字、文字標註）與相關外框估算都乘上 `txtK()` = N/200，各比例印出來的字一樣大（圖形內 4.5 mm）。新增會畫文字或估算文字寬度的地方也要乘上它。

**圖形登錄表 `SHAPES`**：每種圖形定義 `fields`（輸入欄位，`[key, 顯示名稱, 預設值]`；顯示名稱可改，key 不可改，否則舊存檔讀不到）、`pts(p)`（頂點）、`dims(p)`（尺寸標示 `[起點, 終點, 數值]`）。
- 頂點必須是**畫面上的順時針**（shoelace 和為正）。`dimSVG()` 只畫數字（不畫尺寸線），放在行進方向的左手法線 `(dy, -dx)` 側，外推距離依文字半寬／半高計算；只有順時針時才會在圖形外側。不規則形（`poly`）完成繪製時，若方向相反會反轉。
- `geom(sh)` 先旋轉（總角度 = `rot` 0–3 × 90° + 選填的 `ang` 0–90°，順時針），再把外框左上角對齊到 `(sh.x, sh.y)`。面積與形心由 `centroid()`（shoelace）計算，所有圖形共用。
- 新增圖形種類只需加一筆登錄（範本按鈕由 `SHAPES` 自動產生，順序即登錄順序），在 `validate()` 補檢查條件，並在 `FORMULA` 補列印算式（沒補就只列面積）。左右鏡像的版本是各自一筆登錄（`rtrap`／`ltrap`、`tri`／`ltri`），不是用參數切換。
- `poly`（不規則形）與 `ortho`（直角不規則形）都以 `params.pts` 儲存、在畫布上逐點繪製，程式中以 `isFree(type)` 判斷，不會被 `toPoly()` 轉換。`ortho` 的每條邊必須水平或垂直：`drawPoint()` 一律鎖定水平/垂直，`orthoClose()` 在完成時補直角接回起點，頂點編輯走 `drag.ortho`（`'vertex'` 連動前後鄰點、`'edge'` 平移整條邊），放開時 `cleanPts()` 合併重疊與共線點；不允許刪除單一頂點。

**文件模型 `doc`**：
- `shapes: [{id, type, params, label, floor, fh, struct, x, y, rot, ang, lx, ly, tk, dk, hide}]`，`tk`／`dk` 是圖形內文字／邊長數字的縮放倍率（選填，1 不存），`hide` 是使用者刪除的文字代號（`label`／`floor`／`struct`／`area`／`fh`，或 `d`＋`dims` 索引；只影響顯示，不影響面積），`lx`／`ly` 是圖形內文字相對形心的偏移（m，選填，旋轉時跟著轉 90°），`struct` 為房屋構造代號（選填，選項見 `STRUCTS`，來源為附表二 PDF），畫布圖形內以 `C造` 顯示，`fh` 為樓高（m，選填），只在畫布圖形內以 `(H:3.2)` 顯示，`poly` 的 `params.pts` 是相對座標
- `texts: [{id, text, size, x, y}]`，`size` 為公尺
- `meta`（列印表頭，欄位見 `META`：`taxNo` 稅籍編號、`addr` 房屋坐落、`drawer` 繪製人員、`date` 繪製日期，都是自由文字；`scale` 列印比例）、`nextId`；`meta.adjCols = [{name, checks}]` 是「加減項目」表格的欄位（使用者自行新增，如 1A、1B），`checks` 為勾選的 `ADJ` 索引，最下列顯示 `R` + 勾選數 × 10。`ADJ` 只能在尾端新增，不可調整順序或刪除

存在 `localStorage` 的 `hougraph-v1`，左側面板寬度存在 `hougraph-v1-side`。JSON 存檔、開檔的格式也是 `doc`。

**狀態變更流程**：修改 `doc` 後要呼叫 `save()`。它同時負責寫入 localStorage 和推入復原快照（`history` 存的是 JSON 字串，最多 100 步）。拖曳過程中不呼叫，放開時才存。整份 `doc` 被替換時（復原、開檔、清空），要再呼叫 `renderMeta()` 與 `select()`。

**繪製方式**：`render()` 每次都以 `innerHTML` 整個重建畫布 SVG，`pointermove` 也一樣。因此：
- 不可依賴 SVG 子元素上的 `click`、`dblclick`，因為點擊目標會被替換掉。不規則形的「雙擊完成」是在 `pointerdown` 判斷「再點同一頂點」；雙擊圖形或文字則用 `lastTap`（400 ms）自行判斷，開啟參數窗。
- pointer capture 綁在 `#svg` 本身。
- `render()` 結尾會呼叫 `renderAreas()` 與 `placePopup()`，面積表與參數窗位置永遠和畫面同步。
- 線寬使用 `vector-effect="non-scaling-stroke"`；文字和格線的線寬則以世界單位換算（例如 `1 / s`）。
- 圖形內文字由 `shapeTextSVG()` 產生，包在 `<g data-label>` 內。圖形**已選取**時按住文字拖曳是 `drag.mode = 'label'`，只改 `lx`／`ly`；未選取時拖文字仍是移動圖形。屬性表單的「文字置中」清除偏移。內容依序為：標籤、卡序、`C造`、面積、`(H:)` 依序排列，沒填的略過，行距 1 m、字高 0.9 m。
- 畫面上的比例尺由 `render()` 用 `miniBarSVG()` 畫進工具列的 `#barBox`（「圖面 xx × xx m」右邊），不壓在畫布上；PNG 匯出用 `scaleBarSVG()` 放在圖面下方的 `BAR_H` 區；列印用 `miniBarSVG()` 放在標題列（見下方列印說明）。

**自由旋轉**：`setAngle(o, deg, base)` 以形心為中心旋轉，並連帶轉 `lx`／`ly`；拖曳把手（`rotOverlaySVG()`、`drag.mode = 'rotate'`）時 `base` 固定用起始狀態，避免誤差累積。斜角時 `x`／`y` 保留 4 位小數，轉回原角度才不會偏移。`setWorldPts()` 會把旋轉寫進頂點並將 `rot`／`ang` 歸零。`ortho` 帶 `ang` 時不再是水平垂直，頂點編輯以 `isOrtho()` 判斷，改走一般 `poly` 流程。

**點選文字刪除**（`activeN`）：已選取的圖形上點 `[data-note]`（圖形內文字或邊長數字）即設定 `activeN` 並顯示橘色，Delete 把代號加進 `hide`。選取中圖形的邊長數字由 `contentSVG()` 畫在最上層才點得到。頂點增減或反向會改變邊的索引，要呼叫 `showDims()` 清掉 `hide` 內的邊長代號。

**參數窗**（`popup`）：雙擊圖形或文字標註後在旁邊顯示的 `#popup`（`popup` 存物件 id，圖形與文字共用 `nextId` 所以不會撞號）。開啟時 `renderProps()` 把屬性表單畫進 `#popup` 而非左側 `#props`（兩處 id 相同，不可同時存在），關閉時 `placePopup()` 會清空它。左側「選取物件」區塊 `#propsSec` 只在有選取且參數窗未開啟時顯示，沒選取時整塊隱藏。頂點編輯由屬性表單的「編輯頂點」按鈕進入。文字標註的輸入框旁有 `arrowBtns()` 產生的箭頭按鈕，點擊時插入游標處並觸發 `input` 事件以沿用既有存檔流程。

**快捷鍵**（`document` 的 `keydown`，焦點在輸入框時一律不攔截）：Ctrl+Z 復原、Ctrl+C／V 複製貼上選取物件（`clip` 存複製當下的 JSON，每次貼上錯開 1 m）、Delete 刪除（有 `activeN` 時只刪該文字）、Esc 依序取消點選的文字／關閉參數窗／結束頂點編輯。

**頂點編輯**（`editing`、`activeV`）：
- 範本圖形拖曳頂點是**等比例縮放**：以離拖曳點最遠的頂點為錨點，所有 `params` 乘上同一倍率（滑鼠在「錨點→原頂點」方向的投影比例，下限 0.05），型別不變。
- 範本圖形只有在新增頂點（拖曳邊中點）或刪除頂點時，才由 `toPoly()` 轉成 `poly`。轉換時沿用 `geom()` 的頂點順序，把旋轉結果寫進世界座標並設 `rot = 0`，因此轉換前後的頂點索引一致。
- 拖曳結束時，若面積為 0 就還原；若方向變成逆時針，就反轉頂點順序。
- `select()` 選到其他物件時，會自動結束編輯。

**畫布模式提示列**：繪製不規則形（`drawing`）和頂點編輯（`editing`）共用同一個 `#drawHint`，由 `updateDrawHint()` 依狀態切換文字和顯示，`select()` 也會呼叫它。新增畫布模式時要接進這個函式，否則提示會殘留。

**已知限制**：沒有檢查多邊形的邊是否互相交叉。邊交叉的形狀（例如 8 字形）用 shoelace 算出的面積會是錯的。

**同一份繪圖碼三處共用**：`contentSVG()` 同時供畫面、PNG 匯出（`drawingSVG(b, 60, 'gx', cell())`，檔名為「稅籍編號_西元日期.png」，未填稅籍編號時只用日期）和 A4 列印（`buildPrint()`，呼叫 `drawingSVG(..., 'gp', cell(), false)` 不畫下方比例尺）使用。
- `gridDefs(s, id, g)` 的 pattern id 在同一份 HTML 內必須唯一：畫面用 `g`，列印用 `gp`。
- 列印版面依紙本房屋平面圖表單（範例掃描檔轉了 90°）轉正為 **A4 橫向**：`.sheet` 是 CSS grid，左欄標題列印稅籍編號（取代範例的「使用情形變更紀錄」），下方先放 `.pinfo`（房屋坐落、繪製日期，有填才印；`drawer` 不印），再放 `calcLinesHTML()` 算式（每個卡序一列：`卡序：算式 + 算式 = 面積`，矩形為長×寬）（`FORMULA` 依圖形型別，不規則形只列面積）與 `adjPrintHTML()` 加減項目表，右欄是「房屋平面圖」標題與圖面。列印＝畫布上的圖面原樣輸出：依使用者選的比例印出整張 19 × 17 cm 圖面，比例尺用 `miniBarSVG()` 放在「房屋平面圖」標題列右側（與工具列共用），置中於右欄；超出圖面的內容由 `clipPath` 裁掉。改 `.sheet` 尺寸時要確認右欄仍放得下。
- 方格（`gridDefs(s, id, g)`）一大格 `g` 公尺、分 5 小格，畫面、PNG、列印都傳 `cell()`，紙上一大格永遠是 1 cm（1:200 → 2 m，1:300 → 3 m，1:400 → 4 m … 1:800 → 8 m）。
- 每公尺的 CSS px 為 `1000 / N / MM_PER_PX`（`MM_PER_PX = 25.4/96`）。實際列印時縮放必須選 100%，比例尺才準確。

**內含圖形扣除**：`holeMap()` 找出每個圖形「直接」包住的圖形（A 的頂點與邊中點都在 B 內或邊上、A 的邊不穿出 B、且 A 面積較小），B 的淨面積 = 外框面積 − 這些內部圖形的外框面積（`holeSub()`）。前提是各樓層不會疊在同一位置畫（使用者確認過）；部分重疊視為拖拉疊到，不扣。圖形內文字、`areaGroups()`、屬性區、`calcLinesHTML()` 都用淨面積；凡是要顯示或加總面積的地方都要扣，不能直接用 `centroid().area`。

**面積分組**：`areaGroups()` 先依 `floor` 分組（`floor` 欄位在畫面上叫「卡序」，程式內名稱沿用 `floor` 以相容舊存檔），以數字感知排序（1F < 2F < 10F）。`areaGroups()` 內部仍依 `label` 細分 `rows`，但面積表與列印算式都是**每個卡序一列**，不顯示標籤。

**CSS**：新增 class 前先搜尋是否撞名。曾發生面積表的 `.sub` 套到頁首副標題樣式的情況。
