*EarthImager 2D · MSM 格式規範 v1.0*

# MSM → cell-centered.json<br>⇄ node-element.json

MSM 是第三方程式產生的展示用點檔，規則格點時共有 `(ny+2)×(nx+2)` 個點；每行在 `x, y` 之後有**兩個數值欄位**：電阻率 `log10(Ω·m)` 與欄位標籤為 `QCV_in_log10[%]` 的值。**一次只考慮一個欄位**：選第 1、2、3 欄時 `value_field` 是 `resistivity_log10`；選第 1、2、4 欄時 `value_field` 是 `qcv`。兩種都存成 `cell-centered.json ⇄ node-element.json`，以 `value_field` 區分；兩欄絕不混在同一份 JSON 裡。

`選 1,2,3：電阻率 log10(Ω·m)`　`選 1,2,4：QCV（欄位標籤 QCV_in_log10[%]）`　`規則格點時共用 columns_x、rows_y`　`cell-centered.json ⇄ node-element.json`　`一次只選一個欄位`

---

**章節導覽**

- [01 規範總覽：一份模型，三種寫法(一次只選一個欄位)](#01-規範總覽一份模型三種寫法一次只選一個欄位)
- [02 小尺寸網格：2×2 元素 → 3×3 節點 → 4×4 MSM](#02-小尺寸網格22-元素--33-節點--44-msm)
- [03 MSM 的結構：四個欄位與列優先（row-major）順序](#03-msm-的結構四個欄位與列優先row-major順序)
- [04 座標重建規則：MSM 格心 → 節點](#04-座標重建規則msm-格心--節點)
- [05 cell-centered.json：MSM 選定一個欄位的完整 JSON 對應](#05-cell-centeredjsonmsm-選定一個欄位的完整-json-對應)
- [06 node-element.json：節點 + 元素的塊狀模型](#06-node-elementjson節點--元素的塊狀模型)
- [07 轉換演算法：MSM → cell-centered.json ⇄ node-element.json](#07-轉換演算法msm--cell-centeredjson--node-elementjson)
- [08 實際檔案：00 資料夾的 median MSM](#08-實際檔案00-資料夾的-median-msm)
- [09 無損驗證與不採用的做法](#09-無損驗證與不採用的做法)

---

## 01 規範總覽：一份模型，三種寫法(一次只選一個欄位)

> [!TIP]
> **核心：**MSM 每行有四個欄位：`x`、`y`、`resistivity_log10`、`qcv`。**一次只考慮一個欄位**，選好後存成 `cell-centered.json ⇄ node-element.json`：<br>• **選第 1、2、3 欄**（`x, y, log10(Ω·m)`）→ `value_field` 是 `resistivity_log10`，單位 `log10(ohm.m)`。<br>• **選第 1、2、4 欄**（`x, y, QCV`）→ `value_field` 是 `qcv`，單位 `%`（欄位標籤 `QCV_in_log10[%]`）；畫 QCV 圖。<br>兩份 JSON 分開存檔、以 `value_field` 區分；**一份 JSON 裡只有一個數值欄位**，不把第 3、4 欄放進同一份，也不相加、不平均。

> [!WARNING]
> **先定義 `nx`、`ny`：兩者都是「元素」的數量**，不是節點數，也不是 MSM 的欄列數。<br>`nx` = 水平方向的**元素欄數**；`ny` = 垂直方向的**元素列數**。<br>當 MSM 是規則格點時：**MSM 行數 = `(ny+2) × (nx+2)`**，其中 `ny × nx` 是內部元素數、`(ny+1) × (nx+1)` 是節點數。例如 `nx = 140`、`ny = 19` 時，MSM 就是 `21 × 142 = 2,982` 行。<br>若 MSM 不是規則格點（例如 `00` 資料夾的 median 檔是 2,860 個實際資料點），就沒有 `nx`、`ny` 的格點關係，只當成點清單直接繪圖，不套用下面的 cell-centered／node-element 轉換。

**來源 · 四個欄位**

### MSM

每行 `x, y, log10ρ, QCV`；規則格點時是 `(ny+2)×(nx+2)` 點陣，列優先（row-major）。

**一次只選一個欄位**

→選 1,2,3<br>或 1,2,4<br>一次一個欄位

**完整 JSON · 單一數值欄位**

### cell-centered.json

位置與 MSM 相同；`value_field` 指明放的是 `resistivity_log10` 或 `qcv`。含外框與外圈值。

**畫內插圖**

⇄座標互轉<br>+ 可選 msm\_frame

**模型 JSON · 單一數值欄位**

### node-element.json

節點 `(nx+1)×(ny+1)`；元素 `ny×nx`；`elements.value_field` 放同一個值。

**畫塊狀圖**

| 格式 | 用途 | 位置數／行數 | 數值欄位 | 單位 |
| --- | --- | --- | --- | --- |
| **MSM** | 第三方程式展示點檔；同時帶電阻率 log10 與 QCV | 規則格點 `(ny+2)×(nx+2)`；否則 `N` 點 | 2 欄：第 3 欄 `resistivity_log10`、第 4 欄 `qcv` | 第 3 欄 `log10(Ω·m)`；第 4 欄 `%` |
| **cell-centered.json**<br>（選 1,2,3） | 畫內插圖 | (ny+2)×(nx+2) | `resistivity_log10`（單一矩陣） | `log10(Ω·m)` |
| **node-element.json**<br>（選 1,2,3） | 畫電阻率塊狀圖 | (nx+1)×(ny+1) | ny×nx `resistivity_log10` | `log10(Ω·m)` |
| **cell-centered.json**<br>（選 1,2,4） | 畫 QCV 內插圖 | (ny+2)×(nx+2) | `qcv`（單一矩陣） | `%` |
| **node-element.json**<br>（選 1,2,4） | 畫 QCV 塊狀圖 | (nx+1)×(ny+1) | ny×nx `qcv` | `%` |

**Rule 1 · 選欄**

### 一次只選一個

選第 1、2、3 欄或第 1、2、4 欄；選好後存成 `cell-centered.json` 與 `node-element.json`，用 `value_field` 標明這份放的是哪個欄位。不同欄位分開存檔，不混在同一份檔案。

**Rule 2 · 座標**

### 座標照抄

MSM 的 `x`、`y` 照原寫法抄成文字（例如 `0.000000` → `"0.000000"`），不重新計算。規則格點時，同一欄共用一個 `columns_x`、每一列由 `rows_y` 記錄；與 `node-element` 互轉時用第 04 節的座標公式。

**Rule 3 · 數值與單位**

### 只抄不換算

選第 3 欄時是 `log10(Ω·m)`，JSON 裡仍是 log10 字串；要線性值時才在繪圖前做 `10 ** v`。選第 4 欄時欄位標籤是 `QCV_in_log10[%]`、單位 `%`，數值直接抄用，不做 `10^q`；QCV 的計算定義檔案沒有寫明，本規範不自行推測。MSM 怎樣寫，JSON 就怎樣存，格式記在 `print_format`。

> [!NOTE]
> **唯一規則：MSM 怎樣寫，JSON 就怎樣存。**轉成 `cell-centered.json` 時，選第 3 欄就檢查座標（x、y）與第 3 欄的寫法，記在 `print_format.coordinates`、`print_format.resistivity_log10`；選第 4 欄就檢查座標與第 4 欄，記在 `print_format.coordinates`、`print_format.qcv`。

---

## 02 小尺寸網格：2×2 元素 → 3×3 節點 → 4×4 MSM

為了看清楚資料長什麼樣子，用一個小網格：水平 2 個元素、垂直 2 個元素，即 `nx = 2`（元素欄數）、`ny = 2`（元素列數）；節點 X 為 `0, 5, 10`，地表為 `T(x) = 100 + 2x`。MSM 是 **4 欄 × 4 列**（`(ny+2)×(nx+2) = 16` 個點）：欄 0 與欄 3 是左右邊界，列 0 與列 3 是上下外框，中間 2×2 才是內部格心。每行有 `x, y` 與兩個數值欄位。

![小網格示意圖：3×3 節點、2×2 元素、4×4 MSM 點](md-assets/msm-small-grid.svg)

圖 1：實線是 3×3 節點網格、4 個淺藍四邊形是 2×2 元素；藍色實心圓是 4 個內部格心，橘色空心方框是 12 個外框點。MSM 的 16 行就對應這些位置；每個位置除了 `x, y`，另外帶「電阻率 log10」與「QCV」兩個數值。示意圖把內部藍點畫在格子中央附近；實際 Y 是左側節點柱的上下中點，如虛線所示。

- ● 節點（9 個）
- ◉ 內部格心（2×2＝4 個）
- ○ 外框（12 個）

**MSM**

### 16 行 × 4 欄

每行 `x, y, log10(Ω·m), QCV%`。每點的兩個數值是 MSM 自己的展示資料。

**cell-centered.json**

### 各放一個 4×4 數值矩陣

選 1,2,3 放 `resistivity_log10`；選 1,2,4 放 `qcv`。兩份 JSON 共用同一組 `columns_x`、`rows_y`，分開存檔，檔名由使用者決定；讀檔的人從 `value_field` 與 `units` 就能明確知道是哪個欄位與單位。

**⇄ node-element.json**

### 節點 3×3、元素 2×2

選 1,2,3 時 `elements.resistivity_log10`、選 1,2,4 時 `elements.qcv`，各自是 2×2 字串矩陣；座標互轉公式見第 04 節。

| 項目 | 小例子（nx=2, ny=2） | E1（nx=140, ny=19） | 00 資料夾 median 檔 |
| --- | --- | --- | --- |
| 位置數／行數 | 4 × 4（16 行） | 21 × 142（2,982 行） | 2,860 行（非規則格點） |
| 每行欄位 | 4 欄，逗號分隔 | 4 欄（分隔符依工具輸出） | 4 欄，逗號分隔 |
| 座標來源 | 規則格點座標 | 規則格點座標 | 實際資料點座標 |
| 內部點 | 2 × 2（4 個） | 19 × 140（2,660 個） | 無格點內外之分 |
| 外框點 | 12 個 | 322 個 | 無格點內外之分 |

---

## 03 MSM 的結構：四個欄位與列優先（row-major）順序

規則格點的 MSM 是一個 `(ny+2) × (nx+2)` 的矩形點陣（`nx`、`ny` 是元素欄數、列數）：**去掉最上面一列、最下面一列、最左邊一欄、最右邊一欄，剩下的 `ny × nx` 才是內部格心位置。**其餘都是外框。每行依序是 `x`、`y`、第 3 欄、第 4 欄。

這裡的 **列（row）** 是水平的橫排，**欄（col）** 是垂直的直排。所謂**列優先（row-major）**就是：**先從左到右走完同一列的所有欄，再換下一列**；不是先往下走完同一欄。每行四個值依序是 `x`、`y`、`resistivity_log10`、`qcv`。

> [!NOTE]
> **外框（frame）：**<br>• `row 0`：上邊界外框；在欄位 X 上取樣，水平編碼上邊界節點。<br>• `row ny+1`：下邊界外框；同樣水平編碼下邊界節點。<br>• `col 0`、`col nx+1`：左右邊界欄；X 是左右邊界節點。<br>• 內部列（`row 1..ny`）的 `col nx+1` 帶有最右節點柱的上下中點；`col 0` 的 Y 等於 `col 1`。<br>• 外框的數值仍然是展示值（log10 電阻率與 QCV），不是塊狀模型的元素值；本規範只抄不算。

> [!TIP]
> **內部（2×2 範圍）：** `row 1..ny`、`col 1..nx`。<br>每一點對應一個元素（`er = 0..ny−1`、`ec = 0..nx−1`）：<br>• `X = (node_x[ec] + node_x[ec+1]) / 2`：左右節點的中點。<br>• `Y = (node_y[er][ec] + node_y[er+1][ec]) / 2`：**左側節點柱**的上下中點。<br>• 第 3 欄與第 4 欄各自是這個位置的兩個數值，彼此獨立。

對應到索引就是：`columns_x[ec+1]`、`rows_y[er+1][ec+1]`、`resistivity_log10[er+1][ec+1]`、`qcv[er+1][ec+1]`。注意 `Y` 不是四角平均，格心不一定落在四邊形的幾何中心；這是 DAT／MSM 共用的既有定義。

### 列印順序：列優先（row-major）

| | col 0 | col 1 | col 2 | col 3 |
| --- | --- | --- | --- | --- |
| row 0 | 1 | 2 | 3 | 4 |
| row 1 | 5 | 6 | 7 | 8 |
| row 2 | 9 | 10 | 11 | 12 |
| row 3 | 13 | 14 | 15 | 16 |

檔案不是逐欄，而是**先從 row 0 的 col 0 → col 3，再換 row 1**，一路到 row 3。每行一組 `x y 電阻率(log10) QCV(%)`。點格子可對照下方表格。

### 用簡單程式碼描述這份小 MSM 的儲存順序

```python
# MSM 欄位的 X：左邊界、兩個元素中心、右邊界
columns_x = ["0.0000", "2.5000", "7.5000", "10.0000"]
# rows_y[row][col]、resistivity_log10[row][col]、qcv[row][col] 為 4×4（此處省略內容）
# 列印時：列優先（row-major）＝先列 row、再欄 col，同一列由左到右走完再換下一列
for row in range(4):
    for col in range(4):
        write_line(",".join([
            columns_x[col],
            rows_y[row][col],
            resistivity_log10[row][col],
            qcv[row][col],
        ]))

# 檔案順序 = (r0c0) (r0c1) (r0c2) (r0c3)
#            (r1c0) (r1c1) ... (r3c3)
```

### 小範例的 16 行 MSM：四個欄位與角色

下表就是這個小網格的 MSM 完整內容（示意值），順序即列優先（row-major：先走完同一列，再換下一列）。**內部** 只有 4 個，是內部格心；**外框** 有 12 個，是外框展示點。第 3 欄的 log10 值是從線性電阻率小範例的 V 換算（`log10(V)`）並印成 6 位小數；第 4 欄 QCV 是示意值，不是計算出來的。轉成 `cell-centered.json` 時，選第 3 欄的檔案保存 x、y、第 3 欄，選第 4 欄的檔案保存 x、y、第 4 欄；表格中的字串就是各自會保存的內容。

| MSM 行號 | (row, col) | x | y | resistivity\_log10 | qcv（%） | 角色 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | r0 c0 | 0.0000 | 100.0000 | 1.397940 | 1.200000 | **外框** 左上角 |
| 2 | r0 c1 | 2.5000 | 105.0000 | 1.698970 | 1.500000 | **外框** 上邊界 |
| 3 | r0 c2 | 7.5000 | 115.0000 | 2.301030 | 0.800000 | **外框** 上邊界 |
| 4 | r0 c3 | 10.0000 | 120.0000 | 2.602060 | 0.600000 | **外框** 右上角 |
| 5 | r1 c0 | 0.0000 | 97.0000 | 1.698970 | 1.400000 | **外框** 左邊界（Y = col1） |
| 6 | r1 c1 | 2.5000 | 97.0000 | 2.000000 | 2.000000 | **內部** 元素 (0,0) |
| 7 | r1 c2 | 7.5000 | 106.5000 | 2.602060 | 1.100000 | **內部** 元素 (1,0) |
| 8 | r1 c3 | 10.0000 | 116.0000 | 2.903090 | 0.900000 | **外框** 右邊界 |
| 9 | r2 c0 | 0.0000 | 91.0000 | 2.301030 | 0.700000 | **外框** 左邊界（Y = col1） |
| 10 | r2 c1 | 2.5000 | 91.0000 | 2.602060 | 1.300000 | **內部** 元素 (0,1) |
| 11 | r2 c2 | 7.5000 | 99.5000 | 3.204120 | 2.400000 | **內部** 元素 (1,1) |
| 12 | r2 c3 | 10.0000 | 108.0000 | 3.505150 | 1.600000 | **外框** 右邊界 |
| 13 | r3 c0 | 0.0000 | 88.0000 | 2.602060 | 0.500000 | **外框** 左下角 |
| 14 | r3 c1 | 2.5000 | 92.0000 | 2.903090 | 0.900000 | **外框** 下邊界 |
| 15 | r3 c2 | 7.5000 | 100.0000 | 3.505150 | 1.200000 | **外框** 下邊界 |
| 16 | r3 c3 | 10.0000 | 104.0000 | 3.806180 | 2.800000 | **外框** 右下角 |

把第 3 欄換回線性值：`10^1.397940 = 25 Ω·m`、`10^2.000000 = 100 Ω·m`、`10^3.806180 = 6,400 Ω·m`，正好是線性電阻率小範例的 V。第 4 欄 `2.000000` 代表 2.00%，不是 `10² = 100%`。

---

## 04 座標重建規則：MSM 格心 → 節點

這一節只做一件事：從 `cell-centered.json`（MSM）解出 `node-element.json` 的核心座標。MSM 的數值欄位（第 3 欄 `resistivity_log10` 或第 4 欄 `qcv`）不參與座標反推；只抄用所選欄位的內部格心值。

先把節點分兩類：**邊界節點由外框資料解出，不從元素格心反推**；只有**被夾在上下邊界之間的內部節點**才用格心反推。X 方向也一樣：左右邊界節點直接取，只有中間的內部 X 節點需要反推。前提是 MSM 為規則格點；`00` 資料夾的 median 檔是不規則點清單，不套用本節。

> [!NOTE]
> **先認識變數：** `nx` = 水平元素欄數、`ny` = 垂直元素列數（皆為元素數量，不是節點數）；<br>`columns_x[col]` 是 MSM（及 `cell-centered.json`）第 col 欄的 X（共 `nx+2` 欄，`col = 0..nx+1`）；<br>`rows_y[row][col]` 是 MSM 第 row 列、第 col 欄的 Y（共 `ny+2` 列，`row = 0..ny+1`）；<br>`node_x[i]` 是第 i 個 X 節點（共 `nx+1` 個，`i = 0..nx`）；<br>`node_y[layer][i]` 是第 i 條節點柱、由地表往下數第 layer 層的節點 Y（共 `ny+1` 層，`layer 0` 是地表，`layer ny` 是底界）。

| 類別 | 節點 | 怎麼來 | 是否用「元素格心」反推 |
| --- | --- | --- | --- |
| **邊界節點** | 上邊界：`node_y[0][i]`<br>下邊界：`node_y[ny][i]`<br>左／右邊界：`node_x[0]`、`node_x[nx]` | **由邊界資料取得：**左／右 X 直接取 `columns_x` 端點；上下邊界 Y 由 `row 0`／`row ny+1` 水平解碼。 | **不用** |
| **內部節點** | Y：`node_y[1..ny−1][i]`<br>X：`node_x[1..nx−1]` | 由元素格心（中點）反推 | **使用** |

**X 節點：端點取，內部反推**

```text
node_x[0]  = columns_x[0]        # 左邊界（取）
node_x[nx] = columns_x[nx + 1]   # 右邊界（取）

# 只有內部 X 節點反推：i = 1..nx-1
node_x[i] = 2 * columns_x[i] - node_x[i - 1]
```

`columns_x[i]` 是 `node_x[i-1]` 與 `node_x[i]` 的中點，所以「右節點 = 2 × 中點 − 左節點」。`columns_x[nx]` 與右邊界 `node_x[nx]` 用來檢查閉合。

**Y 節點：上下邊界取，內部反推**

```text
# A. 上邊界：水平解碼 row 0
surface[0]  = rows_y[0][0]
surface[i]  = 2 * rows_y[0][i] - surface[i - 1]   # i=1..nx-1
surface[nx] = rows_y[0][nx + 1]

# B. 下邊界：同一公式套在 rows_y[ny + 1]
#    bottom[0] = rows_y[ny+1][0]
#    bottom[i] = 2 * rows_y[ny+1][i] - bottom[i - 1]
#    bottom[nx] = rows_y[ny+1][nx + 1]

node_y[0]  = surface
node_y[ny] = bottom

# C. 只有內部層反推：r = 1..ny-1，i = 0..nx
#    rows_y[r][i + 1] 是格心左側「左上」與「左下」的中點
left_top    = node_y[r - 1][i]
left_bottom = 2 * rows_y[r][i + 1] - left_top
node_y[r][i] = left_bottom
```

`rows_y[r][i+1]` 是格心左側「左上節點」與「左下節點」的中點。已知左上、求左下：**左下節點 = 2 × MSM 格心 − 左上節點**。

欄位對應：節點欄 `i = 0..nx−1` 使用 `rows_y[row][i+1]`；最右節點欄 `i = nx` 使用最右欄 `col nx+1`。**MSM 的 `col c`（`c = 1..nx+1`）的 Y 值，對應「左側節點欄 `i = c−1`」的上下中點**；`col 0` 是左邊界外框，內部列的 Y 與 `col 1` 相同，不參與反推。

> [!TIP]
> **以 E1 為例（ny = 19 個元素列）：**節點層共有 0..19。第 0 層（地表）由 `row 0` 水平解碼，第 19 層（底界）由 `row 20` 水平解碼；真正需要由格心反推的只有 **第 1..18 層**。第 19 列格心是最後一列元素；若要求與原始 MSM 逐位相同，它的原值與外框原值收在 `msm_frame`。

### 小例子套用一次：X 與 Y 各推一個節點

MSM：`columns_x = [0, 2.5, 7.5, 10]`，上邊界列 `rows_y[0] = [100, 105, 115, 120]`，下邊界列 `rows_y[3] = [88, 92, 100, 104]`，內部 `rows_y[1][2] = 106.5`。

```text
# X：端點取，中間反推
node_x[0] = columns_x[0] = 0
node_x[2] = columns_x[3] = 10
node_x[1] = 2 × columns_x[1] − node_x[0] = 2 × 2.5 − 0 = 5

# Y 上邊界：端點取，中間反推
node_y[0][0] = rows_y[0][0] = 100
node_y[0][2] = rows_y[0][3] = 120
node_y[0][1] = 2 × rows_y[0][1] − node_y[0][0] = 2 × 105 − 100 = 110

# Y 下邊界：同一公式套在 rows_y[3]
node_y[2] = [88, 2 × 92 − 88, 104] = [88, 96, 104]

# Y 內部層：左下節點 = 2 × 格心 − 左上節點
node_y[1][1] = 2 × rows_y[1][2] − node_y[0][1] = 2 × 106.5 − 110 = 103
```

結果：節點 X `[0, 5, 10]`、節點 Y `[[100, 110, 120], [94, 103, 112], [88, 96, 104]]`。其餘內部節點用同一條公式依序往下推。

> [!TIP]
> **反推後再正推為何回到原值：**由 `rows_y[r][i+1]` 反推的節點一定滿足 `node_y[r-1][i] + node_y[r][i] = 2 × rows_y[r][i+1]`，所以取中點後剛好等於原格心；X 方向相同。因此 **MSM 格心 → 節點 → MSM 格心** 在內部逐位相同。

---

## 05 cell-centered.json：MSM 選定一個欄位的完整 JSON 對應

選好欄位後，`cell-centered.json` 就是 MSM 的逐點抄寫版：**位置總數與數值總數相同，都是 `(ny+2)×(nx+2)`**，包含外框與外圈展示值。選第 1、2、3 欄時數值欄位是 `resistivity_log10`（`log10(Ω·m)`）；選第 1、2、4 欄時是 `qcv`（`%`）。**一份檔案只有一個數值欄位**，用 `value_field` 指明欄位名稱、用 `units` 指明單位；檔名由使用者決定，讀檔的人看這兩個欄位就知道內容。`columns_x`、`rows_y` 就是 MSM 的座標。

| 欄位 | 形狀／型別 | 說明 |
| --- | --- | --- |
| `format`、`version` | 字串 | `"earthimager2d.cell-centered"`、`"1.0"`，用於識別格式 |
| `units` | 物件 | 選 1,2,3：`{"length":"m","resistivity_log10":"log10(ohm.m)"}`；選 1,2,4：`{"length":"m","qcv":"%"}`。讀檔的人直接由此得知單位 |
| `value_field` | 字串 | `"resistivity_log10"`（選 1,2,3）或 `"qcv"`（選 1,2,4）；這份 JSON 只有這個數值欄位，欄位名稱與它相同 |
| `grid` | `nx, ny, cols, rows` | `nx` = 元素欄數、`ny` = 元素列數；`cols = nx+2`、`rows = ny+2` |
| `order` | 字串 | `"row-major"`：列優先，先從左到右走完同一列（`col 0→nx+1`），再換下一列（`row 0→ny+1`）；與 MSM 列印順序相同 |
| `print_format` | 物件 | 從 MSM 實際寫法檢查出來的列印規範：`coordinates` 與數值欄位（`resistivity_log10` 或 `qcv`）各自有 `notation` 與 `decimals`。小範例：座標 `fixed / 4`、數值 `fixed / 6` |
| `columns_x` | 長度 `cols` 的字串陣列 | 每一欄的 X；**同一欄的所有列共用這個 X** |
| `rows_y` | `rows × cols` 字串矩陣 | 每一點的 Y；`rows_y[row][col]` |
| `resistivity_log10`<br>或 `qcv` | `rows × cols` 字串矩陣 | 選 1,2,3 時是 `resistivity_log10`（第 3 欄，`log10(Ω·m)`）；選 1,2,4 時是 `qcv`（第 4 欄，`%`）。**直接抄 MSM 字串**，不重新格式化、不換成線性、不做 `10^q` |

### cell-centered.json（選 1,2,3 欄）

```json
{
  "format": "earthimager2d.cell-centered",
  "version": "1.0",
  "units": { "length": "m", "resistivity_log10": "log10(ohm.m)" },
  "value_field": "resistivity_log10",
  "grid": { "nx": 2, "ny": 2, "cols": 4, "rows": 4 },
  "order": "row-major",
  "print_format": {
    "coordinates": { "notation": "fixed", "decimals": 4 },
    "resistivity_log10": { "notation": "fixed", "decimals": 6 }
  },
  "columns_x": ["0.0000", "2.5000", "7.5000", "10.0000"],
  "rows_y": [
    ["100.0000", "105.0000", "115.0000", "120.0000"],
    ["97.0000", "97.0000", "106.5000", "116.0000"],
    ["91.0000", "91.0000", "99.5000", "108.0000"],
    ["88.0000", "92.0000", "100.0000", "104.0000"]
  ],
  "resistivity_log10": [
    ["1.397940", "1.698970", "2.301030", "2.602060"],
    ["1.698970", "2.000000", "2.602060", "2.903090"],
    ["2.301030", "2.602060", "3.204120", "3.505150"],
    ["2.602060", "2.903090", "3.505150", "3.806180"]
  ]
}
```

### cell-centered.json（選 1,2,4 欄）

```json
{
  "format": "earthimager2d.cell-centered",
  "version": "1.0",
  "units": { "length": "m", "qcv": "%" },
  "value_field": "qcv",
  "grid": { "nx": 2, "ny": 2, "cols": 4, "rows": 4 },
  "order": "row-major",
  "print_format": {
    "coordinates": { "notation": "fixed", "decimals": 4 },
    "qcv": { "notation": "fixed", "decimals": 6 }
  },
  "columns_x": ["0.0000", "2.5000", "7.5000", "10.0000"],
  "rows_y": [
    ["100.0000", "105.0000", "115.0000", "120.0000"],
    ["97.0000", "97.0000", "106.5000", "116.0000"],
    ["91.0000", "91.0000", "99.5000", "108.0000"],
    ["88.0000", "92.0000", "100.0000", "104.0000"]
  ],
  "qcv": [
    ["1.200000", "1.500000", "0.800000", "0.600000"],
    ["1.400000", "2.000000", "1.100000", "0.900000"],
    ["0.700000", "1.300000", "2.400000", "1.600000"],
    ["0.500000", "0.900000", "1.200000", "2.800000"]
  ]
}
```

### HTML + JS：用 cell-centered.json 準備畫內插圖

```javascript
const cc = JSON.parse(ccText);        // cell-centered.json；由 value_field 判斷欄位
const field = cc.value_field;         // "resistivity_log10" 或 "qcv"
const points = [];
for (let row = 0; row < cc.grid.rows; row++) {
  for (let col = 0; col < cc.grid.cols; col++) {
    const raw = cc[field][row][col];
    points.push({
      x: Number(cc.columns_x[col]),
      y: Number(cc.rows_y[row][col]),
      value: Number(raw),             // resistivity_log10：log10(Ω·m)；qcv：%
      linear: field === "resistivity_log10"
        ? Math.pow(10, Number(raw))   // 只有 resistivity_log10 需要線性值時才換算
        : null,
      isFrame: row === 0 || row === cc.grid.rows - 1
            || col === 0 || col === cc.grid.cols - 1
    });
  }
}
// points 可直接交給內插 / 等值線 / 色階繪圖程式；
// 一份 JSON 只有一種 value，不會同時出現電阻率與 QCV
```

### 欄位與單位

> [!NOTE]
> 數值欄位是 `resistivity_log10`（log10(Ω·m)）或 `qcv`（%），由 `value_field` 與 `units` 標明。

> [!WARNING]
> **不要把 `resistivity_log10` 改名成 `resistivity`。**欄位名稱要跟單位一致：log10 就用 `resistivity_log10`，百分比就用 `qcv`。

MSM 不是規則格點時（例如 00 median 檔），沒有 `nx`、`ny`，不產生這種 `cell-centered.json`，直接以點資料繪圖。

---

## 06 node-element.json：節點 + 元素的塊狀模型

`node-element.json` 描述真正的塊狀模型：**節點位置有 `(nx+1)×(ny+1)` 個，元素數值只有 `ny×nx` 個**，兩者數量不同。一份 node-element.json 只放一個數值欄位：`elements.resistivity_log10`（選 1,2,3；log10(Ω·m)）或 `elements.qcv`（選 1,2,4；%），由 `value_field` 標明，單位記在 `units`；檔名由使用者決定。必要核心欄位已足夠畫塊狀圖；另提供**可選的 `msm_frame`**，專門多存「為了無損轉回該欄的 cell-centered.json／三欄 MSM」所需的外框與閉合資料。

**必要核心** **畫塊狀圖**

### `nodes` + `elements`

節點 X 一維、節點 Y 二維；元素數值二維（`resistivity_log10` 或 `qcv`）。由同欄位的 cell-centered 內部格心轉換而來。

**可選** **只為無損回寫**

### `msm_frame`

保存原始欄位 X、上下外框列、最後元素列與外圈數值。畫圖程式可完全忽略。

**元素數值**

### 直接抄，不重算

選 1,2,3：`elements.resistivity_log10[er][ec]` = `cell-centered.json` 的 `resistivity_log10[er+1][ec+1]`；選 1,2,4：`elements.qcv[er][ec]` = `qcv[er+1][ec+1]`。字串都照抄。

### node-element.json 必要核心（選 1,2,3 欄）

```json
{
  "format": "earthimager2d.node-element",
  "version": "1.0",
  "units": { "length": "m", "resistivity_log10": "log10(ohm.m)" },
  "value_field": "resistivity_log10",
  "grid": { "nx": 2, "ny": 2 },
  "print_format": {
    "coordinates": { "notation": "fixed", "decimals": 4 },
    "resistivity_log10": { "notation": "fixed", "decimals": 6 }
  },
  "nodes": {
    "x": ["0.0000", "5.0000", "10.0000"],
    "y": [
      ["100.0000", "110.0000", "120.0000"],
      ["94.0000", "103.0000", "112.0000"],
      ["88.0000", "96.0000", "104.0000"]
    ]
  },
  "elements": {
    "resistivity_log10": [
      ["2.000000", "2.602060"],
      ["2.602060", "3.204120"]
    ]
  }
}
```

### node-element.json 必要核心（選 1,2,4 欄）

```json
{
  "format": "earthimager2d.node-element",
  "version": "1.0",
  "units": { "length": "m", "qcv": "%" },
  "value_field": "qcv",
  "grid": { "nx": 2, "ny": 2 },
  "print_format": {
    "coordinates": { "notation": "fixed", "decimals": 4 },
    "qcv": { "notation": "fixed", "decimals": 6 }
  },
  "nodes": {
    "x": ["0.0000", "5.0000", "10.0000"],
    "y": [
      ["100.0000", "110.0000", "120.0000"],
      ["94.0000", "103.0000", "112.0000"],
      ["88.0000", "96.0000", "104.0000"]
    ]
  },
  "elements": {
    "qcv": [
      ["2.000000", "1.100000"],
      ["1.300000", "2.400000"]
    ]
  }
}
```

> [!NOTE]
> **座標部分：**兩種欄位的節點 X、節點 Y 都由同一組 `columns_x`、`rows_y` 依第 04 節的公式反推而來；只有 `elements` 裡的數值欄位與單位不同。`msm_frame` 裡的 `outer_values` 也跟著所選欄位：選第 3 欄是外圈的 log10 電阻率，選第 4 欄是外圈的 QCV。

### 可選 `msm_frame`：外圈 log10 電阻率（選 1,2,3）

```json
{
  "msm_frame": {
    "note": "可選；只為逐位還原 cell-centered.json 與三欄 MSM（x, y, resistivity_log10）。畫塊狀圖不需要。",
    "value_field": "resistivity_log10",
    "columns_x": ["0.0000", "2.5000", "7.5000", "10.0000"],
    "top_row_y": ["100.0000", "105.0000", "115.0000", "120.0000"],
    "bottom_row_y": ["88.0000", "92.0000", "100.0000", "104.0000"],
    "last_element_row_y": ["91.0000", "91.0000", "99.5000", "108.0000"],
    "outer_values": [
      ["1.397940", "1.698970", "2.301030", "2.602060"],
      ["1.698970", null, null, "2.903090"],
      ["2.301030", null, null, "3.505150"],
      ["2.602060", "2.903090", "3.505150", "3.806180"]
    ]
  }
}
```

### 可選 `msm_frame`：外圈 QCV（選 1,2,4）

```json
{
  "msm_frame": {
    "note": "可選；只為逐位還原 cell-centered.json 與三欄 MSM（x, y, qcv）。畫塊狀圖不需要。",
    "value_field": "qcv",
    "columns_x": ["0.0000", "2.5000", "7.5000", "10.0000"],
    "top_row_y": ["100.0000", "105.0000", "115.0000", "120.0000"],
    "bottom_row_y": ["88.0000", "92.0000", "100.0000", "104.0000"],
    "last_element_row_y": ["91.0000", "91.0000", "99.5000", "108.0000"],
    "outer_values": [
      ["1.200000", "1.500000", "0.800000", "0.600000"],
      ["1.400000", null, null, "0.900000"],
      ["0.700000", null, null, "1.600000"],
      ["0.500000", "0.900000", "1.200000", "2.800000"]
    ]
  }
}
```

| 欄位 | 形狀 | 必要性 | 用途 |
| --- | --- | --- | --- |
| `format`、`version`、`units` | 中繼資料 | **必要** | 格式識別與單位（`log10(ohm.m)` 或 `%`） |
| `value_field` | 字串 | **必要** | `"resistivity_log10"` 或 `"qcv"`，讀檔的人由此得知數值欄位；`elements` 的欄位名稱與它相同 |
| `grid` | `nx, ny` | **必要** | `nx` = 元素欄數、`ny` = 元素列數 |
| `print_format` | 物件，同該欄位的 cell-centered | **必要** | 由 MSM 檢查出來的列印規範；用來把公式算出的節點／格心格式化成與 MSM 相同的寫法（小範例：座標 `fixed / 4`、數值 `fixed / 6`） |
| `nodes.x` | 長度 `nx+1` | **必要** | 節點 X（依 `print_format.coordinates` 的字串） |
| `nodes.y` | `(ny+1) × (nx+1)` | **必要** | 節點 Y，索引 `[layer][i]`；`layer 0` 地表、`layer ny` 底界 |
| `elements.resistivity_log10`<br>或 `elements.qcv` | `ny × nx` | **必要** | 元素數值，索引 `[er][ec]`；直接抄自同欄位的內部格心 |
| `msm_frame.columns_x` | 長度 `nx+2` | **可選** | 還原原始 MSM 每一欄的 X（回推值可能與原值有差，需用原值） |
| `msm_frame.top_row_y` | 長度 `nx+2` | **可選** | 還原原始 `row 0` 的 Y |
| `msm_frame.bottom_row_y` | 長度 `nx+2` | **可選** | 還原原始 `row ny+1` 的 Y |
| `msm_frame.last_element_row_y` | 長度 `nx+2` | **可選** | 還原原始最後一列元素格心的 Y（閉合用） |
| `msm_frame.outer_values` | `(ny+2) × (nx+2)`；內部為 `null` | **可選** | 只保存外圈 `2(ny+nx)+4` 個外框數值（所選欄位的值：log10 電阻率或 QCV），**直接抄自 MSM，不重算**；內部格為 `null` |

### HTML + JS：用 node-element.json 畫塊狀圖

```javascript
const ne = JSON.parse(neText);   // node-element.json；由 value_field 判斷欄位
const nx = ne.grid.nx, ny = ne.grid.ny;
const field = ne.value_field;    // "resistivity_log10" 或 "qcv"
const X = ne.nodes.x.map(Number);
const Y = ne.nodes.y.map(row => row.map(Number));

for (let er = 0; er < ny; er++) {
  for (let ec = 0; ec < nx; ec++) {
    const quad = [                     // 左上→右上→右下→左下
      [X[ec],     Y[er][ec]],
      [X[ec + 1], Y[er][ec + 1]],
      [X[ec + 1], Y[er + 1][ec + 1]],
      [X[ec],     Y[er + 1][ec]]
    ];
    const value = Number(ne.elements[field][er][ec]);
    drawFilledPolygon(quad, colorFor(value));   // 一個元素填一個顏色
  }
}
// 節點與元素不需要 msm_frame；外框可另外用灰色或省略
```

### 元素與節點的對應

元素 `(er, ec)` 是四邊形，四個角分別是：

> [!NOTE]
> 左上 `(node_x[ec], node_y[er][ec])`<br>右上 `(node_x[ec+1], node_y[er][ec+1])`<br>右下 `(node_x[ec+1], node_y[er+1][ec+1])`<br>左下 `(node_x[ec], node_y[er+1][ec])`

選 1,2,3 時數值是 `elements.resistivity_log10[er][ec]`（log10 Ω·m）；選 1,2,4 時是 `elements.qcv[er][ec]`（%）。MSM 的內部格心位置是元素左右節點 X 的中點，但 Y 取**左側節點柱**的上下中點；畫塊狀圖時不需要使用格心位置。

> [!NOTE]
> **為什麼需要 `msm_frame`？**node-element 的節點與元素已足夠描述塊狀模型，但「從節點取中點回算 MSM」在邊界閉合處不一定與原始列印值逐位相同（例如最後一欄中心、最後一列元素、上下外框的最後一個中心）。`msm_frame` 把這些原值與外圈數值原樣保存，讓 **node-element.json → 該欄的 cell-centered.json → 三欄 MSM** 能逐位重現；它不是模型的一部分，只是為了無損回寫而存在的參數。

---

## 07 轉換演算法：MSM → cell-centered.json ⇄ node-element.json

以下程式碼用來說明規範。「一次只考慮一個欄位」：選第 1、2、3 欄時 `value_field` 是 `resistivity_log10`；選第 1、2、4 欄時是 `qcv`；每份 JSON 只有一個數值欄位，由 `value_field` 與 `units` 標明，檔名由使用者決定。轉成 JSON 時先檢查 MSM 的實際寫法，把座標與所選欄位的列印規範記在 `print_format`；座標字串讀入後用一般 `float` 計算，再依 `print_format.coordinates` 格式化寫回；數值欄位與 `msm_frame` 則原樣抄寫字串。座標反推／正推公式見第 04 節。

### 1. MSM → `cell-centered.json`（選欄）

```python
def detect_format(samples):
    """檢查 MSM 數字字串的寫法：fixed（一般小數）或 scientific（科學記號），以及小數位數。"""
    sci = [s for s in samples if "E" in s or "e" in s]
    if sci:
        mantissa = sci[0].split("E")[0].split("e")[0]
        return {"notation": "scientific", "decimals": len(mantissa.split(".")[1])}
    fixed = [s for s in samples if "." in s]
    decimals = max(len(s.split(".")[1]) for s in fixed) if fixed else 0
    return {"notation": "fixed", "decimals": decimals}

CHOICES = {                                         # 一次只選一種
    "resistivity_log10": (2, "log10(ohm.m)"),        # 欄 1,2,3
    "qcv": (3, "%"),                                 # 欄 1,2,4
}

def parse_msm(text):
    rows = []
    for line in text.splitlines():
        line = line.strip()
        if not line or line.startswith("#"):
            continue
        parts = [s for s in line.replace(",", " ").split() if s]
        assert len(parts) == 4                       # 固定四欄：x, y, log10ρ, QCV%
        rows.append(parts)
    return rows

def msm_to_cc(rows, nx, ny, field):
    col, unit = CHOICES[field]
    cols, nrows = nx + 2, ny + 2
    assert len(rows) == cols * nrows
    xs = [r[0] for r in rows]
    ys = [r[1] for r in rows]
    vals = [r[col] for r in rows]
    columns_x = xs[:cols]
    for k, x in enumerate(xs):
        assert x == columns_x[k % cols]              # 同欄共用 X
    return {
        "format": "earthimager2d.cell-centered", "version": "1.0",
        "units": {"length": "m", field: unit},
        "value_field": field,                        # "resistivity_log10" 或 "qcv"
        "grid": {"nx": nx, "ny": ny, "cols": cols, "rows": nrows},
        "order": "row-major",
        "print_format": {                            # 只記這份 JSON 的座標與所選欄位
            "coordinates": detect_format(xs + ys),
            field: detect_format(vals),
        },
        "columns_x": columns_x,
        "rows_y": [ys[r * cols:(r + 1) * cols] for r in range(nrows)],
        field: [vals[r * cols:(r + 1) * cols] for r in range(nrows)],
    }
```

### 2. cell-centered.json → node-element.json（反推節點）

```python
def fmt(value, spec):                    # 依 JSON 記錄的列印規範把數字轉成字串
    digits = spec["decimals"]
    if spec["notation"] == "scientific":
        return f"{value:.{digits}E}"
    return f"{value:.{digits}f}"

def cc_to_ne(cc, keep_frame=True):
    nx, ny = cc["grid"]["nx"], cc["grid"]["ny"]
    field = cc["value_field"]                       # "resistivity_log10" 或 "qcv"
    coord_spec = cc["print_format"]["coordinates"]
    columns_x = [float(s) for s in cc["columns_x"]]
    rows_y = [[float(s) for s in row] for row in cc["rows_y"]]

    # X：端點取，內部反推
    node_x = [0.0] * (nx + 1)
    node_x[0] = columns_x[0]
    for i in range(1, nx):
        node_x[i] = 2 * columns_x[i] - node_x[i - 1]
    node_x[nx] = columns_x[nx + 1]

    # 上下邊界：水平解碼外框列
    def decode_boundary(row):
        b = [0.0] * (nx + 1)
        b[0] = row[0]
        for i in range(1, nx):
            b[i] = 2 * row[i] - b[i - 1]
        b[nx] = row[nx + 1]
        return b

    node_y = [[0.0] * (nx + 1) for _ in range(ny + 1)]
    node_y[0] = decode_boundary(rows_y[0])          # 上邊界
    node_y[ny] = decode_boundary(rows_y[ny + 1])    # 下邊界
    for r in range(1, ny):                          # 只有內部層
        for i in range(nx + 1):
            node_y[r][i] = 2 * rows_y[r][i + 1] - node_y[r - 1][i]

    ne = {
        "format": "earthimager2d.node-element", "version": "1.0",
        "units": cc["units"], "value_field": field,
        "grid": {"nx": nx, "ny": ny},
        "print_format": cc["print_format"],
        "nodes": {
            "x": [fmt(v, coord_spec) for v in node_x],
            "y": [[fmt(v, coord_spec) for v in row] for row in node_y],
        },
        "elements": {
            field: [
                [cc[field][r][c] for c in range(1, nx + 1)]
                for r in range(1, ny + 1)
            ]
        },
    }

    if keep_frame:                                  # 可選：只為無損回寫
        outer = [[None] * (nx + 2) for _ in range(ny + 2)]
        for r in range(ny + 2):
            for c in range(nx + 2):
                if r in (0, ny + 1) or c in (0, nx + 1):
                    outer[r][c] = cc[field][r][c]
        ne["msm_frame"] = {
            "value_field": field,
            "columns_x": list(cc["columns_x"]),
            "top_row_y": list(cc["rows_y"][0]),
            "bottom_row_y": list(cc["rows_y"][ny + 1]),
            "last_element_row_y": list(cc["rows_y"][ny]),
            "outer_values": outer,
        }
    return ne
```

### 3. node-element.json → cell-centered.json（正推取中點）

```python
def ne_to_cc(ne):
    nx, ny = ne["grid"]["nx"], ne["grid"]["ny"]
    field = ne["value_field"]                       # "resistivity_log10" 或 "qcv"
    node_x = [float(s) for s in ne["nodes"]["x"]]
    node_y = [[float(s) for s in row] for row in ne["nodes"]["y"]]
    coord_spec = ne["print_format"]["coordinates"]
    frame = ne.get("msm_frame")                     # 可選
    assert frame is None or frame["value_field"] == field

    def fmt_coord(v):
        return fmt(v, coord_spec)

    def fwd_boundary(b):
        row = [0.0] * (nx + 2)
        row[0] = b[0]
        for i in range(1, nx + 1):
            row[i] = (b[i - 1] + b[i]) / 2
        row[nx + 1] = b[nx]
        return row

    # X 欄位
    if frame:
        columns_x = list(frame["columns_x"])        # 原字串抄回
    else:
        cols = [0.0] * (nx + 2)
        cols[0] = node_x[0]
        for i in range(1, nx + 1):
            cols[i] = (node_x[i - 1] + node_x[i]) / 2
        cols[nx + 1] = node_x[nx]
        columns_x = [fmt_coord(v) for v in cols]

    # Y 列
    rows_y = [[None] * (nx + 2) for _ in range(ny + 2)]
    rows_y[0] = (list(frame["top_row_y"]) if frame
                 else [fmt_coord(v) for v in fwd_boundary(node_y[0])])
    rows_y[ny + 1] = (list(frame["bottom_row_y"]) if frame
                      else [fmt_coord(v) for v in fwd_boundary(node_y[ny])])
    for r in range(1, ny + 1):
        vals = [fmt_coord((node_y[r - 1][c - 1] + node_y[r][c - 1]) / 2)
                for c in range(1, nx + 2)]
        rows_y[r] = [vals[0]] + vals                # col 0 的 Y 與 col 1 相同
    if frame:
        rows_y[ny] = list(frame["last_element_row_y"])

    # 所選欄位的數值：內部抄 elements，外圈抄 msm_frame；絕不重新計算
    values = [[None] * (nx + 2) for _ in range(ny + 2)]
    for r in range(ny):
        for c in range(nx):
            values[r + 1][c + 1] = ne["elements"][field][r][c]
    if frame:
        outer = frame["outer_values"]
        for r in range(ny + 2):
            for c in range(nx + 2):
                if r in (0, ny + 1) or c in (0, nx + 1):
                    values[r][c] = outer[r][c]

    return {
        "format": "earthimager2d.cell-centered", "version": "1.0",
        "units": ne["units"], "value_field": field,
        "grid": {"nx": nx, "ny": ny, "cols": nx + 2, "rows": ny + 2},
        "order": "row-major", "print_format": ne["print_format"],
        "columns_x": columns_x, "rows_y": rows_y, field: values,
    }
```

### 4. cell-centered.json → 三欄 MSM；兩份 JSON 合併回完整四欄 MSM

```python
def cc_to_msm3(cc, sep=","):
    """把這份 cell-centered.json 印回所選的三欄：x, y, value。"""
    field = cc["value_field"]
    lines = []
    for r in range(cc["grid"]["rows"]):
        for c in range(cc["grid"]["cols"]):
            lines.append(sep.join([
                cc["columns_x"][c], cc["rows_y"][r][c], cc[field][r][c],
            ]))
    return "\n".join(lines) + "\n"

def merge_to_msm(rho_cc, qcv_cc, sep=","):
    """把電阻率與 QCV 的兩份 cell-centered.json 合併，得到完整的四欄 MSM。"""
    assert rho_cc["value_field"] == "resistivity_log10"
    assert qcv_cc["value_field"] == "qcv"
    assert rho_cc["columns_x"] == qcv_cc["columns_x"]
    assert rho_cc["rows_y"] == qcv_cc["rows_y"]
    lines = []
    for r in range(rho_cc["grid"]["rows"]):
        for c in range(rho_cc["grid"]["cols"]):
            lines.append(sep.join([
                rho_cc["columns_x"][c], rho_cc["rows_y"][r][c],
                rho_cc["resistivity_log10"][r][c], qcv_cc["qcv"][r][c],
            ]))
    return "\n".join(lines) + "\n"
```

> [!WARNING]
> **沒有 `msm_frame` 時：**核心節點與元素仍可正常互轉、塊狀圖照常畫；回推的 cell-centered.json 在外圈數值會是 `null`，回推的閉合值也可能與原始 MSM 有差，因此**不能**當成完整三欄 MSM 輸出。要逐位重建，請使用帶 `msm_frame` 的 node-element.json。

---

## 08 實際檔案：`00` 資料夾的 median MSM

本節記錄實際看到的 MSM 檔，用來驗證上面的格式與單位。檔名是 `XP1_Part01_1_Level2_20_Repeat04_trial1_InvRes4_median.msm`，位於 `D:\網格說明\00\`；同資料夾的 `..._median.txt` 對它的欄位定義是：

```text
X[m],Y[m],Median_AppRes_in_log10[ohm-m in log10],QCV_in_log10[%]
```

| 項目 | 實際內容 |
| --- | --- |
| 行數 | 2,860 行 |
| 欄位數／分隔 | 每行 4 欄，逗號 `,` 分隔，無標頭 |
| 編碼／換行 | UTF-8 無 BOM；CRLF 換行 |
| 列印格式 | 座標、log10 電阻率、QCV 全部 fixed / 6（6 位小數，無科學記號） |
| 座標 | `x`：0–66 m（130 個不同值）；`y`：798.6985–821.8330 m（2,823 個不同值）；2,860 個 `(x, y)` 全部不同 |
| 排列 | **不是規則格點**：點數 2,860 不等於規則格點的 `(ny+2)×(nx+2)`。這種 MSM 只當成點清單直接繪圖，**不套用** `cell-centered.json ⇄ node-element.json` 的規則格點轉換 |
| 第 3 欄範圍 | -0.685744 ～ 3.401729 log10(Ω·m)，即約 0.206–2,521.9 Ω·m |
| 第 4 欄範圍 | 0.728325 ～ 812.129548（%）；欄位標籤 `QCV_in_log10[%]` 的單位是 `%` |
| 同組檔案 | `*.rms`：20 個 Res-RMS；`*.nod`：20 個資料筆數；`*_A/_B/_C` 圖檔 |

### 檔案開頭 4 行

```text
0.000000,813.007000,1.148086,4.299146
0.249800,813.021700,1.163179,3.871397
0.749300,813.051200,1.199133,9.594405
1.249500,813.066500,0.757295,25.091663
```

以第 1 行說明：座標 `(0, 813.007)`；`1.148086` 是 `log10(Ω·m)`，`10^1.148086 ≈ 14.06 Ω·m`；`4.299146` 是 QCV 的值（單位 `%`，不是 `10^4.299`）。轉成 `cell-centered.json` 時，選第 3 欄就取 x、y、第 3 欄；選第 4 欄就取 x、y、第 4 欄。

### 檔案最後 3 行

```text
65.250800,800.741600,1.146383,1.500888
65.750300,800.919500,1.064575,1.508550
66.000000,801.008400,1.028392,2.416095
```

這個檔案的第 4 欄最大值是 812.129548，欄位標籤是 `QCV_in_log10[%]`、單位 `%`。本規範只照抄這個值與它的欄位標籤，不自行推測 QCV 的計算定義。

> [!TIP]
> **兩種 MSM 的差別：**如果 MSM 是規則格點（位置與同一組網格定義相同），共有 `(ny+2)×(nx+2)` 行，可以依所選欄位轉成 `cell-centered.json ⇄ node-element.json`（檔名由使用者決定）；`00` 資料夾這個 median 檔是從自動重複反演的資料點直接產生的，位置是 2,860 個實際資料點，只直接繪圖。兩者的每行欄位順序與單位完全相同：`x, y, log10(Ω·m), QCV%`。

### 完整範例：原始輸入 → 轉檔程式 → node-element.json → 繪圖

下面把 `XP1_Part01_1_Level2_20_Repeat04_trial1_InvRes4_median.msm` 轉成 `node-element.json` 的整條流程都放在這一頁，四個步驟的檔案都可以直接從網頁下載回去練習：步驟 1 是完整的原始 MSM，步驟 2 是只讀這份 MSM 第 3 欄 `log10(Ω·m)` 的 Python 轉檔程式（只用 Python 標準函式庫；第 4 欄 QCV 不進這份 JSON），步驟 3 是轉檔程式實際輸出的 `node-element.json`（必要核心），步驟 4 的 SVG 圖只解析這份 JSON 畫出，不讀 MSM，也沒有 `fetch`。

**1　原始輸入：XP1_Part01_1_Level2_20_Repeat04_trial1_InvRes4_median.msm**　·　2,860 行 = 22 列 × 130 欄，四欄逗號分隔

```text
0.000000,813.007000,1.148086,4.299146
0.249800,813.021700,1.163179,3.871397
0.749300,813.051200,1.199133,9.594405
1.249500,813.066500,0.757295,25.091663
1.750500,813.067600,0.808802,2.893341
2.250800,813.097300,1.060868,1.749245
2.750300,813.155800,0.880706,1.611021
3.249800,813.107100,1.073749,2.109799
3.749300,812.951200,1.051668,1.298088
4.249500,812.941400,1.042924,1.687650
4.750500,813.077500,1.116064,1.308535
5.250800,813.271400,0.964052,1.709550
5.750300,813.523100,0.989860,2.956624
6.249800,813.707200,1.224313,6.896231
6.749300,813.823600,1.286235,7.202909
7.249500,813.839600,0.857221,14.882343
7.750500,813.755300,0.833481,5.409737
8.250800,813.751900,1.010228,1.714805
8.750300,813.829300,1.037645,1.172648
9.249800,813.911000,1.060388,2.231497
9.749300,813.996900,1.213490,3.229483
10.249500,814.128100,0.927274,2.269239
10.750500,814.304700,1.060447,0.935755
11.250800,814.390200,0.893520,3.474449
11.750300,814.384700,0.979505,0.954930
12.249800,814.408700,0.901153,1.165326
12.749300,814.462200,0.706004,5.528656
13.249500,814.453900,1.117100,1.178325
13.750500,814.383800,0.931262,4.486828
14.250800,814.293100,1.015808,2.128611
14.750300,814.181700,0.680928,7.180545
15.249800,814.103300,1.416693,5.017489
15.749300,814.057800,1.180595,3.070003
16.249500,813.950400,0.555442,7.524930
16.750500,813.781000,1.129441,4.814563
17.250800,813.766500,0.704636,7.824171
17.750300,813.906800,0.862625,10.286707
18.249800,813.987700,0.918358,9.075386
18.749200,814.009200,0.814288,29.865685
19.249500,814.007000,1.075940,27.877727
19.750500,813.981000,0.804251,22.867842
20.250800,813.971000,1.507508,7.342159
20.750300,813.977000,1.493455,6.624100
21.249800,813.986500,1.129090,6.576478
21.749200,813.999500,1.514228,25.290800
22.249500,814.090400,0.349994,25.829740
22.750500,814.259300,0.412825,29.707300
23.250800,814.288800,2.404573,16.740057
23.750300,814.178900,1.195457,10.334091
24.249800,814.163000,0.931534,3.361657
24.749200,814.240900,2.921719,5.737554
25.249500,814.265400,-0.256196,24.376066
25.750500,814.236400,1.003371,6.874870
26.250800,814.188900,0.600066,13.263605
26.750300,814.123000,1.333391,2.297822
27.249800,814.047300,0.759851,15.662678
27.749200,813.961900,0.887222,4.338790
28.249500,813.870100,1.149779,2.121831
28.750500,813.772000,0.850337,5.114207
29.250800,813.700700,1.112680,1.255179
29.750300,813.656200,0.519988,14.931707
30.249800,813.586500,1.311237,5.074987
30.749200,813.491600,0.840871,4.399195
31.249500,813.382400,1.009493,5.046205
31.750500,813.259000,0.875703,2.106590
32.250700,813.249400,1.089523,1.660618
32.750300,813.353800,1.085689,5.765301
33.249800,813.379500,1.113478,4.363497
33.749300,813.326600,1.499807,17.138852
34.249500,813.277800,0.538029,16.553143
34.750500,813.233300,1.089518,3.106858
35.250700,813.207500,0.845958,10.737120
35.750300,813.200500,1.196871,2.035388
36.249800,813.110800,1.129916,2.941230
36.749300,812.938500,0.920828,6.224649
37.249500,812.862400,1.366483,3.831252
37.750500,812.882600,1.272577,2.429949
38.250700,812.814400,0.676748,9.002835
38.750300,812.657800,0.700138,3.232725
39.249800,812.501200,0.757173,6.092424
39.749300,812.344600,0.448361,6.716117
40.249500,812.296900,1.314438,1.773399
40.750500,812.358000,1.477312,1.921585
41.250700,812.419200,0.702167,9.486529
41.750300,812.480400,1.713621,5.282921
42.249800,812.496000,0.206611,45.152379
42.749300,812.466000,1.950623,4.522247
43.249500,812.377800,0.301191,39.128595
43.750500,812.231400,1.143302,2.206964
44.250700,812.188100,1.285152,3.921602
44.750300,812.248000,0.963238,17.047599
45.249800,812.259300,1.866698,3.702750
45.749300,812.221800,1.135168,12.382373
46.249500,812.197800,1.391182,3.161896
46.750500,812.187100,1.559680,27.717949
47.250700,812.383900,0.482230,39.344937
47.750300,812.788000,1.900925,5.558524
48.249800,813.005000,1.197309,21.014479
48.749300,813.035000,0.969974,13.969368
49.249500,813.436900,1.369818,6.647493
49.750500,814.210800,2.100760,14.733841
50.500900,814.899100,2.370663,11.522096
51.500600,815.501600,1.655887,2.648614
52.500400,816.104200,1.203072,4.206245
53.500100,816.706700,1.704740,6.065589
54.249800,817.001300,1.193688,12.047880
54.749300,816.987800,1.504638,9.347159
55.249500,816.832000,1.107063,4.609275
55.750500,816.534000,0.717169,12.856779
56.250700,816.391000,1.171450,8.761434
56.750300,816.403000,0.798899,20.632367
57.249800,816.412000,1.205707,17.603149
57.749300,816.418000,0.784278,15.267503
58.249500,816.569800,1.265771,3.584841
58.750500,816.867500,1.303942,7.434237
59.250800,817.089200,0.305206,110.353432
59.750300,817.235100,0.471889,43.255114
60.249800,817.500800,1.047074,4.589779
60.749300,817.886400,0.615506,13.767213
61.249500,818.202300,2.069920,4.075661
61.750500,818.448400,0.881539,2.599740
62.250800,818.698400,0.892199,3.717196
62.750300,818.952100,0.795939,3.805929
63.249800,819.218600,0.924820,1.893400
63.749300,819.497800,1.291741,2.964047
64.249500,819.815000,0.749636,2.299850
64.750500,820.170000,0.797004,10.892327
65.250800,820.718900,-0.100540,178.474420
65.750300,821.461600,-0.485408,22.351079
66.000000,821.833000,-0.685744,34.259740
0.000000,812.923600,1.168800,3.360427
0.249800,812.923600,1.180997,2.762013
0.749300,812.952500,1.206290,7.632436
1.249500,812.981400,0.799715,18.015251
1.750500,812.982500,0.846315,4.246980
2.250800,812.983500,1.085015,1.485749
2.750300,813.040800,0.873359,1.194341
3.249800,813.098100,1.050115,2.261328
3.749300,812.945400,1.044521,1.159705
4.249500,812.792600,0.998424,1.063703
4.750500,812.926000,1.060281,1.591163
5.250800,813.059400,0.948780,0.728325
5.750300,813.306100,0.941952,0.958717
6.249800,813.552800,1.117895,4.835467
6.749300,813.666900,1.283424,6.191809
7.249500,813.781000,1.001650,8.103741
7.750500,813.698300,0.853644,3.767121
8.250800,813.615700,0.976106,2.760580
8.750300,813.691600,0.954429,3.054150
9.249800,813.767500,1.064381,2.469652
9.749300,813.851700,1.270186,1.879931
10.249500,813.935900,0.929877,1.798224
10.750500,814.108900,1.052353,0.843230
11.250800,814.282000,0.914695,2.325571
11.750300,814.276600,0.982150,0.780605
12.249800,814.271200,0.899918,1.387466
12.749300,814.323600,0.725096,3.599011
13.249500,814.376000,1.114406,1.511429
13.750500,814.307300,1.004901,2.364749
14.250800,814.238600,1.023966,1.922546
14.750300,814.129500,0.691034,6.253905
15.249800,814.020300,1.412852,2.715825
15.749300,813.975800,1.188008,2.605878
16.249500,813.931200,0.551053,5.160308
16.750500,813.765200,1.009733,4.151602
17.250800,813.599200,0.649203,5.463272
17.750300,813.736700,0.806030,7.414981
18.249800,813.874300,0.896381,6.607957
18.749200,813.895300,0.804634,27.651015
19.249500,813.916400,1.040971,17.210855
19.750500,813.890900,0.909034,7.520376
20.250800,813.865500,1.479023,7.303772
20.750300,813.871400,1.522636,3.755889
21.249800,813.877200,1.195876,6.568814
21.749200,813.890000,1.473632,19.820951
22.249500,813.902700,0.434895,22.035696
22.750500,814.068200,0.328542,23.888460
23.250800,814.233700,2.068350,13.971081
23.750300,814.126000,1.081535,11.964079
24.249800,814.018400,0.938588,4.066731
24.749200,814.094700,2.456673,5.265764
25.249500,814.171100,-0.145197,41.608227
25.750500,814.142700,0.985979,5.689598
26.250800,814.114300,0.692409,11.450393
26.750300,814.049600,1.315914,1.766715
27.249800,813.985000,0.915785,9.969077
27.749200,813.901300,1.049264,2.160536
28.249500,813.817600,1.192916,1.794918
28.750500,813.721400,0.898325,3.959593
29.250800,813.625300,1.097930,1.198910
29.750300,813.581700,0.511161,14.165989
30.249800,813.538100,1.170811,4.778912
30.749200,813.445100,0.872566,4.440455
31.249500,813.352100,1.037955,3.054886
31.750500,813.231100,0.861505,1.342752
32.250700,813.110100,1.067547,1.735451
32.750300,813.212400,0.978888,4.439708
33.249800,813.314700,1.120075,4.518916
33.749300,813.262800,1.552017,11.604041
34.249500,813.210900,0.617078,10.281510
34.750500,813.167200,1.065115,3.035366
35.250700,813.123600,0.972981,6.345234
35.750300,813.116700,1.219344,1.604417
36.249800,813.109800,1.191995,1.731609
36.749300,812.941000,1.038492,3.427115
37.249500,812.772100,1.361645,2.837111
37.750500,812.791800,1.210596,1.085617
38.250700,812.811600,0.660163,7.114268
38.750300,812.658100,0.701881,3.185797
39.249800,812.504700,0.756262,4.762658
39.749300,812.351200,0.470297,5.025861
40.249500,812.197700,1.338967,3.369886
40.750500,812.257700,1.523722,1.470798
41.250700,812.317600,0.676055,10.218869
41.750300,812.377600,1.683679,4.973874
42.249800,812.437500,0.494664,13.642163
42.749300,812.408200,1.847968,3.645881
43.249500,812.378800,0.410303,23.054942
43.750500,812.235200,1.268231,1.956265
44.250700,812.091700,1.483103,1.599014
44.750300,812.150400,1.149902,7.578295
45.249800,812.209200,1.814581,3.479316
45.749300,812.172500,1.184876,11.595240
46.249500,812.135800,1.452196,2.961301
46.750500,812.125300,1.596869,24.035962
47.250700,812.114900,0.665152,7.581208
47.750300,812.510900,1.724130,3.238913
48.249800,812.907000,1.581302,8.764253
48.749300,812.936300,1.360399,5.939891
49.249500,812.965700,1.370655,5.278626
49.750500,813.724200,1.763321,10.098895
50.500900,814.482700,2.121687,7.213545
51.500600,815.073200,1.675705,2.872876
52.500400,815.663800,1.257048,3.679786
53.500100,816.254300,1.680281,5.400664
54.249800,816.844800,1.330714,7.420588
54.749300,816.831600,1.610182,4.185024
55.249500,816.818400,1.289321,5.048393
55.750500,816.526300,1.007484,5.536745
56.250700,816.234300,1.372799,5.044024
56.750300,816.246000,1.105339,7.276913
57.249800,816.257800,1.259072,8.090964
57.749300,816.263600,1.011265,5.646988
58.249500,816.269500,1.272951,3.519102
58.750500,816.561200,1.278573,6.231520
59.250800,816.852900,0.518077,41.480112
59.750300,816.995900,0.576345,28.168987
60.249800,817.138800,1.055366,3.484360
60.749300,817.516700,0.731729,8.689783
61.249500,817.894700,1.716522,3.353811
61.750500,818.135900,0.913109,2.542670
62.250800,818.377100,0.945376,3.892587
62.750300,818.625800,0.774564,5.095653
63.249800,818.874500,0.824584,1.349463
63.749300,819.148100,1.077571,1.781799
64.249500,819.421800,0.644257,3.286196
64.750500,819.769700,0.687592,7.966610
65.250800,820.117700,-0.219321,54.023631
65.750300,820.845600,-0.306206,16.345053
66.000000,821.573500,-0.361859,18.233424
0.000000,812.742500,1.230458,5.182337
0.249800,812.742500,1.216787,4.425657
0.749300,812.770200,1.211946,4.555246
1.249500,812.797900,0.888611,6.378712
1.750500,812.798900,0.913280,10.249318
2.250800,812.799900,1.135538,1.264848
2.750300,812.854900,0.857723,1.890680
3.249800,812.909800,0.994259,3.877942
3.749300,812.763300,1.032617,1.544206
4.249500,812.616800,0.912189,1.707102
4.750500,812.744700,0.951831,3.074367
5.250800,812.872700,0.909265,3.586036
5.750300,813.109400,0.846915,2.771260
6.249800,813.346100,0.916784,9.163547
6.749300,813.455500,1.285199,5.484188
7.249500,813.564900,1.233873,6.094184
7.750500,813.485600,0.882151,4.889205
8.250800,813.406400,0.916778,9.785433
8.750300,813.479200,0.778949,7.381763
9.249800,813.552000,1.072372,3.815963
9.749300,813.632700,1.378571,3.161672
10.249500,813.713500,0.935266,1.876760
10.750500,813.879500,1.035644,1.720523
11.250800,814.045600,0.955105,1.798941
11.750300,814.040400,0.987550,2.696626
12.249800,814.035200,0.894575,1.637552
12.749300,814.085500,0.778822,5.428431
13.249500,814.135700,1.106484,1.120606
13.750500,814.069900,1.140110,4.527598
14.250800,814.004000,1.033093,1.387569
14.750300,813.899300,0.720037,4.197045
15.249800,813.794500,1.429155,3.864651
15.749300,813.751800,1.211488,3.663647
16.249500,813.709100,0.519710,11.748571
16.750500,813.549800,0.820044,15.782341
17.250800,813.390500,0.546613,4.167631
17.750300,813.522500,0.690954,9.848644
18.249800,813.654400,0.840349,8.845397
18.749200,813.674600,0.800477,18.042459
19.249500,813.694800,1.055578,10.277782
19.750500,813.670400,1.120016,6.676859
20.250800,813.646000,1.467360,6.244032
20.750300,813.651600,1.569197,8.061312
21.249800,813.657300,1.338540,8.355596
21.749200,813.669500,1.353505,9.604056
22.249500,813.681700,0.593286,10.214180
22.750500,813.840500,0.174732,37.988183
23.250800,813.999300,1.483275,6.228893
23.750300,813.896000,0.815517,24.730539
24.249800,813.792700,0.948630,4.982288
24.749200,813.865900,1.642341,8.207601
25.249500,813.939200,0.070165,144.122604
25.750500,813.911900,0.948873,4.984568
26.250800,813.884700,0.889088,12.787218
26.750300,813.822700,1.274381,2.109800
27.249800,813.760700,1.231563,5.772050
27.749200,813.680400,1.340344,4.723494
28.249500,813.600100,1.280785,1.102631
28.750500,813.507800,1.005404,6.997224
29.250800,813.415500,1.067030,1.383896
29.750300,813.373800,0.478054,9.281521
30.249800,813.332000,0.878316,5.682222
30.749200,813.242700,0.954089,5.114906
31.249500,813.153500,1.095473,5.031124
31.750500,813.037400,0.831410,2.631829
32.250700,812.921300,1.031621,3.402713
32.750300,813.019400,0.753882,10.736540
33.249800,813.117600,1.122363,4.551942
33.749300,813.067800,1.672259,12.696501
34.249500,813.018000,0.819162,7.371948
34.750500,812.976100,1.011370,2.813167
35.250700,812.934200,1.194222,4.719646
35.750300,812.927700,1.269807,1.637393
36.249800,812.921100,1.317030,2.269988
36.749300,812.759100,1.251408,4.109967
37.249500,812.597000,1.336201,3.918054
37.750500,812.616000,1.088151,3.441593
38.250700,812.635000,0.636464,7.412797
38.750300,812.487700,0.708851,3.259326
39.249800,812.340500,0.746569,4.167588
39.749300,812.193300,0.532449,6.299134
40.249500,812.046100,1.369785,8.199149
40.750500,812.103600,1.614434,2.865251
41.250700,812.161100,0.636980,7.108843
41.750300,812.218600,1.613698,4.295069
42.249800,812.276100,1.063694,5.436702
42.749300,812.247900,1.656319,2.814818
43.249500,812.219800,0.619494,7.092256
43.750500,812.082100,1.516639,3.082146
44.250700,811.944300,1.876395,2.832652
44.750300,812.000700,1.528743,3.173130
45.249800,812.057100,1.707155,3.291664
45.749300,812.021800,1.283046,8.325859
46.249500,811.986600,1.573167,3.339765
46.750500,811.976600,1.628330,18.985678
47.250700,811.966600,1.019802,39.140259
47.750300,812.346500,1.373107,8.717590
48.249800,812.726500,2.375066,3.191726
48.749300,812.754600,2.166864,2.457969
49.249500,812.782800,1.342638,4.762785
49.750500,813.510500,1.054239,15.220493
50.500900,814.238100,1.623975,4.202341
51.500600,814.804600,1.708648,2.577173
52.500400,815.371100,1.366343,2.996480
53.500100,815.937700,1.649657,4.262939
54.249800,816.504200,1.536591,8.496499
54.749300,816.491500,1.751917,7.034347
55.249500,816.478800,1.647928,6.034585
55.750500,816.198600,1.579709,10.722925
56.250700,815.918500,1.795855,3.316285
56.750300,815.929700,1.722188,14.549773
57.249800,815.941000,1.458007,8.518907
57.749300,815.946600,1.504057,7.278153
58.249500,815.952300,1.286473,2.613701
58.750500,816.232100,1.232915,3.075249
59.250800,816.512000,1.002460,16.365147
59.750300,816.649100,0.803080,14.773197
60.249800,816.786200,1.054933,4.186343
60.749300,817.148800,0.960143,3.286723
61.249500,817.511300,1.056929,10.639141
61.750500,817.742800,0.980928,4.612402
62.250800,817.974200,1.088412,7.010360
62.750300,818.212800,0.739656,5.640769
63.249800,818.451300,0.623118,3.983312
63.749300,818.713800,0.660941,5.727491
64.249500,818.976400,0.424954,11.302017
64.750500,819.310200,0.446381,13.249258
65.250800,819.643900,-0.454617,10.172359
65.750300,820.342300,0.033898,812.129548
66.000000,821.040600,0.277483,147.539578
0.000000,812.530900,1.466745,10.246991
0.249800,812.530900,1.428875,8.762558
0.749300,812.557400,1.342328,6.314293
1.249500,812.584000,1.086570,2.309767
1.750500,812.584900,1.073234,5.615652
2.250800,812.585900,1.124778,1.354008
2.750300,812.638600,0.744131,2.319778
3.249800,812.691200,0.683864,6.389977
3.749300,812.550800,0.886042,2.969954
4.249500,812.410500,0.766541,3.273024
4.750500,812.533100,0.533593,8.804730
5.250800,812.655600,0.769678,2.779111
5.750300,812.882300,0.759261,2.965135
6.249800,813.109000,0.816093,8.316853
6.749300,813.213800,1.246419,6.573784
7.249500,813.318600,1.426460,11.796345
7.750500,813.242700,0.825655,6.786642
8.250800,813.166800,0.702923,5.685433
8.750300,813.236500,0.708466,6.173442
9.249800,813.306200,0.843768,3.499926
9.749300,813.383500,1.224889,3.726331
10.249500,813.460900,0.980374,2.723795
10.750500,813.619900,1.024401,2.001392
11.250800,813.778900,0.979204,1.982678
11.750300,813.774000,0.964929,2.405220
12.249800,813.769000,0.928690,1.749838
12.749300,813.817100,0.916340,2.458155
13.249500,813.865300,1.092143,2.539993
13.750500,813.802200,1.161211,3.936842
14.250800,813.739100,0.978719,2.743221
14.750300,813.638800,0.818072,3.228652
15.249800,813.538500,1.091202,3.534205
15.749300,813.497600,0.864621,3.395418
16.249500,813.456600,0.609475,4.455282
16.750500,813.304100,0.774291,18.985308
17.250800,813.151600,0.609566,10.725536
17.750300,813.277900,0.646545,11.592162
18.249800,813.404300,0.787464,10.839563
18.749200,813.423700,0.888644,15.164228
19.249500,813.443000,1.146595,17.414347
19.750500,813.419600,1.283786,19.551156
20.250800,813.396200,1.419758,10.603032
20.750300,813.401600,1.564448,10.776659
21.249800,813.407000,1.600734,8.115342
21.749200,813.418700,1.406040,8.518737
22.249500,813.430400,0.792266,14.301364
22.750500,813.582500,0.273910,24.821086
23.250800,813.734600,0.796931,16.494730
23.750300,813.635700,0.852509,30.285038
24.249800,813.536700,1.090218,7.598585
24.749200,813.606900,0.950872,5.551549
25.249500,813.677000,0.394718,32.542072
25.750500,813.650900,0.962713,8.371567
26.250800,813.624800,1.256558,11.869518
26.750300,813.565500,1.458941,4.887044
27.249800,813.506100,1.787070,4.039719
27.749200,813.429200,1.734035,3.496517
28.249500,813.352300,1.495911,3.047087
28.750500,813.263900,1.228583,2.037836
29.250800,813.175500,1.007951,2.158209
29.750300,813.135500,0.492245,10.829305
30.249800,813.095500,0.638907,4.305835
30.749200,813.010000,1.007434,2.307198
31.249500,812.924600,0.981494,3.236363
31.750500,812.813400,0.742056,3.796491
32.250700,812.702200,0.787904,5.817456
32.750300,812.796200,0.673925,11.750889
33.249800,812.890200,0.961906,3.076530
33.749300,812.842500,1.602575,5.724113
34.249500,812.794800,1.105395,8.148454
34.750500,812.754700,1.191273,6.721808
35.250700,812.714600,1.656786,4.871773
35.750300,812.708300,1.612250,4.185524
36.249800,812.702000,1.826600,4.747760
36.749300,812.546800,1.540696,2.883745
37.249500,812.391600,1.352882,3.949198
37.750500,812.409800,0.938420,6.005119
38.250700,812.428000,0.698427,2.860376
38.750300,812.287000,0.766705,5.646465
39.249800,812.146000,0.971118,12.180760
39.749300,812.004900,0.628269,3.938002
40.249500,811.863900,1.574116,3.703030
40.750500,811.919000,1.699467,4.909631
41.250700,811.974100,0.849333,6.056695
41.750300,812.029200,1.725062,9.384320
42.249800,812.084300,1.596383,7.161656
42.749300,812.057300,1.784101,3.357860
43.249500,812.030300,1.225925,10.417317
43.750500,811.898400,2.027322,3.379092
44.250700,811.766500,2.863392,5.495949
44.750300,811.820500,2.122695,6.393274
45.249800,811.874500,1.880497,2.912104
45.749300,811.840700,1.422704,3.988682
46.249500,811.807000,1.668739,6.681045
46.750500,811.797400,1.705228,32.949169
47.250700,811.787800,1.358016,56.881837
47.750300,812.151700,1.500525,4.566001
48.249800,812.515600,3.014136,3.860779
48.749300,812.542600,3.075503,1.306762
49.249500,812.569600,1.715226,4.761157
49.750500,813.266400,1.016103,6.268679
50.500900,813.963300,2.213712,3.803761
51.500600,814.505900,1.953593,2.150383
52.500400,815.048500,1.411586,2.915162
53.500100,815.591000,1.569945,4.737600
54.249800,816.133600,1.721562,4.197592
54.749300,816.121500,1.914969,5.476836
55.249500,816.109300,1.962942,3.804570
55.750500,815.841000,1.998403,7.020021
56.250700,815.572600,2.180871,4.508951
56.750300,815.583400,1.900326,10.849013
57.249800,815.594200,1.775674,4.068911
57.749300,815.599600,1.796821,9.756413
58.249500,815.605000,1.613235,6.294265
58.750500,815.873100,1.450018,5.184858
59.250800,816.141100,1.278221,9.131430
59.750300,816.272400,1.107648,6.744489
60.249800,816.403700,1.154613,5.702264
60.749300,816.751000,1.149380,1.480723
61.249500,817.098200,0.966227,8.955787
61.750500,817.319800,0.849474,8.246122
62.250800,817.541500,0.929271,6.318055
62.750300,817.770000,0.694474,5.022809
63.249800,817.998400,0.579507,3.401074
63.749300,818.249900,0.412434,5.007888
64.249500,818.501300,0.287874,11.166276
64.750500,818.821000,0.185042,17.019504
65.250800,819.140700,-0.100348,60.249991
65.750300,819.809500,0.160054,46.865276
66.000000,820.478300,0.275647,46.134284
0.000000,812.285900,1.120277,9.451923
0.249800,812.285900,1.227300,8.148231
0.749300,812.311300,1.450892,7.053892
1.249500,812.336700,1.216893,2.010709
1.750500,812.337600,1.033122,4.461946
2.250800,812.338500,1.028339,2.839081
2.750300,812.388800,0.612059,2.975140
3.249800,812.439200,0.564724,3.365948
3.749300,812.305000,0.710279,4.018580
4.249500,812.170800,0.756020,2.955994
4.750500,812.288000,0.662213,4.437419
5.250800,812.405200,0.706794,3.525329
5.750300,812.621900,0.665808,7.291509
6.249800,812.838600,0.687470,9.609689
6.749300,812.938800,0.952884,5.284986
7.249500,813.039000,0.961580,9.209440
7.750500,812.966400,0.606915,9.218911
8.250800,812.893800,0.560195,5.674759
8.750300,812.960500,0.558995,5.312027
9.249800,813.027100,0.577120,5.048699
9.749300,813.101100,0.891896,2.434802
10.249500,813.175000,0.922965,1.983911
10.750500,813.327000,0.950152,1.086265
11.250800,813.479000,0.934642,1.190815
11.750300,813.474300,0.924725,1.351976
12.249800,813.469600,0.895832,1.067264
12.749300,813.515600,0.903386,1.919814
13.249500,813.561600,1.028041,3.552585
13.750500,813.501300,1.044446,1.772294
14.250800,813.441000,0.905240,3.166980
14.750300,813.345100,0.749029,3.054650
15.249800,813.249200,0.924278,4.426444
15.749300,813.210100,0.805360,5.250523
16.249500,813.170900,0.659210,5.475026
16.750500,813.025100,0.848633,15.368327
17.250800,812.879300,0.792316,16.957011
17.750300,813.000100,0.811868,10.471810
18.249800,813.120900,0.850047,10.951060
18.749200,813.139400,0.960574,10.982980
19.249500,813.157900,1.143948,14.862944
19.750500,813.135600,1.322660,9.590221
20.250800,813.113200,1.438113,8.264796
20.750300,813.118400,1.577403,7.597146
21.249800,813.123500,1.576167,8.768938
21.749200,813.134700,1.439458,6.052819
22.249500,813.145900,1.016079,7.983686
22.750500,813.291300,0.647053,14.296154
23.250800,813.436700,1.030863,9.865004
23.750300,813.342100,0.958482,24.066014
24.249800,813.247500,1.322629,9.661480
24.749200,813.314600,1.265537,9.149995
25.249500,813.381600,0.685182,23.196335
25.750500,813.356700,0.975870,11.506946
26.250800,813.331700,1.563053,10.265940
26.750300,813.275000,1.816741,11.117758
27.249800,813.218200,2.013640,4.962970
27.749200,813.144700,1.694871,3.850929
28.249500,813.071200,1.528994,2.697756
28.750500,812.986700,1.241908,2.159872
29.250800,812.902200,0.890022,3.227440
29.750300,812.863900,0.573989,6.820686
30.249800,812.825700,0.604928,6.863189
30.749200,812.744000,0.811513,3.610310
31.249500,812.662300,0.764870,4.618704
31.750500,812.556000,0.676145,2.492909
32.250700,812.449700,0.730782,3.909761
32.750300,812.539500,0.653022,7.663311
33.249800,812.629400,0.833894,5.006660
33.749300,812.583800,1.293565,6.583879
34.249500,812.538200,1.232769,8.306716
34.750500,812.499900,1.491022,9.515406
35.250700,812.461500,1.688943,4.891266
35.750300,812.455500,1.656719,5.379928
36.249800,812.449500,1.763409,3.365961
36.749300,812.301100,1.528527,2.463182
37.249500,812.152800,1.172395,3.786325
37.750500,812.170200,0.919754,6.074495
38.250700,812.187500,0.817929,5.320621
38.750300,812.052700,0.875254,5.358171
39.249800,811.917900,0.901935,9.883129
39.749300,811.783100,0.790184,3.651287
40.249500,811.648300,1.538566,3.315302
40.750500,811.701000,1.555204,5.753688
41.250700,811.753600,1.171576,10.617695
41.750300,811.806300,1.869166,18.554735
42.249800,811.859000,2.180238,6.827913
42.749300,811.833200,2.000773,1.923593
43.249500,811.807400,1.915467,7.309941
43.750500,811.681300,2.174159,2.322151
44.250700,811.555200,2.983481,5.305209
44.750300,811.606800,2.415523,6.291916
45.249800,811.658400,1.896911,4.871168
45.749300,811.626100,1.576502,9.385789
46.249500,811.593900,1.660796,9.430625
46.750500,811.584700,1.571795,21.654180
47.250700,811.575600,1.537041,34.375226
47.750300,811.923400,1.771344,13.592044
48.249800,812.271300,2.822339,2.400245
48.749300,812.297100,3.111674,2.664162
49.249500,812.322900,1.901265,8.689697
49.750500,812.989100,1.582023,7.086736
50.500900,813.655300,3.034969,2.379597
51.500600,814.174000,2.466885,4.060037
52.500400,814.692700,1.686162,5.845336
53.500100,815.211400,1.501757,6.953705
54.249800,815.730100,1.712864,2.975111
54.749300,815.718500,1.968647,4.922641
55.249500,815.706900,2.085743,5.302077
55.750500,815.450400,2.167477,3.022078
56.250700,815.193800,2.206636,5.868607
56.750300,815.204200,2.049803,5.424325
57.249800,815.214500,1.924108,5.442216
57.749300,815.219600,1.856354,5.442672
58.249500,815.224800,1.729230,3.899222
58.750500,815.481000,1.586684,3.194292
59.250800,815.737300,1.428271,3.301919
59.750300,815.862800,1.347137,8.224810
60.249800,815.988400,1.318694,7.099139
60.749300,816.320300,1.310836,5.225829
61.249500,816.652300,1.079354,8.303120
61.750500,816.864100,0.821205,12.035392
62.250800,817.076000,0.854974,7.300282
62.750300,817.294500,0.525195,9.309313
63.249800,817.512900,0.517964,4.894153
63.749300,817.753300,0.514556,5.659822
64.249500,817.993600,0.388850,5.378691
64.750500,818.299200,0.372300,10.727167
65.250800,818.604900,0.400709,10.652698
65.750300,819.244200,0.575577,21.153422
66.000000,819.883600,0.651973,26.713138
0.000000,812.004200,0.995984,8.255383
0.249800,812.004200,1.090775,8.119319
0.749300,812.028400,1.283787,8.063168
1.249500,812.052600,1.107276,3.444193
1.750500,812.053500,0.961735,2.921797
2.250800,812.054400,0.886985,5.414571
2.750300,812.102400,0.503895,3.631206
3.249800,812.150400,0.410479,4.845463
3.749300,812.022400,0.526318,6.382880
4.249500,811.894400,0.670869,6.192836
4.750500,812.006200,0.658158,3.298954
5.250800,812.118000,0.679022,4.164294
5.750300,812.324700,0.651261,6.318109
6.249800,812.531500,0.620100,6.504521
6.749300,812.627100,0.632897,5.375458
7.249500,812.722700,0.611434,6.965596
7.750500,812.653500,0.465412,10.032237
8.250800,812.584200,0.410992,7.894924
8.750300,812.647800,0.398747,5.251327
9.249800,812.711400,0.387248,10.806519
9.749300,812.782000,0.584890,5.696973
10.249500,812.852500,0.801991,1.593375
10.750500,812.997600,0.815435,2.025947
11.250800,813.142600,0.804650,1.923526
11.750300,813.138100,0.803314,1.896605
12.249800,813.133600,0.796676,1.829794
12.749300,813.177500,0.830488,2.683344
13.249500,813.221400,0.864682,3.935030
13.750500,813.163800,0.858359,2.498075
14.250800,813.106300,0.762843,2.799846
14.750300,813.014800,0.708278,3.837420
15.249800,812.923300,0.818080,5.170476
15.749300,812.886000,0.785544,5.103829
16.249500,812.848600,0.735177,3.154183
16.750500,812.709500,0.862425,7.551458
17.250800,812.570400,0.948372,11.700007
17.750300,812.685600,0.947847,9.262847
18.249800,812.800900,0.962079,6.550454
18.749200,812.818600,1.006902,7.753390
19.249500,812.836200,1.137621,7.435267
19.750500,812.814900,1.289202,5.840206
20.250800,812.793500,1.422246,5.607733
20.750300,812.798500,1.554705,7.947281
21.249800,812.803400,1.591981,7.868210
21.749200,812.814000,1.540366,5.295805
22.249500,812.824700,1.265641,16.214838
22.750500,812.963400,1.086570,5.966629
23.250800,813.102200,1.084727,8.806245
23.750300,813.011900,1.122720,18.981387
24.249800,812.921700,1.366421,12.252680
24.749200,812.985700,1.349963,7.986149
25.249500,813.049700,1.056195,10.882373
25.750500,813.025800,1.092969,11.060679
26.250800,813.002000,1.419227,10.896614
26.750300,812.947900,1.707137,8.655465
27.249800,812.893700,1.716368,9.970581
27.749200,812.823600,1.577157,4.884635
28.249500,812.753400,1.423354,3.592445
28.750500,812.672800,1.154836,4.510530
29.250800,812.592200,0.799259,3.643349
29.750300,812.555700,0.638159,4.916776
30.249800,812.519200,0.630702,4.887811
30.749200,812.441200,0.667048,5.672951
31.249500,812.363300,0.653450,4.867896
31.750500,812.261900,0.666036,1.860394
32.250700,812.160400,0.704633,2.625009
32.750300,812.246200,0.656851,10.425537
33.249800,812.331900,0.751453,4.508518
33.749300,812.288400,1.081780,5.481036
34.249500,812.245000,1.187041,7.669586
34.750500,812.208400,1.466035,9.615926
35.250700,812.171800,1.560870,4.170204
35.750300,812.166000,1.546873,5.281422
36.249800,812.160300,1.562722,3.116639
36.749300,812.018700,1.337903,5.703364
37.249500,811.877200,1.049183,6.736393
37.750500,811.893800,0.936740,6.488759
38.250700,811.910300,0.903472,4.973540
38.750300,811.781700,0.937938,6.194589
39.249800,811.653100,0.921663,5.713355
39.749300,811.524500,0.940210,2.115891
40.249500,811.395900,1.460068,4.308221
40.750500,811.446100,1.463810,7.503272
41.250700,811.496300,1.440102,4.198483
41.750300,811.546600,2.031249,6.409446
42.249800,811.596800,2.447329,6.939212
42.749300,811.572200,2.289775,5.594001
43.249500,811.547600,2.228946,4.918015
43.750500,811.427300,2.278474,5.014411
44.250700,811.307000,2.764585,5.124200
44.750300,811.356200,2.504588,5.560143
45.249800,811.405500,1.887673,4.813051
45.749300,811.374700,1.663027,8.228740
46.249500,811.343900,1.633244,7.020322
46.750500,811.335200,1.575949,3.452614
47.250700,811.326500,1.567207,17.306359
47.750300,811.658400,1.914668,17.047077
48.249800,811.990300,2.517346,3.425733
48.749300,812.014900,2.840020,1.561680
49.249500,812.039500,2.117475,7.583282
49.750500,812.675100,2.303742,4.935964
50.500900,813.310800,3.401729,3.851197
51.500600,813.805700,2.960748,4.715836
52.500400,814.300600,1.925187,2.862213
53.500100,814.795500,1.436004,8.492555
54.249800,815.290400,1.748527,2.682233
54.749300,815.279300,1.994031,2.834517
55.249500,815.268300,2.189765,4.623084
55.750500,815.023500,2.254978,3.433407
56.250700,814.778700,2.187942,2.910233
56.750300,814.788600,2.072784,3.535565
57.249800,814.798400,1.961914,5.275097
57.749300,814.803300,1.815838,4.501716
58.249500,814.808300,1.667763,4.505917
58.750500,815.052700,1.599765,3.422900
59.250800,815.297200,1.459150,3.150681
59.750300,815.417000,1.381410,5.243620
60.249800,815.536800,1.400899,5.121033
60.749300,815.853500,1.375364,4.421313
61.249500,816.170300,1.099225,8.212320
61.750500,816.372400,0.824835,11.143909
62.250800,816.574600,0.727971,12.313373
62.750300,816.783000,0.484449,13.554680
63.249800,816.991400,0.405395,10.602181
63.749300,817.220700,0.426312,7.191028
64.249500,817.450100,0.494106,5.640700
64.750500,817.741700,0.553595,4.295179
65.250800,818.033300,0.705542,3.766895
65.750300,818.643300,0.835200,6.490552
66.000000,819.253400,0.901091,7.417700
0.000000,811.682100,0.855006,10.604694
0.249800,811.682100,0.921890,9.516548
0.749300,811.705100,1.062837,8.643833
1.249500,811.728200,0.969336,4.896788
1.750500,811.729000,0.856993,2.664493
2.250800,811.729900,0.725369,4.317534
2.750300,811.775600,0.407121,5.399603
3.249800,811.821300,0.281701,6.806283
3.749300,811.699400,0.368358,9.081304
4.249500,811.577500,0.590187,5.723441
4.750500,811.684000,0.629917,3.522833
5.250800,811.790400,0.667656,4.293732
5.750300,811.987300,0.631155,4.851677
6.249800,812.184100,0.532236,7.864518
6.749300,812.275100,0.459677,9.147592
7.249500,812.366100,0.418102,7.644746
7.750500,812.300200,0.355144,12.231610
8.250800,812.234300,0.310976,12.384923
8.750300,812.294800,0.314270,9.283949
9.249800,812.355400,0.313598,8.999114
9.749300,812.422600,0.412015,7.988266
10.249500,812.489800,0.691217,3.946899
10.750500,812.627800,0.682145,3.690131
11.250800,812.765900,0.636448,3.512769
11.750300,812.761600,0.629222,4.025358
12.249800,812.757300,0.637202,5.304545
12.749300,812.799100,0.686275,2.853454
13.249500,812.840900,0.692412,3.760493
13.750500,812.786100,0.681200,4.560272
14.250800,812.731300,0.637082,5.021657
14.750300,812.644200,0.630252,3.931494
15.249800,812.557100,0.730371,5.764544
15.749300,812.521600,0.731422,4.340381
16.249500,812.486000,0.734336,2.663467
16.750500,812.353600,0.833981,5.752905
17.250800,812.221100,0.973480,7.691385
17.750300,812.330900,0.992824,7.610336
18.249800,812.440600,1.005745,5.411649
18.749200,812.457400,1.024327,6.460909
19.249500,812.474200,1.092291,6.216996
19.750500,812.453900,1.181806,6.195783
20.250800,812.433600,1.335518,7.185533
20.750300,812.438300,1.431288,8.592015
21.249800,812.443000,1.534232,8.586382
21.749200,812.453100,1.586835,7.148979
22.249500,812.463300,1.393013,10.076157
22.750500,812.595400,1.370065,12.030012
23.250800,812.727400,1.341218,3.679952
23.750300,812.641500,1.294127,7.158512
24.249800,812.555600,1.303770,8.781225
24.749200,812.616500,1.316749,14.773046
25.249500,812.677400,1.227102,8.099977
25.750500,812.654800,1.226610,9.542627
26.250800,812.632100,1.318949,7.862219
26.750300,812.580500,1.487099,6.422058
27.249800,812.529000,1.552219,4.795013
27.749200,812.462200,1.421294,4.558372
28.249500,812.395400,1.176883,4.567730
28.750500,812.318700,0.944843,4.867904
29.250800,812.241900,0.750665,4.372730
29.750300,812.207200,0.674220,3.326955
30.249800,812.172400,0.640773,5.797784
30.749200,812.098200,0.631814,4.348856
31.249500,812.024000,0.642585,3.369482
31.750500,811.927400,0.695890,3.193580
32.250700,811.830800,0.749843,4.870885
32.750300,811.912500,0.754441,5.043466
33.249800,811.994100,0.769281,8.181236
33.749300,811.952700,0.904741,6.709187
34.249500,811.911300,1.110163,3.366154
34.750500,811.876400,1.319345,6.154690
35.250700,811.841600,1.376688,3.680156
35.750300,811.836100,1.371993,3.002445
36.249800,811.830700,1.283473,2.838046
36.749300,811.695900,1.097685,6.039764
37.249500,811.561100,0.953736,7.539281
37.750500,811.576900,0.950253,5.793209
38.250700,811.592700,0.939686,4.914870
38.750300,811.470200,0.930307,4.338409
39.249800,811.347800,0.907395,2.946449
39.749300,811.225300,1.020023,3.858800
40.249500,811.102900,1.389638,7.252654
40.750500,811.150700,1.366496,6.956744
41.250700,811.198500,1.448076,3.383641
41.750300,811.246400,1.941543,7.879154
42.249800,811.294200,2.351809,6.148620
42.749300,811.270800,2.389420,5.413031
43.249500,811.247300,2.291684,2.855453
43.750500,811.132800,2.308308,3.700362
44.250700,811.018300,2.493316,4.396892
44.750300,811.065100,2.458762,5.064033
45.249800,811.112000,2.081594,5.236657
45.749300,811.082700,1.860334,6.395635
46.249500,811.053400,1.715996,6.691105
46.750500,811.045100,1.623843,4.854139
47.250700,811.036800,1.518360,6.163733
47.750300,811.352800,1.850218,10.139407
48.249800,811.668800,2.149922,2.068852
48.749300,811.692200,2.399056,5.172249
49.249500,811.715700,2.309219,2.478818
49.750500,812.320900,2.329817,4.615655
50.500900,812.926100,2.607978,8.014465
51.500600,813.397300,2.117926,2.647702
52.500400,813.868500,1.953976,3.955818
53.500100,814.339700,1.640424,5.252259
54.249800,814.810900,1.861163,2.413024
54.749300,814.800300,2.127767,4.022027
55.249500,814.789800,2.245709,2.128130
55.750500,814.556700,2.267534,1.845440
56.250700,814.323700,2.137630,2.839597
56.750300,814.333100,1.995457,2.750472
57.249800,814.342400,1.865234,3.602815
57.749300,814.347100,1.722329,4.120598
58.249500,814.351800,1.548331,4.225111
58.750500,814.584600,1.525268,3.040989
59.250800,814.817300,1.442188,3.147974
59.750300,814.931400,1.332050,3.934971
60.249800,815.045500,1.368097,4.099994
60.749300,815.347000,1.345055,3.589390
61.249500,815.648600,1.030865,7.374013
61.750500,815.841000,0.790359,11.865611
62.250800,816.033500,0.630660,14.940921
62.750300,816.231900,0.469256,17.737017
63.249800,816.430400,0.365676,12.455822
63.749300,816.648700,0.352331,13.285689
64.249500,816.867100,0.464994,5.306179
64.750500,817.144700,0.595415,3.698327
65.250800,817.422300,0.790874,3.519039
65.750300,818.003200,0.932429,4.905147
66.000000,818.584000,1.002963,4.701862
0.000000,811.315500,0.605952,7.162590
0.249800,811.315500,0.683452,5.246733
0.749300,811.337400,0.851638,10.330063
1.249500,811.359300,0.815815,8.303935
1.750500,811.360100,0.721218,5.377912
2.250800,811.360900,0.578621,6.175285
2.750300,811.404300,0.322737,7.744673
3.249800,811.447700,0.226891,8.254439
3.749300,811.331900,0.264676,8.855265
4.249500,811.216200,0.448192,6.403531
4.750500,811.317300,0.550555,3.602280
5.250800,811.418400,0.599919,5.859364
5.750300,811.605400,0.553799,7.997526
6.249800,811.792400,0.436772,9.731053
6.749300,811.878800,0.329077,8.659645
7.249500,811.965300,0.310253,10.660255
7.750500,811.902700,0.299937,15.217987
8.250800,811.840000,0.283565,12.851709
8.750300,811.897500,0.307337,9.191615
9.249800,811.955000,0.335116,10.712359
9.749300,812.018900,0.373405,6.479880
10.249500,812.082700,0.520690,8.874578
10.750500,812.213800,0.543967,6.983538
11.250800,812.345000,0.506323,5.955875
11.750300,812.340900,0.487876,5.076890
12.249800,812.336900,0.487910,8.008089
12.749300,812.376600,0.531085,4.851221
13.249500,812.416300,0.530682,2.874724
13.750500,812.364200,0.541155,4.786368
14.250800,812.312200,0.531282,6.107938
14.750300,812.229400,0.572140,6.588331
15.249800,812.146700,0.647279,5.942958
15.749300,812.112900,0.679571,5.553329
16.249500,812.079200,0.751823,4.600941
16.750500,811.953300,0.806228,3.737157
17.250800,811.827500,0.929836,3.532580
17.750300,811.931800,0.980684,4.829040
18.249800,812.036000,0.983880,5.274628
18.749200,812.052000,1.006186,5.948616
19.249500,812.067900,1.040064,5.475021
19.750500,812.048600,1.123971,7.410232
20.250800,812.029300,1.239248,10.342606
20.750300,812.033800,1.382811,11.000029
21.249800,812.038200,1.521598,8.954127
21.749200,812.047900,1.542897,8.375980
22.249500,812.057500,1.526734,6.726264
22.750500,812.183000,1.527765,9.837685
23.250800,812.308500,1.512963,3.306578
23.750300,812.226800,1.384159,10.508398
24.249800,812.145200,1.268961,6.545491
24.749200,812.203100,1.313960,12.973184
25.249500,812.261000,1.280303,6.176113
25.750500,812.239400,1.145873,13.907956
26.250800,812.217900,1.155480,8.245811
26.750300,812.168900,1.121475,3.356241
27.249800,812.120000,1.064406,5.701956
27.749200,812.056500,0.985633,5.294659
28.249500,811.993100,0.877290,5.645628
28.750500,811.920200,0.772941,7.603492
29.250800,811.847300,0.729110,7.660867
29.750300,811.814300,0.692446,7.314313
30.249800,811.781200,0.696068,5.828644
30.749200,811.710700,0.675520,5.251737
31.249500,811.640200,0.676953,3.094757
31.750500,811.548500,0.758382,2.608207
32.250700,811.456800,0.795963,5.657541
32.750300,811.534300,0.777783,4.865991
33.249800,811.611900,0.754469,5.613037
33.749300,811.572500,0.860837,3.376105
34.249500,811.533200,0.992549,2.113141
34.750500,811.500100,1.113779,5.892995
35.250700,811.467000,1.146566,3.042809
35.750300,811.461800,1.135273,4.413136
36.249800,811.456600,1.008198,4.193021
36.749300,811.328600,0.938899,4.809935
37.249500,811.200600,0.883695,5.202140
37.750500,811.215600,0.923535,4.998387
38.250700,811.230600,0.941734,4.355123
38.750300,811.114300,0.929090,3.619989
39.249800,810.997900,0.915996,3.220034
39.749300,810.881600,1.043527,4.932169
40.249500,810.765300,1.287855,6.396728
40.750500,810.810700,1.243091,5.437559
41.250700,810.856100,1.399153,8.287229
41.750300,810.901600,1.719365,7.114249
42.249800,810.947100,2.048254,4.083712
42.749300,810.924800,2.133220,6.822081
43.249500,810.902500,2.078085,6.394441
43.750500,810.793700,2.006004,5.741482
44.250700,810.684900,2.316299,3.950531
44.750300,810.729500,2.296897,3.429634
45.249800,810.774000,2.141636,5.841461
45.749300,810.746200,2.007832,4.951492
46.249500,810.718300,1.820910,6.609981
46.750500,810.710400,1.640404,7.853060
47.250700,810.702500,1.446946,1.760234
47.750300,811.002700,1.610613,3.274334
48.249800,811.302900,1.816585,4.183946
48.749300,811.325100,1.979169,5.645042
49.249500,811.347400,2.265126,2.234220
49.750500,811.922300,2.292004,5.511249
50.500900,812.497200,2.279662,5.857830
51.500600,812.944700,2.216979,5.421944
52.500400,813.392300,2.026245,2.852568
53.500100,813.839900,1.775545,3.404170
54.249800,814.287500,2.044068,2.089492
54.749300,814.277500,2.211268,3.617339
55.249500,814.267400,2.222900,2.706764
55.750500,814.046100,2.148524,2.056202
56.250700,813.824700,2.016598,1.419328
56.750300,813.833600,1.890029,1.966695
57.249800,813.842500,1.752972,2.807465
57.749300,813.847000,1.608663,3.901814
58.249500,813.851400,1.431543,3.643496
58.750500,814.072500,1.408809,3.434461
59.250800,814.293600,1.381978,3.232035
59.750300,814.402000,1.295308,3.815694
60.249800,814.510300,1.282204,4.257174
60.749300,814.796800,1.255932,4.191741
61.249500,815.083200,0.990365,4.018208
61.750500,815.266000,0.754034,8.799147
62.250800,815.448900,0.601035,12.826128
62.750300,815.637400,0.459889,12.385614
63.249800,815.825800,0.374327,12.763479
63.749300,816.033200,0.345396,10.886605
64.249500,816.240700,0.436035,9.890116
64.750500,816.504400,0.570536,4.473770
65.250800,816.768100,0.770118,5.335554
65.750300,817.319800,0.878824,4.433348
66.000000,817.871500,0.924544,5.081974
0.000000,810.900000,0.562929,6.376294
0.249800,810.900000,0.607530,6.979776
0.749300,810.920700,0.702256,11.116138
1.249500,810.941500,0.669506,10.072442
1.750500,810.942200,0.583256,7.351367
2.250800,810.943000,0.442130,7.471747
2.750300,810.984100,0.251774,11.491417
3.249800,811.025300,0.205975,19.648652
3.749300,810.915600,0.225176,14.511184
4.249500,810.805900,0.315615,10.116039
4.750500,810.901700,0.441875,7.384422
5.250800,810.997500,0.505497,6.082926
5.750300,811.174600,0.465040,8.322103
6.249800,811.351800,0.361188,10.401987
6.749300,811.433700,0.267505,14.787500
7.249500,811.515600,0.265241,15.755651
7.750500,811.456300,0.266937,18.149720
8.250800,811.397000,0.267040,14.254020
8.750300,811.451500,0.308269,11.529865
9.249800,811.506000,0.327123,9.868070
9.749300,811.566400,0.374506,6.153996
10.249500,811.626900,0.434086,8.999594
10.750500,811.751200,0.484461,5.293211
11.250800,811.875400,0.472072,5.745311
11.750300,811.871600,0.445240,9.398618
12.249800,811.867700,0.403513,8.553466
12.749300,811.905300,0.426670,8.487188
13.249500,811.942900,0.431436,12.585079
13.750500,811.893600,0.476469,6.854999
14.250800,811.844300,0.467909,7.940352
14.750300,811.765900,0.524759,5.286200
15.249800,811.687500,0.564756,6.329233
15.749300,811.655500,0.652608,4.479973
16.249500,811.623600,0.729358,3.999071
16.750500,811.504300,0.749128,2.711535
17.250800,811.385100,0.839210,4.377444
17.750300,811.483900,0.893610,5.740356
18.249800,811.582700,0.924671,7.207963
18.749200,811.597800,0.944056,6.269592
19.249500,811.612900,0.978966,6.970270
19.750500,811.594600,1.036710,9.019571
20.250800,811.576300,1.134868,9.875628
20.750300,811.580600,1.270032,9.597441
21.249800,811.584800,1.389172,9.062835
21.749200,811.593900,1.455800,7.269277
22.249500,811.603100,1.488091,5.366776
22.750500,811.721900,1.512692,6.477546
23.250800,811.840800,1.448241,6.914269
23.750300,811.763500,1.394003,8.141948
24.249800,811.686100,1.296263,5.747539
24.749200,811.741000,1.230634,7.173518
25.249500,811.795800,1.194531,8.244408
25.750500,811.775400,1.117213,3.692793
26.250800,811.755000,0.971810,9.557777
26.750300,811.708600,0.859413,4.815238
27.249800,811.662200,0.794326,7.405204
27.749200,811.602100,0.740286,8.097752
28.249500,811.542000,0.710507,8.913084
28.750500,811.472900,0.730285,4.638910
29.250800,811.403800,0.721731,7.746424
29.750300,811.372600,0.728272,5.909174
30.249800,811.341300,0.722844,5.375691
30.749200,811.274500,0.683277,4.120743
31.249500,811.207700,0.693928,5.245949
31.750500,811.120800,0.803148,3.534610
32.250700,811.033900,0.833992,5.426487
32.750300,811.107300,0.828472,3.616104
33.249800,811.180800,0.812985,5.473820
33.749300,811.143500,0.848968,2.250685
34.249500,811.106300,0.910408,2.660992
34.750500,811.074900,0.964703,5.641544
35.250700,811.043600,0.972634,3.850872
35.750300,811.038600,0.985370,4.220564
36.249800,811.033700,0.845070,5.142081
36.749300,810.912400,0.862739,5.690827
37.249500,810.791100,0.853047,5.213461
37.750500,810.805300,0.880097,4.762147
38.250700,810.819500,0.942738,5.437580
38.750300,810.709300,0.927147,3.604560
39.249800,810.599100,0.895641,6.405098
39.749300,810.488900,0.993082,3.722375
40.249500,810.378700,1.180420,5.055175
40.750500,810.421700,1.177712,3.860731
41.250700,810.464800,1.256335,6.275590
41.750300,810.507800,1.470396,5.492228
42.249800,810.550900,1.712082,4.909246
42.749300,810.529800,1.795377,4.650135
43.249500,810.508700,1.962778,3.963132
43.750500,810.405600,2.001565,5.330155
44.250700,810.302500,2.077674,3.253900
44.750300,810.344700,2.136448,3.027183
45.249800,810.386900,2.123576,4.660391
45.749300,810.360600,2.038960,4.034444
46.249500,810.334200,1.896622,6.258869
46.750500,810.326700,1.660348,7.122463
47.250700,810.319200,1.416232,5.084315
47.750300,810.603600,1.446305,4.257588
48.249800,810.888000,1.590619,6.250769
48.749300,810.909100,1.635220,5.589032
49.249500,810.930200,1.986978,1.887551
49.750500,811.474900,2.234386,4.306575
50.500900,812.019600,2.104973,9.532835
51.500600,812.443700,1.755515,4.178579
52.500400,812.867700,1.672256,4.734632
53.500100,813.291800,1.921452,3.445998
54.249800,813.715900,2.123288,2.460430
54.749300,813.706400,2.175808,2.798876
55.249500,813.696900,2.084455,1.909423
55.750500,813.487200,2.009964,1.654952
56.250700,813.277400,1.893000,1.919037
56.750300,813.285900,1.764266,1.912671
57.249800,813.294300,1.621417,2.749434
57.749300,813.298500,1.480812,3.154719
58.249500,813.302700,1.327582,3.230588
58.750500,813.512200,1.304130,3.160736
59.250800,813.721700,1.285587,2.709413
59.750300,813.824400,1.234366,3.799306
60.249800,813.927000,1.168193,4.098863
60.749300,814.198400,1.121867,5.828793
61.249500,814.469800,0.941437,3.677608
61.750500,814.643100,0.750166,5.687222
62.250800,814.816300,0.611148,10.725159
62.750300,814.994900,0.491640,12.818393
63.249800,815.173500,0.414528,12.920603
63.749300,815.370000,0.389874,12.712610
64.249500,815.566500,0.430696,12.006582
64.750500,815.816400,0.566911,7.644627
65.250800,816.066200,0.732329,5.550984
65.750300,816.589000,0.686761,8.628624
66.000000,817.111700,0.666024,12.094230
0.000000,810.430700,0.570176,4.710793
0.249800,810.430700,0.573214,3.839165
0.749300,810.450300,0.571643,7.442862
1.249500,810.469900,0.548881,9.598147
1.750500,810.470600,0.470067,8.635571
2.250800,810.471300,0.339398,8.939211
2.750300,810.510200,0.216553,12.102555
3.249800,810.549100,0.208675,19.485361
3.749300,810.445400,0.201063,16.104686
4.249500,810.341800,0.235756,14.767382
4.750500,810.432300,0.341646,10.782736
5.250800,810.522800,0.411034,9.188570
5.750300,810.690200,0.384556,11.937348
6.249800,810.857600,0.308115,14.021450
6.749300,810.935000,0.250082,11.628889
7.249500,811.012400,0.239999,17.514616
7.750500,810.956300,0.250763,18.697445
8.250800,810.900300,0.253598,12.615602
8.750300,810.951800,0.294931,9.189869
9.249800,811.003200,0.327755,6.886654
9.749300,811.060400,0.359268,12.282090
10.249500,811.117500,0.382489,8.296669
10.750500,811.234900,0.394083,8.647837
11.250800,811.352300,0.390763,6.409817
11.750300,811.348700,0.391339,5.572667
12.249800,811.345000,0.364850,8.299186
12.749300,811.380600,0.378820,8.404723
13.249500,811.416100,0.372271,6.149857
13.750500,811.369500,0.423793,5.659864
14.250800,811.322900,0.447528,7.133720
14.750300,811.248900,0.460092,8.071426
15.249800,811.174800,0.522275,6.471787
15.749300,811.144600,0.574223,8.085971
16.249500,811.114400,0.637151,5.027222
16.750500,811.001700,0.664237,5.316193
17.250800,810.889100,0.710191,6.488053
17.750300,810.982400,0.764065,7.259715
18.249800,811.075700,0.802634,8.158944
18.749200,811.090000,0.833270,9.386605
19.249500,811.104300,0.861258,10.803319
19.750500,811.087000,0.911746,11.277332
20.250800,811.069700,0.992470,11.067636
20.750300,811.073700,1.096059,10.967264
21.249800,811.077700,1.217174,9.364576
21.749200,811.086400,1.297795,7.131657
22.249500,811.095000,1.361877,5.421004
22.750500,811.207300,1.393212,4.104782
23.250800,811.319600,1.360545,5.454331
23.750300,811.246500,1.350003,7.190755
24.249800,811.173500,1.245393,6.241384
24.749200,811.225300,1.179024,2.095012
25.249500,811.277100,1.139926,5.038241
25.750500,811.257800,1.054136,5.474270
26.250800,811.238600,0.910023,6.911679
26.750300,811.194700,0.811272,6.874859
27.249800,811.150900,0.734402,6.068800
27.749200,811.094100,0.710239,6.323834
28.249500,811.037300,0.722452,5.363634
28.750500,810.972000,0.718132,7.634479
29.250800,810.906800,0.728756,5.421761
29.750300,810.877200,0.734468,3.605184
30.249800,810.847600,0.718305,7.608529
30.749200,810.784500,0.679218,3.169756
31.249500,810.721400,0.699858,4.205534
31.750500,810.639300,0.813541,3.319514
32.250700,810.557200,0.845605,3.566414
32.750300,810.626600,0.852338,4.745793
33.249800,810.696000,0.831856,2.306633
33.749300,810.660800,0.844566,4.288904
34.249500,810.625600,0.867768,2.162225
34.750500,810.596000,0.881592,4.778488
35.250700,810.566300,0.884411,3.702954
35.750300,810.561700,0.852911,7.751348
36.249800,810.557000,0.768117,6.216347
36.749300,810.442400,0.805857,5.008698
37.249500,810.327900,0.835110,4.243999
37.750500,810.341300,0.839514,3.832730
38.250700,810.354700,0.948094,7.664017
38.750300,810.250500,0.957195,2.644497
39.249800,810.146400,0.900373,9.382005
39.749300,810.042300,0.903896,5.269514
40.249500,809.938200,1.039993,5.387813
40.750500,809.978800,1.052818,2.383600
41.250700,810.019500,1.112080,3.484817
41.750300,810.060200,1.261785,3.799306
42.249800,810.100900,1.410938,5.246515
42.749300,810.080900,1.645662,2.732502
43.249500,810.061000,1.820445,4.690296
43.750500,809.963600,1.906740,2.352376
44.250700,809.866200,1.941151,2.761468
44.750300,809.906100,1.993658,2.781976
45.249800,809.945900,2.063500,1.705861
45.749300,809.921000,2.064924,1.898985
46.249500,809.896100,1.971152,2.517704
46.750500,809.889000,1.738786,3.399464
47.250700,809.882000,1.451459,3.166254
47.750300,810.150700,1.412733,6.283778
48.249800,810.419400,1.476916,7.759662
48.749300,810.439300,1.467358,7.041652
49.249500,810.459200,1.593967,3.159289
49.750500,810.973900,2.021914,1.665129
50.500900,811.488500,2.289925,1.967679
51.500600,811.889200,2.210553,2.388863
52.500400,812.289900,2.063742,3.493421
53.500100,812.690600,1.927910,3.042881
54.249800,813.091300,2.112033,2.331198
54.749300,813.082300,2.043513,2.238000
55.249500,813.073300,2.012134,3.021684
55.750500,812.875200,1.925054,1.767525
56.250700,812.677000,1.772414,1.953093
56.750300,812.685000,1.610034,2.628273
57.249800,812.692900,1.490933,2.611172
57.749300,812.696900,1.370317,3.082835
58.249500,812.700900,1.243215,3.115454
58.750500,812.898900,1.202450,3.691528
59.250800,813.096800,1.195213,3.986947
59.750300,813.193800,1.150170,4.523787
60.249800,813.290800,1.069972,4.196611
60.749300,813.547200,1.005976,4.938346
61.249500,813.803600,0.885964,4.917148
61.750500,813.967300,0.752577,5.088602
62.250800,814.131000,0.632215,7.262257
62.750300,814.299700,0.541911,8.352837
63.249800,814.468400,0.479323,9.169006
63.749300,814.654100,0.443548,10.042208
64.249500,814.839800,0.458620,8.809740
64.750500,815.075900,0.563008,8.423632
65.250800,815.312000,0.631240,7.773564
65.750300,815.805900,0.559134,8.407756
66.000000,816.299800,0.515834,9.034048
0.000000,809.902200,0.544414,3.580452
0.249800,809.902200,0.533875,2.890535
0.749300,809.920700,0.509430,7.441225
1.249500,809.939200,0.472294,6.166221
1.750500,809.939800,0.398659,6.889506
2.250800,809.940500,0.300401,8.997952
2.750300,809.977100,0.227309,11.046421
3.249800,810.013700,0.225390,12.971615
3.749300,809.916100,0.207418,17.589274
4.249500,809.818500,0.230145,16.456971
4.750500,809.903700,0.291419,9.415439
5.250800,809.989000,0.347215,8.150874
5.750300,810.146700,0.328841,13.109313
6.249800,810.304400,0.275755,12.353505
6.749300,810.377300,0.243970,9.580702
7.249500,810.450200,0.239574,12.848600
7.750500,810.397300,0.257257,10.067595
8.250800,810.344500,0.266550,9.838706
8.750300,810.393000,0.288477,11.356871
9.249800,810.441500,0.361629,7.590164
9.749300,810.495300,0.371233,11.518546
10.249500,810.549200,0.357907,8.923723
10.750500,810.659800,0.366976,7.076436
11.250800,810.770400,0.366256,6.346681
11.750300,810.766900,0.383892,6.084526
12.249800,810.763500,0.384237,9.931997
12.749300,810.797000,0.400418,10.126226
13.249500,810.830400,0.385276,8.377210
13.750500,810.786600,0.415494,7.207657
14.250800,810.742700,0.445172,7.283177
14.750300,810.672900,0.447907,6.627535
15.249800,810.603100,0.447817,11.361835
15.749300,810.574700,0.486785,8.964953
16.249500,810.546200,0.547648,6.208823
16.750500,810.440100,0.577514,5.921044
17.250800,810.334000,0.597463,6.571802
17.750300,810.421900,0.625050,9.273528
18.249800,810.509800,0.667600,9.474434
18.749200,810.523300,0.715825,10.121101
19.249500,810.536700,0.747634,11.163559
19.750500,810.520400,0.798557,11.038010
20.250800,810.504200,0.866368,10.736765
20.750300,810.507900,0.942564,10.964306
21.249800,810.511700,1.025490,9.283239
21.749200,810.519800,1.077928,7.684643
22.249500,810.528000,1.156367,7.327014
22.750500,810.633700,1.246944,5.810221
23.250800,810.739500,1.241763,6.530599
23.750300,810.670700,1.259118,5.811369
24.249800,810.601900,1.210312,4.604359
24.749200,810.650700,1.146773,3.067625
25.249500,810.699500,1.071894,2.143030
25.750500,810.681300,0.983991,2.569722
26.250800,810.663200,0.895895,2.926003
26.750300,810.621900,0.820031,5.180779
27.249800,810.580600,0.785852,4.763580
27.749200,810.527100,0.752320,7.346694
28.249500,810.473600,0.755169,5.662472
28.750500,810.412100,0.733869,4.373964
29.250800,810.350700,0.735244,4.559937
29.750300,810.322800,0.729301,3.603370
30.249800,810.295000,0.709966,6.768274
30.749200,810.235500,0.697077,3.729766
31.249500,810.176100,0.719257,7.264930
31.750500,810.098700,0.812706,4.221365
32.250700,810.021400,0.854186,6.191104
32.750300,810.086800,0.830502,3.880519
33.249800,810.152200,0.827648,2.741507
33.749300,810.119000,0.840690,2.429157
34.249500,810.085800,0.856438,2.105554
34.750500,810.057900,0.849274,4.493689
35.250700,810.030000,0.849558,3.882153
35.750300,810.025600,0.809764,6.805936
36.249800,810.021200,0.767930,3.266809
36.749300,809.913300,0.772754,4.031573
37.249500,809.805400,0.811130,4.061587
37.750500,809.818000,0.846454,5.945942
38.250700,809.830600,0.877045,4.049115
38.750300,809.732500,0.932240,4.905938
39.249800,809.634500,0.928806,7.350338
39.749300,809.536400,0.868785,6.052647
40.249500,809.438300,0.896293,7.197357
40.750500,809.476600,0.944357,4.405156
41.250700,809.514900,0.988518,4.558128
41.750300,809.553200,1.119181,3.066884
42.249800,809.591600,1.277519,2.166466
42.749300,809.572800,1.470726,3.531262
43.249500,809.554000,1.660312,4.556214
43.750500,809.462300,1.791664,3.272662
44.250700,809.370500,1.878563,2.306401
44.750300,809.408100,1.934519,2.411456
45.249800,809.445600,2.023618,1.302267
45.749300,809.422100,2.079372,1.974341
46.249500,809.398700,2.025888,2.192065
46.750500,809.392000,1.851407,2.085001
47.250700,809.385400,1.554555,4.037996
47.750300,809.638500,1.483308,5.793272
48.249800,809.891600,1.482562,9.305650
48.749300,809.910400,1.429179,6.076866
49.249500,809.929100,1.447239,3.799374
49.750500,810.413900,1.693842,2.823007
50.500900,810.898700,1.878945,2.534164
51.500600,811.276100,1.889669,4.779844
52.500400,811.653500,1.891536,6.581248
53.500100,812.030900,1.900881,4.290706
54.249800,812.408300,2.089063,1.767821
54.749300,812.399900,2.019134,4.187162
55.249500,812.391400,1.989473,3.331825
55.750500,812.204800,1.822857,2.358125
56.250700,812.018100,1.652982,1.984930
56.750300,812.025600,1.511904,2.742444
57.249800,812.033100,1.385368,1.810421
57.749300,812.036900,1.277898,3.020536
58.249500,812.040600,1.187666,4.034136
58.750500,812.227100,1.146442,4.694663
59.250800,812.413500,1.131602,4.567637
59.750300,812.504900,1.081007,3.409974
60.249800,812.596200,1.003382,5.320722
60.749300,812.837800,0.939983,4.330496
61.249500,813.079300,0.860868,4.196859
61.750500,813.233500,0.759884,5.130800
62.250800,813.387600,0.671263,4.905992
62.750300,813.546600,0.604712,5.212936
63.249800,813.705500,0.559854,5.708620
63.749300,813.880400,0.540509,7.398446
64.249500,814.055300,0.546067,6.821670
64.750500,814.277700,0.577054,7.211807
65.250800,814.500100,0.608055,7.120734
65.750300,814.965300,0.505644,6.146819
66.000000,815.430500,0.451614,7.493486
0.000000,809.308700,0.533968,3.460269
0.249800,809.308700,0.516971,3.418525
0.749300,809.326000,0.482523,4.637114
1.249500,809.343300,0.461236,4.735426
1.750500,809.344000,0.404920,6.326672
2.250800,809.344600,0.312658,10.591208
2.750300,809.379000,0.270510,11.815188
3.249800,809.413400,0.277639,9.603161
3.749300,809.321700,0.267693,10.804831
4.249500,809.230100,0.250858,15.657090
4.750500,809.310100,0.273567,9.932722
5.250800,809.390100,0.323722,9.290111
5.750300,809.538100,0.307995,12.349871
6.249800,809.686200,0.266165,9.758674
6.749300,809.754600,0.258353,9.507843
7.249500,809.823000,0.261828,6.982400
7.750500,809.773500,0.276729,9.278000
8.250800,809.723900,0.291674,8.103834
8.750300,809.769400,0.323104,9.376086
9.249800,809.814900,0.362267,7.963675
9.749300,809.865500,0.364861,9.149870
10.249500,809.916000,0.352474,7.583272
10.750500,810.019800,0.354940,7.809595
11.250800,810.123600,0.355682,7.446825
11.750300,810.120400,0.383513,7.156047
12.249800,810.117200,0.385899,7.482582
12.749300,810.148600,0.401544,4.928113
13.249500,810.180000,0.392486,7.554965
13.750500,810.138800,0.415102,6.057171
14.250800,810.097600,0.435313,4.614126
14.750300,810.032100,0.417582,6.594447
15.249800,809.966600,0.426125,10.495964
15.749300,809.939900,0.452549,10.111406
16.249500,809.913200,0.487083,9.812409
16.750500,809.813600,0.512690,8.277665
17.250800,809.714000,0.563427,6.172371
17.750300,809.796500,0.560106,8.883085
18.249800,809.879000,0.566964,8.205571
18.749200,809.891700,0.602683,7.927905
19.249500,809.904300,0.634982,7.915156
19.750500,809.889000,0.669631,9.538678
20.250800,809.873700,0.724497,10.365010
20.750300,809.877300,0.784023,9.518229
21.249800,809.880800,0.858593,8.656059
21.749200,809.888400,0.905796,6.040774
22.249500,809.896100,0.978206,5.794278
22.750500,809.995400,1.062543,5.414643
23.250800,810.094700,1.070943,5.579700
23.750300,810.030100,1.064736,3.928220
24.249800,809.965500,1.062001,5.618326
24.749200,810.011300,1.061429,5.106184
25.249500,810.057100,1.016046,5.158812
25.750500,810.040100,0.967555,4.961515
26.250800,810.023000,0.902546,5.531386
26.750300,809.984200,0.842046,5.542748
27.249800,809.945500,0.797407,5.449783
27.749200,809.895200,0.770116,5.572319
28.249500,809.845000,0.765699,3.433281
28.750500,809.787300,0.751505,3.253833
29.250800,809.729600,0.741590,3.470196
29.750300,809.703500,0.729438,4.177666
30.249800,809.677400,0.706525,5.573733
30.749200,809.621600,0.711563,3.996101
31.249500,809.565700,0.734196,4.545177
31.750500,809.493100,0.770342,6.146491
32.250700,809.420500,0.844420,4.333051
32.750300,809.481900,0.836557,2.991392
33.249800,809.543300,0.830861,2.745790
33.749300,809.512200,0.845498,4.119316
34.249500,809.481000,0.848369,3.256429
34.750500,809.454800,0.854037,4.625771
35.250700,809.428600,0.838341,3.508525
35.750300,809.424500,0.819531,3.856821
36.249800,809.420400,0.772391,2.935666
36.749300,809.319100,0.770622,3.037381
37.249500,809.217800,0.784759,2.648320
37.750500,809.229600,0.809669,2.809932
38.250700,809.241500,0.816116,4.179029
38.750300,809.149400,0.850801,4.163489
39.249800,809.057300,0.894224,9.526743
39.749300,808.965300,0.845190,6.165503
40.249500,808.873200,0.851508,7.233746
40.750500,808.909100,0.885685,8.278914
41.250700,808.945100,0.943642,4.227600
41.750300,808.981100,1.038605,2.821991
42.249800,809.017100,1.126928,7.371760
42.749300,808.999400,1.326218,4.834255
43.249500,808.981800,1.511450,4.672301
43.750500,808.895700,1.666732,4.043170
44.250700,808.809600,1.782174,2.710428
44.750300,808.844800,1.854888,2.460931
45.249800,808.880100,1.961391,1.989582
45.749300,808.858000,2.047038,1.658681
46.249500,808.836000,2.044280,3.363817
46.750500,808.829700,1.923153,2.347875
47.250700,808.823500,1.705235,1.965927
47.750300,809.061100,1.645372,4.721233
48.249800,809.298700,1.609358,5.943029
48.749300,809.316300,1.573215,2.769894
49.249500,809.333900,1.425635,4.549514
49.750500,809.789000,1.514129,4.641539
50.500900,810.244000,1.654092,4.208552
51.500600,810.598300,1.730951,4.885055
52.500400,810.952600,1.775423,5.576158
53.500100,811.306900,1.871637,5.249768
54.249800,811.661200,1.965818,3.284621
54.749300,811.653300,1.912304,3.044123
55.249500,811.645300,1.847920,2.336002
55.750500,811.470100,1.677244,2.205741
56.250700,811.294900,1.524938,2.718196
56.750300,811.301900,1.407735,2.640641
57.249800,811.309000,1.300563,2.379129
57.749300,811.312500,1.214338,2.807640
58.249500,811.316000,1.172264,4.320502
58.750500,811.491100,1.150850,5.059081
59.250800,811.666100,1.113434,4.476900
59.750300,811.751800,1.061895,4.395407
60.249800,811.837600,0.962616,6.722079
60.749300,812.064300,0.911310,4.465544
61.249500,812.291100,0.863579,6.198398
61.750500,812.435800,0.782229,4.380172
62.250800,812.580500,0.727289,4.082745
62.750300,812.729700,0.677353,4.021096
63.249800,812.878900,0.641644,4.853946
63.749300,813.043100,0.630308,6.158797
64.249500,813.207200,0.625356,6.087525
64.750500,813.416000,0.655777,5.819621
65.250800,813.624700,0.664644,5.316297
65.750300,814.061500,0.590855,6.178800
66.000000,814.498200,0.553755,6.758467
0.000000,808.643600,0.530553,3.590998
0.249800,808.643600,0.514522,3.407766
0.749300,808.659800,0.484100,5.279527
1.249500,808.676000,0.464018,4.743049
1.750500,808.676600,0.406618,5.616139
2.250800,808.677200,0.346940,7.850809
2.750300,808.709300,0.333986,11.405512
3.249800,808.741400,0.334125,11.693561
3.749300,808.655700,0.331666,8.739733
4.249500,808.570100,0.333162,9.311599
4.750500,808.644900,0.331209,9.302831
5.250800,808.719700,0.338961,7.316489
5.750300,808.858100,0.322883,5.471745
6.249800,808.996600,0.307071,7.657855
6.749300,809.060600,0.325811,5.583852
7.249500,809.124500,0.331733,6.461212
7.750500,809.078200,0.320306,7.810881
8.250800,809.031800,0.331415,6.834372
8.750300,809.074400,0.349432,6.467761
9.249800,809.117000,0.369059,5.386053
9.749300,809.164200,0.372238,6.435424
10.249500,809.211500,0.365036,6.089444
10.750500,809.308500,0.367347,5.631569
11.250800,809.405600,0.368128,5.735177
11.750300,809.402600,0.399963,6.962724
12.249800,809.399600,0.390773,6.882141
12.749300,809.429000,0.383838,8.391065
13.249500,809.458400,0.382571,7.558359
13.750500,809.419800,0.401106,9.643488
14.250800,809.381300,0.415992,6.186603
14.750300,809.320100,0.416641,7.171554
15.249800,809.258800,0.405005,7.312317
15.749300,809.233800,0.450244,8.930619
16.249500,809.208800,0.474588,9.337707
16.750500,809.115700,0.481722,9.593785
17.250800,809.022600,0.551261,5.925448
17.750300,809.099700,0.549790,9.287378
18.249800,809.176900,0.535049,6.899691
18.749200,809.188700,0.546205,6.527120
19.249500,809.200500,0.568927,7.501898
19.750500,809.186200,0.589922,6.817965
20.250800,809.172000,0.627557,6.451322
20.750300,809.175300,0.659215,6.977604
21.249800,809.178600,0.719472,7.387190
21.749200,809.185700,0.761319,7.903824
22.249500,809.192800,0.817997,7.679765
22.750500,809.285700,0.890502,6.216925
23.250800,809.378600,0.901753,4.869214
23.750300,809.318200,0.913832,4.668105
24.249800,809.257700,0.931556,4.632515
24.749200,809.300600,0.929854,5.822045
25.249500,809.343400,0.909122,4.561240
25.750500,809.327500,0.881670,4.871172
26.250800,809.311500,0.849866,6.000899
26.750300,809.275300,0.820093,6.630016
27.249800,809.239000,0.786008,5.732998
27.749200,809.192100,0.766231,5.128202
28.249500,809.145100,0.756086,4.980799
28.750500,809.091200,0.754314,4.967248
29.250800,809.037200,0.744425,5.532418
29.750300,809.012800,0.714542,4.091545
30.249800,808.988300,0.715155,6.799689
30.749200,808.936100,0.723089,2.606186
31.249500,808.883900,0.741317,3.385184
31.750500,808.816000,0.756304,4.666823
32.250700,808.748100,0.825816,5.564899
32.750300,808.805500,0.804036,6.013837
33.249800,808.862900,0.821815,3.603918
33.749300,808.833800,0.839655,3.972036
34.249500,808.804700,0.849664,5.022414
34.750500,808.780200,0.824019,4.599766
35.250700,808.755700,0.833873,3.787619
35.750300,808.751900,0.828350,4.119038
36.249800,808.748000,0.777572,3.584880
36.749300,808.653300,0.760616,3.539450
37.249500,808.558500,0.778178,4.481492
37.750500,808.569600,0.756405,4.330971
38.250700,808.580700,0.721453,4.689121
38.750300,808.494600,0.748770,4.383134
39.249800,808.408500,0.813363,6.694743
39.749300,808.322400,0.822231,4.865436
40.249500,808.236300,0.831953,8.016206
40.750500,808.269900,0.837918,7.219670
41.250700,808.303600,0.878816,7.634327
41.750300,808.337200,0.923143,8.097797
42.249800,808.370800,1.022789,6.316570
42.749300,808.354400,1.204507,4.743942
43.249500,808.337900,1.373201,5.299754
43.750500,808.257300,1.535625,4.770698
44.250700,808.176800,1.674169,3.651594
44.750300,808.209800,1.755118,3.038767
45.249800,808.242700,1.850731,2.111714
45.749300,808.222100,1.969604,1.954827
46.249500,808.201500,1.988276,2.506932
46.750500,808.195700,1.940847,2.499053
47.250700,808.189800,1.805558,2.535112
47.750300,808.412000,1.776666,1.663254
48.249800,808.634200,1.772512,2.171010
48.749300,808.650700,1.704569,2.269626
49.249500,808.667200,1.551321,4.798290
49.750500,809.092700,1.578791,4.284600
50.500900,809.518300,1.639856,5.439044
51.500600,809.849600,1.731825,2.979864
52.500400,810.180900,1.719488,7.253182
53.500100,810.512200,1.827111,6.073235
54.249800,810.843500,1.883364,2.215666
54.749300,810.836100,1.846291,2.926043
55.249500,810.828600,1.699685,2.768670
55.750500,810.664800,1.551025,2.961493
56.250700,810.500900,1.414020,3.229017
56.750300,810.507500,1.307640,2.745510
57.249800,810.514100,1.221617,2.807492
57.749300,810.517400,1.185936,4.150262
58.249500,810.520700,1.173106,4.580185
58.750500,810.684400,1.152782,3.281448
59.250800,810.848000,1.100889,4.837038
59.750300,810.928200,1.039878,5.351085
60.249800,811.008400,0.958314,4.970609
60.749300,811.220500,0.909981,5.101237
61.249500,811.432500,0.866784,4.297224
61.750500,811.567800,0.827098,3.781988
62.250800,811.703200,0.789235,3.889036
62.750300,811.842700,0.755469,4.230841
63.249800,811.982200,0.729025,4.130376
63.749300,812.135700,0.730433,5.089246
64.249500,812.289300,0.728215,4.622976
64.750500,812.484500,0.742439,4.492157
65.250800,812.679700,0.751934,4.570673
65.750300,813.088100,0.751175,4.225964
66.000000,813.496500,0.750501,3.852299
0.000000,807.899700,0.535293,3.106670
0.249800,807.899700,0.522999,2.933720
0.749300,807.914800,0.500580,4.059194
1.249500,807.929900,0.483882,4.345806
1.750500,807.930400,0.454024,3.910379
2.250800,807.931000,0.417935,4.864655
2.750300,807.960900,0.401002,7.033832
3.249800,807.990800,0.394339,7.740434
3.749300,807.911000,0.384349,6.308870
4.249500,807.831200,0.377976,5.797169
4.750500,807.900900,0.367449,5.498962
5.250800,807.970600,0.366473,5.648076
5.750300,808.099500,0.354852,6.150857
6.249800,808.228400,0.348777,6.534047
6.749300,808.288000,0.379740,5.919637
7.249500,808.347600,0.380688,5.982828
7.750500,808.304400,0.376995,7.202168
8.250800,808.261200,0.382474,5.812567
8.750300,808.300900,0.389334,5.980084
9.249800,808.340500,0.396263,6.197337
9.749300,808.384500,0.399575,6.298278
10.249500,808.428500,0.401664,6.674763
10.750500,808.518900,0.401582,7.648852
11.250800,808.609300,0.402244,7.839256
11.750300,808.606500,0.426445,8.740180
12.249800,808.603700,0.422258,7.462965
12.749300,808.631000,0.403120,7.920392
13.249500,808.658400,0.395848,7.106064
13.750500,808.622500,0.408026,6.651770
14.250800,808.586700,0.416859,9.474433
14.750300,808.529600,0.420128,6.740792
15.249800,808.472600,0.409387,9.842473
15.749300,808.449300,0.413775,8.146566
16.249500,808.426100,0.471572,7.641623
16.750500,808.339300,0.476820,9.831977
17.250800,808.252600,0.545618,6.359171
17.750300,808.324500,0.568097,7.779859
18.249800,808.396300,0.556583,6.118472
18.749200,808.407300,0.550509,9.423623
19.249500,808.418300,0.570030,7.774189
19.750500,808.405000,0.576948,8.726819
20.250800,808.391700,0.589675,6.605317
20.750300,808.394800,0.613772,7.119173
21.249800,808.397800,0.638451,4.029668
21.749200,808.404500,0.658523,5.057642
22.249500,808.411100,0.695685,6.868006
22.750500,808.497600,0.748846,6.430138
23.250800,808.584100,0.777512,6.029914
23.750300,808.527800,0.787651,5.260656
24.249800,808.471600,0.804989,3.405997
24.749200,808.511500,0.801190,4.858539
25.249500,808.551400,0.799845,5.193822
25.750500,808.536500,0.794895,5.094094
26.250800,808.521700,0.783639,5.018541
26.750300,808.487900,0.775332,5.226606
27.249800,808.454200,0.765837,4.722389
27.749200,808.410400,0.755697,4.633195
28.249500,808.366700,0.748212,4.735920
28.750500,808.316500,0.735042,5.163802
29.250800,808.266200,0.713746,3.313320
29.750300,808.243500,0.707398,3.518363
30.249800,808.220700,0.712939,3.671702
30.749200,808.172100,0.719642,3.107040
31.249500,808.123500,0.725960,4.148556
31.750500,808.060300,0.757850,6.454234
32.250700,807.997100,0.784412,10.685082
32.750300,808.050500,0.789429,5.233106
33.249800,808.104000,0.796427,2.906851
33.749300,808.076900,0.822777,4.961615
34.249500,808.049800,0.829064,5.654980
34.750500,808.026900,0.815727,3.859507
35.250700,808.004100,0.819313,2.727514
35.750300,808.000600,0.833210,3.143122
36.249800,807.997000,0.776581,2.829944
36.749300,807.908700,0.749314,3.188291
37.249500,807.820500,0.757472,4.649672
37.750500,807.830800,0.708990,5.893662
38.250700,807.841200,0.669153,5.234117
38.750300,807.761000,0.688801,4.697408
39.249800,807.680800,0.719543,5.400126
39.749300,807.600700,0.758247,8.347121
40.249500,807.520500,0.772014,5.120217
40.750500,807.551800,0.772367,5.465695
41.250700,807.583100,0.789053,7.598599
41.750300,807.614400,0.847482,8.200426
42.249800,807.645800,0.942028,6.755420
42.749300,807.630400,1.102945,6.193715
43.249500,807.615100,1.235602,5.746221
43.750500,807.540100,1.380106,4.783550
44.250700,807.465100,1.535528,3.768644
44.750300,807.495800,1.629470,2.900295
45.249800,807.526500,1.713884,2.340281
45.749300,807.507300,1.827761,2.174114
46.249500,807.488100,1.876729,2.751300
46.750500,807.482700,1.829487,2.019901
47.250700,807.477200,1.809663,2.318769
47.750300,807.684100,1.827169,2.226792
48.249800,807.891000,1.838186,3.630543
48.749300,807.906300,1.765527,2.240094
49.249500,807.921700,1.685693,3.523022
49.750500,808.317900,1.698629,3.593705
50.500900,808.714100,1.753770,3.402818
51.500600,809.022600,1.823387,2.936916
52.500400,809.331100,1.946766,4.431353
53.500100,809.639600,1.905731,3.693375
54.249800,809.948100,1.798755,3.832126
54.749300,809.941200,1.684862,4.018795
55.249500,809.934300,1.572048,3.919830
55.750500,809.781700,1.436302,3.826168
56.250700,809.629200,1.333068,3.497798
56.750300,809.635300,1.252024,3.204757
57.249800,809.641400,1.191498,2.800914
57.749300,809.644500,1.153023,4.025980
58.249500,809.647600,1.147509,5.068376
58.750500,809.800000,1.130599,4.602341
59.250800,809.952400,1.116064,3.592041
59.750300,810.027000,1.044777,6.107674
60.249800,810.101700,0.967331,4.429099
60.749300,810.299100,0.935552,4.940716
61.249500,810.496600,0.906832,4.746349
61.750500,810.622600,0.877570,4.236199
62.250800,810.748600,0.852516,4.111001
62.750300,810.878500,0.830748,4.180956
63.249800,811.008400,0.813922,4.206166
63.749300,811.151400,0.817839,3.678033
64.249500,811.294300,0.808802,4.306187
64.750500,811.476100,0.817570,3.348642
65.250800,811.657900,0.828823,3.870941
65.750300,812.038100,0.887581,3.981142
66.000000,812.418400,0.919088,3.904763
0.000000,807.069200,0.563951,2.298567
0.249800,807.069200,0.557042,2.879821
0.749300,807.083200,0.545201,3.490466
1.249500,807.097200,0.539805,3.677873
1.750500,807.097700,0.521441,3.221056
2.250800,807.098200,0.503596,3.522737
2.750300,807.125900,0.491728,4.094600
3.249800,807.153700,0.482674,4.314125
3.749300,807.079700,0.469775,4.573049
4.249500,807.005800,0.455848,4.716762
4.750500,807.070400,0.440079,5.312493
5.250800,807.134900,0.435987,5.514007
5.750300,807.254400,0.430001,6.555628
6.249800,807.373800,0.426501,6.577075
6.749300,807.429000,0.455785,4.668897
7.249500,807.484200,0.458346,4.715724
7.750500,807.444200,0.455678,4.652492
8.250800,807.404200,0.455943,4.938395
8.750300,807.441000,0.452957,5.315946
9.249800,807.477700,0.458353,5.837274
9.749300,807.518400,0.457570,6.093256
10.249500,807.559200,0.454585,6.773631
10.750500,807.643000,0.460768,5.587834
11.250800,807.726700,0.458692,5.525352
11.750300,807.724100,0.460092,6.772221
12.249800,807.721500,0.456608,7.156064
12.749300,807.746900,0.446692,6.933615
13.249500,807.772200,0.429761,6.026898
13.750500,807.739000,0.433164,5.092711
14.250800,807.705800,0.443027,6.776895
14.750300,807.652900,0.448112,6.236212
15.249800,807.600100,0.440146,11.359378
15.749300,807.578500,0.432992,7.465230
16.249500,807.557000,0.457571,6.565099
16.750500,807.476600,0.469688,9.758860
17.250800,807.396200,0.527847,8.135960
17.750300,807.462800,0.558180,5.722443
18.249800,807.529400,0.571203,4.718538
18.749200,807.539600,0.577531,6.807640
19.249500,807.549800,0.597201,4.442143
19.750500,807.537500,0.605173,7.564055
20.250800,807.525100,0.607172,6.090199
20.750300,807.528000,0.622125,4.790866
21.249800,807.530800,0.643892,4.319470
21.749200,807.537000,0.648055,4.111226
22.249500,807.543100,0.645341,4.082525
22.750500,807.623300,0.671329,4.536206
23.250800,807.703400,0.685921,6.065228
23.750300,807.651300,0.707610,5.477427
24.249800,807.599100,0.726395,3.547602
24.749200,807.636100,0.725220,4.247094
25.249500,807.673100,0.729006,4.204828
25.750500,807.659300,0.730122,3.917296
26.250800,807.645600,0.727845,4.319268
26.750300,807.614300,0.724216,4.405647
27.249800,807.583000,0.719186,4.746426
27.749200,807.542500,0.715971,4.631546
28.249500,807.502000,0.708497,3.766531
28.750500,807.455400,0.701710,1.933849
29.250800,807.408900,0.697433,1.586826
29.750300,807.387800,0.709595,5.304483
30.249800,807.366700,0.715380,3.991509
30.749200,807.321700,0.718061,3.182347
31.249500,807.276600,0.725970,6.049600
31.750500,807.218000,0.761169,5.910650
32.250700,807.159500,0.775604,6.991974
32.750300,807.209000,0.766556,3.657261
33.249800,807.258500,0.763466,4.293876
33.749300,807.233400,0.780697,5.873366
34.249500,807.208300,0.782526,4.472342
34.750500,807.187100,0.790021,4.705094
35.250700,807.166000,0.782550,3.121135
35.750300,807.162700,0.793586,2.911588
36.249800,807.159400,0.758334,3.275273
36.749300,807.077600,0.726501,3.132001
37.249500,806.995900,0.731598,2.523905
37.750500,807.005400,0.691336,4.467527
38.250700,807.015000,0.661329,4.535740
38.750300,806.940700,0.673633,5.105931
39.249800,806.866400,0.687367,5.343680
39.749300,806.792100,0.701868,5.253666
40.249500,806.717800,0.717880,4.052865
40.750500,806.746800,0.722014,5.015953
41.250700,806.775900,0.746524,5.805621
41.750300,806.804900,0.801205,7.034268
42.249800,806.833900,0.871863,6.944829
42.749300,806.819700,0.994198,6.894027
43.249500,806.805500,1.098676,6.149873
43.750500,806.736000,1.228264,4.324266
44.250700,806.666500,1.370802,3.410090
44.750300,806.694900,1.469360,2.564086
45.249800,806.723400,1.549830,2.084460
45.749300,806.705600,1.646663,1.778326
46.249500,806.687800,1.710682,2.049858
46.750500,806.682800,1.731707,2.416904
47.250700,806.677700,1.763387,2.146628
47.750300,806.869500,1.774090,2.049171
48.249800,807.061200,1.770493,2.322665
48.749300,807.075400,1.761774,1.909875
49.249500,807.089600,1.752212,1.910387
49.750500,807.456800,1.764160,2.837146
50.500900,807.823900,1.844034,3.455454
51.500600,808.109800,1.918693,2.846309
52.500400,808.395600,1.878160,5.660643
53.500100,808.681500,1.741547,3.747793
54.249800,808.967300,1.669108,3.426402
54.749300,808.960900,1.561548,3.269225
55.249500,808.954500,1.450401,3.490246
55.750500,808.813200,1.354034,3.705180
56.250700,808.671800,1.279713,3.443363
56.750300,808.677500,1.222986,3.100463
57.249800,808.683200,1.179093,2.981293
57.749300,808.686000,1.153466,3.074057
58.249500,808.688900,1.134859,3.310956
58.750500,808.830100,1.115465,3.861171
59.250800,808.971300,1.110034,3.897499
59.750300,809.040500,1.084375,2.962005
60.249800,809.109700,1.024051,5.579372
60.749300,809.292600,0.975342,4.364353
61.249500,809.475500,0.957313,4.327405
61.750500,809.592300,0.934926,4.271791
62.250800,809.709100,0.916476,4.122632
62.750300,809.829500,0.901787,3.962558
63.249800,809.949800,0.891637,3.758141
63.749300,810.082300,0.895402,3.829065
64.249500,810.214800,0.886355,3.206757
64.750500,810.383200,0.888667,3.411913
65.250800,810.551600,0.898262,3.955242
65.750300,810.904000,0.951863,3.269918
66.000000,811.256400,0.977480,3.400566
0.000000,806.143500,0.625686,2.210134
0.249800,806.143500,0.622270,2.350198
0.749300,806.156400,0.616044,2.607017
1.249500,806.169300,0.618083,2.712281
1.750500,806.169700,0.618210,1.542658
2.250800,806.170200,0.610801,2.841982
2.750300,806.195800,0.582646,2.574205
3.249800,806.221300,0.570800,2.598844
3.749300,806.153200,0.559023,3.123566
4.249500,806.085000,0.543058,3.575874
4.750500,806.144500,0.526423,4.727328
5.250800,806.204000,0.526037,5.754159
5.750300,806.314100,0.524743,5.832260
6.249800,806.424200,0.522267,5.893066
6.749300,806.475000,0.543931,3.623963
7.249500,806.525900,0.546382,3.779550
7.750500,806.489100,0.544606,4.698863
8.250800,806.452200,0.544802,4.382028
8.750300,806.486000,0.533187,4.965413
9.249800,806.519900,0.532312,6.114530
9.749300,806.557500,0.523257,5.649722
10.249500,806.595000,0.519236,6.603107
10.750500,806.672200,0.529395,4.558349
11.250800,806.749400,0.527120,4.504772
11.750300,806.747000,0.518380,5.212793
12.249800,806.744600,0.521916,5.238710
12.749300,806.768000,0.520567,5.263747
13.249500,806.791300,0.497372,6.388580
13.750500,806.760700,0.493347,4.486761
14.250800,806.730100,0.509615,5.522852
14.750300,806.681400,0.516191,7.287706
15.249800,806.632700,0.466991,9.090080
15.749300,806.612800,0.493850,8.258945
16.249500,806.592900,0.517227,7.354103
16.750500,806.518900,0.520257,6.904470
17.250800,806.444800,0.547780,7.195619
17.750300,806.506200,0.566945,5.540837
18.249800,806.567500,0.571126,5.571974
18.749200,806.576900,0.587866,5.301599
19.249500,806.586300,0.601857,5.081216
19.750500,806.575000,0.627219,5.547516
20.250800,806.563600,0.629838,5.058685
20.750300,806.566200,0.644173,5.616961
21.249800,806.568900,0.646953,3.981628
21.749200,806.574500,0.650336,3.399408
22.249500,806.580200,0.657890,3.315277
22.750500,806.654000,0.666021,3.187281
23.250800,806.727900,0.664585,3.605858
23.750300,806.679800,0.676601,3.354008
24.249800,806.631800,0.681810,3.286850
24.749200,806.665900,0.685179,3.138686
25.249500,806.699900,0.691957,2.590237
25.750500,806.687300,0.694192,2.698909
26.250800,806.674600,0.692796,2.727786
26.750300,806.645800,0.692536,2.515371
27.249800,806.616900,0.691571,2.281020
27.749200,806.579600,0.690472,2.266987
28.249500,806.542300,0.692414,2.238401
28.750500,806.499400,0.693610,2.755107
29.250800,806.456500,0.699045,3.124535
29.750300,806.437000,0.711828,3.016220
30.249800,806.417600,0.704015,3.014913
30.749200,806.376100,0.704762,3.348239
31.249500,806.334600,0.711884,4.150895
31.750500,806.280600,0.726863,6.571239
32.250700,806.226600,0.749925,5.055635
32.750300,806.272300,0.749063,4.936160
33.249800,806.317900,0.764697,4.551086
33.749300,806.294800,0.777067,5.208656
34.249500,806.271600,0.768508,6.575326
34.750500,806.252100,0.745574,4.019832
35.250700,806.232700,0.732712,3.415409
35.750300,806.229600,0.738246,4.230822
36.249800,806.226600,0.720537,3.336961
36.749300,806.151200,0.708497,2.892547
37.249500,806.075900,0.710639,2.525819
37.750500,806.084700,0.696254,2.604077
38.250700,806.093500,0.673300,5.694484
38.750300,806.025100,0.674756,5.408585
39.249800,805.956600,0.685149,4.813905
39.749300,805.888100,0.692669,4.168105
40.249500,805.819700,0.701259,3.949125
40.750500,805.846400,0.703900,4.186185
41.250700,805.873200,0.728174,5.098302
41.750300,805.899900,0.766768,5.448122
42.249800,805.926700,0.813252,6.207502
42.749300,805.913600,0.896292,6.007677
43.249500,805.900500,0.969585,5.448290
43.750500,805.836400,1.070251,4.968892
44.250700,805.772400,1.199194,3.715565
44.750300,805.798600,1.288114,2.809015
45.249800,805.824800,1.366951,2.301818
45.749300,805.808400,1.449643,1.964067
46.249500,805.792000,1.509629,1.899329
46.750500,805.787400,1.544146,1.788670
47.250700,805.782700,1.598511,1.858150
47.750300,805.959400,1.621471,2.616648
48.249800,806.136100,1.621402,3.185066
48.749300,806.149200,1.649068,2.745419
49.249500,806.162300,1.690903,2.566505
49.750500,806.500600,1.732695,3.223674
50.500900,806.838900,1.728545,4.301727
51.500600,807.102400,1.729681,4.078142
52.500400,807.365800,1.708151,5.376193
53.500100,807.629200,1.588905,3.632494
54.249800,807.892600,1.522560,4.189261
54.749300,807.886700,1.446221,3.793587
55.249500,807.880800,1.371320,3.425719
55.750500,807.750500,1.303668,3.277548
56.250700,807.620300,1.247932,3.156835
56.750300,807.625500,1.206259,3.119774
57.249800,807.630700,1.175971,3.271738
57.749300,807.633400,1.153853,3.391689
58.249500,807.636000,1.135513,3.253707
58.750500,807.766100,1.122128,2.881423
59.250800,807.896200,1.112013,2.833167
59.750300,807.960000,1.100696,2.989427
60.249800,808.023700,1.085052,3.600950
60.749300,808.192300,1.060112,4.236059
61.249500,808.360900,1.013687,4.293470
61.750500,808.468500,0.989995,3.577480
62.250800,808.576100,0.977868,3.430366
62.750300,808.687000,0.966779,3.280325
63.249800,808.798000,0.958172,3.066072
63.749300,808.920000,0.951906,2.583760
64.249500,809.042100,0.951930,2.858689
64.750500,809.197300,0.947439,3.053058
65.250800,809.352500,0.949174,2.919865
65.750300,809.677200,0.994759,2.810022
66.000000,810.001900,1.017087,3.047019
0.000000,805.113000,0.714335,1.570635
0.249800,805.113000,0.700858,1.592424
0.749300,805.124800,0.670798,2.098072
1.249500,805.136600,0.662308,2.144911
1.750500,805.137000,0.669736,1.839957
2.250800,805.137500,0.680703,1.957489
2.750300,805.160800,0.675946,2.336509
3.249800,805.184200,0.656290,2.129177
3.749300,805.121900,0.645119,2.507984
4.249500,805.059500,0.630472,2.979908
4.750500,805.114000,0.620450,4.678405
5.250800,805.168400,0.622003,4.795115
5.750300,805.269200,0.620707,4.797088
6.249800,805.370000,0.617703,5.032073
6.749300,805.416600,0.628445,3.934005
7.249500,805.463100,0.629336,3.159706
7.750500,805.429400,0.626719,3.164273
8.250800,805.395600,0.625307,3.818157
8.750300,805.426600,0.613586,3.471696
9.249800,805.457600,0.607148,3.611706
9.749300,805.492000,0.606598,5.030774
10.249500,805.526400,0.603886,6.049598
10.750500,805.597100,0.606868,4.890578
11.250800,805.667800,0.603528,4.872866
11.750300,805.665600,0.597897,3.557536
12.249800,805.663400,0.599413,4.737935
12.749300,805.684800,0.590992,6.224617
13.249500,805.706200,0.571991,5.259083
13.750500,805.678100,0.576137,5.614765
14.250800,805.650100,0.577127,4.702100
14.750300,805.605500,0.569178,5.615707
15.249800,805.560900,0.550993,7.728826
15.749300,805.542700,0.544827,4.944111
16.249500,805.524500,0.572125,7.649628
16.750500,805.456700,0.574531,7.201216
17.250800,805.388900,0.559992,7.515173
17.750300,805.445100,0.582399,4.372770
18.249800,805.501300,0.583551,4.874533
18.749200,805.509900,0.595618,4.592634
19.249500,805.518500,0.612273,4.423790
19.750500,805.508100,0.632723,4.364831
20.250800,805.497700,0.646348,5.077203
20.750300,805.500100,0.654175,5.871497
21.249800,805.502500,0.652856,5.027626
21.749200,805.507700,0.659323,4.249725
22.249500,805.512900,0.667532,3.861287
22.750500,805.580500,0.671148,4.083929
23.250800,805.648100,0.668149,4.058134
23.750300,805.604100,0.676414,3.417811
24.249800,805.560100,0.679611,3.054332
24.749200,805.591300,0.680317,2.837980
25.249500,805.622500,0.682163,2.549948
25.750500,805.610900,0.686243,2.436245
26.250800,805.599300,0.687965,2.559113
26.750300,805.572900,0.688540,2.410200
27.249800,805.546500,0.690004,2.626422
27.749200,805.512300,0.693296,2.553445
28.249500,805.478100,0.695481,2.666050
28.750500,805.438800,0.698555,2.712240
29.250800,805.399600,0.703187,3.296730
29.750300,805.381800,0.706908,3.535233
30.249800,805.364000,0.708850,3.114769
30.749200,805.326000,0.711860,3.116642
31.249500,805.288000,0.715072,3.492437
31.750500,805.238600,0.723472,3.243913
32.250700,805.189100,0.723096,3.278233
32.750300,805.230900,0.722094,3.327343
33.249800,805.272700,0.721076,2.886099
33.749300,805.251500,0.725952,3.470278
34.249500,805.230300,0.720975,4.466138
34.750500,805.212500,0.707502,2.657283
35.250700,805.194600,0.706452,3.284381
35.750300,805.191800,0.711065,4.193689
36.249800,805.189000,0.697638,2.798336
36.749300,805.120100,0.694093,2.207010
37.249500,805.051100,0.705135,3.769703
37.750500,805.059200,0.710259,2.923776
38.250700,805.067200,0.699562,2.539450
38.750300,805.004600,0.693958,3.654175
39.249800,804.941900,0.690753,3.255343
39.749300,804.879200,0.691407,4.239264
40.249500,804.816500,0.693448,4.546505
40.750500,804.841000,0.702731,3.263403
41.250700,804.865500,0.719244,4.283905
41.750300,804.890000,0.750854,4.041899
42.249800,804.914500,0.777789,4.738893
42.749300,804.902500,0.825446,4.898026
43.249500,804.890500,0.873010,4.814817
43.750500,804.831800,0.946736,4.370971
44.250700,804.773200,1.041718,4.027543
44.750300,804.797200,1.112516,3.127904
45.249800,804.821200,1.175508,2.688799
45.749300,804.806200,1.242339,1.978540
46.249500,804.791200,1.293295,1.839168
46.750500,804.786900,1.334439,2.000033
47.250700,804.782700,1.393019,2.485088
47.750300,804.944400,1.416300,2.225562
48.249800,805.106200,1.423395,2.660956
48.749300,805.118200,1.453883,3.018443
49.249500,805.130200,1.514901,3.134230
49.750500,805.440000,1.549577,3.270999
50.500900,805.749700,1.557143,4.114795
51.500600,805.990900,1.545436,4.361114
52.500400,806.232100,1.544661,4.321065
53.500100,806.473300,1.498989,2.652140
54.249800,806.714500,1.393286,3.228563
54.749300,806.709100,1.360560,3.643560
55.249500,806.703700,1.307482,3.071729
55.750500,806.584400,1.260758,2.836731
56.250700,806.465100,1.223464,2.811848
56.750300,806.469900,1.193228,2.962822
57.249800,806.474700,1.168452,3.197127
57.749300,806.477100,1.151483,3.192994
58.249500,806.479500,1.134086,3.040677
58.750500,806.598700,1.120390,2.662073
59.250800,806.717800,1.112248,2.378639
59.750300,806.776200,1.108421,2.266104
60.249800,806.834600,1.097456,2.426769
60.749300,806.988900,1.090387,2.429778
61.249500,807.143300,1.074242,2.197403
61.750500,807.241800,1.057683,3.522366
62.250800,807.340300,1.032085,2.761409
62.750300,807.441900,1.019384,2.344680
63.249800,807.543500,1.011630,2.172624
63.749300,807.655200,1.004749,2.082382
64.249500,807.767000,0.998487,1.987711
64.750500,807.909100,0.995188,2.124625
65.250800,808.051200,0.991767,2.218375
65.750300,808.348500,1.026882,3.253803
66.000000,808.645800,1.041655,3.216143
0.000000,803.967200,0.804014,0.744010
0.249800,803.967200,0.784442,0.857967
0.749300,803.978000,0.745650,1.311075
1.249500,803.988700,0.728160,1.626229
1.750500,803.989100,0.732897,1.736574
2.250800,803.989500,0.755030,1.316863
2.750300,804.010700,0.756073,1.513531
3.249800,804.032000,0.733327,1.885346
3.749300,803.975300,0.724051,1.981921
4.249500,803.918600,0.711496,2.322522
4.750500,803.968100,0.706430,3.590226
5.250800,804.017600,0.707927,3.640968
5.750300,804.109200,0.706355,3.441371
6.249800,804.200800,0.704248,3.341978
6.749300,804.243100,0.709569,3.411848
7.249500,804.285500,0.710748,3.397564
7.750500,804.254800,0.705514,3.203844
8.250800,804.224100,0.699770,3.770589
8.750300,804.252300,0.696451,3.405714
9.249800,804.280500,0.693234,2.928668
9.749300,804.311700,0.686601,3.603873
10.249500,804.343000,0.688503,5.490170
10.750500,804.407200,0.687122,5.029327
11.250800,804.471400,0.681311,4.278875
11.750300,804.469400,0.674434,4.429930
12.249800,804.467400,0.668142,5.219074
12.749300,804.486900,0.661783,4.588227
13.249500,804.506300,0.660659,3.840766
13.750500,804.480800,0.656537,4.680826
14.250800,804.455300,0.653699,6.025134
14.750300,804.414800,0.649279,6.314381
15.249800,804.374300,0.645768,4.469547
15.749300,804.357800,0.640622,5.213308
16.249500,804.341200,0.638192,4.350207
16.750500,804.279600,0.635259,4.702740
17.250800,804.218000,0.626966,3.920320
17.750300,804.269000,0.621366,5.558598
18.249800,804.320100,0.615879,5.261460
18.749200,804.327900,0.626748,5.423037
19.249500,804.335700,0.636830,3.138929
19.750500,804.326300,0.647927,2.437343
20.250800,804.316800,0.662501,3.513613
20.750300,804.319000,0.666095,4.503753
21.249800,804.321200,0.665011,4.069214
21.749200,804.325900,0.670165,3.702414
22.249500,804.330600,0.675397,3.411110
22.750500,804.392100,0.681510,4.230787
23.250800,804.453500,0.679865,4.076640
23.750300,804.413600,0.685394,3.229808
24.249800,804.373600,0.688867,2.843427
24.749200,804.401900,0.689514,2.598929
25.249500,804.430300,0.691532,2.647093
25.750500,804.419700,0.696678,2.190320
26.250800,804.409200,0.700849,2.294030
26.750300,804.385200,0.702050,2.531396
27.249800,804.361200,0.703503,2.641432
27.749200,804.330100,0.704393,2.666245
28.249500,804.299100,0.707642,2.581906
28.750500,804.263400,0.709021,2.394476
29.250800,804.227700,0.712957,2.917666
29.750300,804.211500,0.715770,3.135411
30.249800,804.195300,0.717882,3.157258
30.749200,804.160800,0.719866,3.908064
31.249500,804.126300,0.721693,3.961405
31.750500,804.081400,0.725296,3.488382
32.250700,804.036400,0.732384,3.261464
32.750300,804.074400,0.731341,3.742139
33.249800,804.112400,0.722916,3.628285
33.749300,804.093100,0.716861,3.331546
34.249500,804.073900,0.713462,2.991917
34.750500,804.057700,0.693207,3.540355
35.250700,804.041400,0.689058,3.799031
35.750300,804.038900,0.679038,3.374216
36.249800,804.036400,0.677456,2.824742
36.749300,803.973700,0.680924,2.910984
37.249500,803.911000,0.694450,2.987731
37.750500,803.918300,0.707482,1.960331
38.250700,803.925700,0.714336,2.429335
38.750300,803.868700,0.725484,2.689293
39.249800,803.811700,0.709610,2.392050
39.749300,803.754800,0.706359,4.336952
40.249500,803.697800,0.704515,2.805842
40.750500,803.720100,0.702127,4.704933
41.250700,803.742300,0.720479,3.301139
41.750300,803.764600,0.745095,3.949096
42.249800,803.786800,0.764114,3.195467
42.749300,803.775900,0.788557,3.806374
43.249500,803.765000,0.818184,3.886248
43.750500,803.711700,0.861912,3.817406
44.250700,803.658400,0.925599,3.501627
44.750300,803.680300,0.976160,3.029731
45.249800,803.702100,1.020252,2.362519
45.749300,803.688400,1.068551,2.035691
46.249500,803.674800,1.105838,1.543757
46.750500,803.670900,1.140703,1.697062
47.250700,803.667100,1.190558,2.098555
47.750300,803.814100,1.206534,3.505117
48.249800,803.961100,1.216037,3.603718
48.749300,803.972000,1.247057,3.985857
49.249500,803.982900,1.311576,4.503043
49.750500,804.264400,1.362024,4.392491
50.500900,804.545900,1.345773,4.840914
51.500600,804.765100,1.352138,4.444425
52.500400,804.984300,1.365415,4.101414
53.500100,805.203500,1.330771,4.641995
54.249800,805.422700,1.297633,2.788584
54.749300,805.417800,1.279842,3.112504
55.249500,805.412900,1.246277,2.840152
55.750500,805.304500,1.214384,2.805061
56.250700,805.196100,1.191811,2.777429
56.750300,805.200400,1.174658,2.718311
57.249800,805.204800,1.159253,2.673427
57.749300,805.207000,1.145367,2.669258
58.249500,805.209200,1.131296,2.604348
58.750500,805.317400,1.119305,2.375751
59.250800,805.425700,1.110207,2.086765
59.750300,805.478800,1.103811,1.842983
60.249800,805.531800,1.099673,1.635643
60.749300,805.672100,1.095655,1.872523
61.249500,805.812400,1.088200,1.576268
61.750500,805.901900,1.079846,1.835541
62.250800,805.991500,1.071499,1.790618
62.750300,806.083800,1.062698,1.884906
63.249800,806.176100,1.051164,1.638458
63.749300,806.277600,1.043174,1.586652
64.249500,806.379200,1.036783,1.536057
64.750500,806.508400,1.031699,1.555467
65.250800,806.637500,1.047142,1.842224
65.750300,806.907700,1.047893,2.627297
66.000000,807.177900,1.048095,3.102857
0.000000,802.694800,0.876010,1.334112
0.249800,802.694800,0.859488,1.149720
0.749300,802.704400,0.824708,1.011222
1.249500,802.714100,0.800772,1.284390
1.750500,802.714400,0.801351,1.045166
2.250800,802.714800,0.814488,1.356795
2.750300,802.733900,0.817665,1.473652
3.249800,802.753100,0.803902,1.742954
3.749300,802.702000,0.795375,1.741417
4.249500,802.650900,0.784828,1.999577
4.750500,802.695500,0.780779,2.924691
5.250800,802.740100,0.781973,2.916405
5.750300,802.822600,0.782654,2.968631
6.249800,802.905100,0.782015,3.038259
6.749300,802.943300,0.776916,3.621332
7.249500,802.981400,0.767915,4.159421
7.750500,802.953800,0.765588,3.768557
8.250800,802.926100,0.760189,3.604283
8.750300,802.951500,0.758585,3.425642
9.249800,802.976900,0.763106,3.506109
9.749300,803.005000,0.757259,3.798886
10.249500,803.033200,0.742710,4.101680
10.750500,803.091100,0.738153,4.197878
11.250800,803.148900,0.734947,3.988528
11.750300,803.147100,0.728426,3.746436
12.249800,803.145300,0.721129,4.408480
12.749300,803.162800,0.721294,4.634435
13.249500,803.180300,0.717376,3.994043
13.750500,803.157400,0.712240,2.935319
14.250800,803.134400,0.710039,3.451545
14.750300,803.097900,0.707608,3.182111
15.249800,803.061400,0.699988,3.611415
15.749300,803.046500,0.687643,4.289129
16.249500,803.031600,0.686451,4.524622
16.750500,802.976100,0.687832,3.935607
17.250800,802.920600,0.683493,3.930279
17.750300,802.966600,0.665491,5.033051
18.249800,803.012600,0.683439,3.678302
18.749200,803.019600,0.685348,3.874326
19.249500,803.026700,0.676651,3.966546
19.750500,803.018200,0.681992,3.934332
20.250800,803.009700,0.684484,3.934011
20.750300,803.011600,0.683792,4.085782
21.249800,803.013600,0.686214,3.659852
21.749200,803.017800,0.693172,3.567269
22.249500,803.022100,0.697469,3.679838
22.750500,803.077400,0.700553,3.842531
23.250800,803.132800,0.699316,3.771753
23.750300,803.096800,0.706114,2.868146
24.249800,803.060800,0.708759,2.660781
24.749200,803.086300,0.709654,2.552867
25.249500,803.111800,0.711654,2.592260
25.750500,803.102300,0.716749,2.673599
26.250800,803.092800,0.720090,2.442927
26.750300,803.071200,0.721887,2.258728
27.249800,803.049600,0.723002,2.046526
27.749200,803.021600,0.725737,2.196434
28.249500,802.993700,0.727142,1.990459
28.750500,802.961500,0.727985,1.902422
29.250800,802.929300,0.728755,2.407665
29.750300,802.914800,0.730227,2.482361
30.249800,802.900200,0.733824,2.780231
30.749200,802.869100,0.737751,3.344165
31.249500,802.838000,0.739530,3.357753
31.750500,802.797500,0.737503,3.428817
32.250700,802.757100,0.738257,3.328683
32.750300,802.791300,0.739338,3.095044
33.249800,802.825500,0.735011,2.960641
33.749300,802.808100,0.723861,2.966801
34.249500,802.790800,0.718363,2.831234
34.750500,802.776200,0.700640,3.305859
35.250700,802.761600,0.687127,3.689341
35.750300,802.759300,0.682613,3.452788
36.249800,802.757000,0.680595,3.179553
36.749300,802.700500,0.682488,3.314923
37.249500,802.644100,0.690860,2.778147
37.750500,802.650700,0.698784,2.191941
38.250700,802.657300,0.713267,2.425737
38.750300,802.606000,0.729899,2.293562
39.249800,802.554700,0.738766,2.763123
39.749300,802.503400,0.735545,1.956240
40.249500,802.452000,0.711287,2.852675
40.750500,802.472100,0.711363,2.488698
41.250700,802.492100,0.718629,3.041572
41.750300,802.512200,0.739478,3.711272
42.249800,802.532200,0.757982,2.359858
42.749300,802.522400,0.771959,2.777681
43.249500,802.512600,0.789230,3.206185
43.750500,802.464600,0.814965,3.358315
44.250700,802.416600,0.852957,3.276074
44.750300,802.436200,0.886998,3.298197
45.249800,802.455900,0.917523,2.936700
45.749300,802.443600,0.948016,2.783282
46.249500,802.431300,0.973501,2.383955
46.750500,802.427800,0.999838,2.180676
47.250700,802.424300,1.034897,2.098165
47.750300,802.556800,1.046288,3.105194
48.249800,802.689200,1.053257,2.992688
48.749300,802.699000,1.076858,3.457684
49.249500,802.708800,1.147531,2.990868
49.750500,802.962400,1.196226,4.780884
50.500900,803.216000,1.165331,5.904458
51.500600,803.413500,1.186005,4.682729
52.500400,803.610900,1.211514,4.042749
53.500100,803.808400,1.218296,2.873236
54.249800,804.005800,1.222128,2.689775
54.749300,804.001400,1.209965,2.726821
55.249500,803.997000,1.191150,2.702242
55.750500,803.899300,1.173323,2.668560
56.250700,803.801700,1.161151,2.629422
56.750300,803.805600,1.151126,2.511074
57.249800,803.809500,1.141178,2.343863
57.749300,803.811500,1.131887,2.124153
58.249500,803.813500,1.122196,1.919200
58.750500,803.911000,1.113531,1.698590
59.250800,804.008500,1.106059,1.676011
59.750300,804.056300,1.099828,1.634087
60.249800,804.104100,1.094217,1.566452
60.749300,804.230500,1.090457,1.474907
61.249500,804.356800,1.087460,1.454317
61.750500,804.437500,1.082706,1.556315
62.250800,804.518200,1.078323,1.460978
62.750300,804.601300,1.072494,1.535520
63.249800,804.684400,1.065987,1.374459
63.749300,804.775900,1.059482,1.401822
64.249500,804.867400,1.051590,1.358050
64.750500,804.983800,1.049067,1.188922
65.250800,805.100100,1.087779,1.263080
65.750300,805.343500,1.082218,1.893982
66.000000,805.586900,1.078350,2.128566
0.000000,801.282800,0.948143,1.663772
0.249800,801.282800,0.929357,1.266105
0.749300,801.291500,0.896582,1.360933
1.249500,801.300100,0.856877,1.300169
1.750500,801.300400,0.851690,1.452982
2.250800,801.300700,0.868192,1.231848
2.750300,801.317800,0.872935,1.327391
3.249800,801.334800,0.864492,1.340542
3.749300,801.289300,0.856944,1.326716
4.249500,801.243800,0.848416,1.484359
4.750500,801.283600,0.842622,2.186262
5.250800,801.323300,0.840870,2.934200
5.750300,801.396800,0.839120,3.226422
6.249800,801.470300,0.836060,3.129426
6.749300,801.504300,0.830305,2.905407
7.249500,801.538300,0.823574,2.956380
7.750500,801.513700,0.820023,2.968342
8.250800,801.489100,0.816224,3.088181
8.750300,801.511700,0.813590,3.412439
9.249800,801.534300,0.811033,3.434297
9.749300,801.559400,0.804605,3.228590
10.249500,801.584500,0.795135,3.237338
10.750500,801.636100,0.790577,3.561786
11.250800,801.687600,0.787961,3.607317
11.750300,801.686000,0.782904,3.614135
12.249800,801.684400,0.778152,3.341486
12.749300,801.700000,0.776305,3.055016
13.249500,801.715600,0.772446,3.119657
13.750500,801.695200,0.767805,3.283374
14.250800,801.674700,0.765112,2.817130
14.750300,801.642200,0.762417,2.727263
15.249800,801.609700,0.757942,2.884224
15.749300,801.596400,0.757409,2.948770
16.249500,801.583100,0.758494,2.593450
16.750500,801.533600,0.753515,2.427812
17.250800,801.484200,0.746398,2.398052
17.750300,801.525100,0.744822,2.305786
18.249800,801.566100,0.742610,2.353383
18.749200,801.572400,0.739181,2.392462
19.249500,801.578700,0.739853,2.248834
19.750500,801.571100,0.739302,2.333080
20.250800,801.563500,0.738509,2.350435
20.750300,801.565300,0.739161,2.310920
21.249800,801.567000,0.739521,2.465518
21.749200,801.570800,0.739859,2.540710
22.249500,801.574600,0.741048,2.520277
22.750500,801.623900,0.742018,2.508612
23.250800,801.673300,0.742118,2.551546
23.750300,801.641200,0.745004,2.549748
24.249800,801.609100,0.747235,2.475849
24.749200,801.631800,0.747846,2.508672
25.249500,801.654600,0.748931,2.490907
25.750500,801.646100,0.750612,2.547256
26.250800,801.637700,0.753516,2.535048
26.750300,801.618400,0.753920,2.403057
27.249800,801.599100,0.755291,2.189475
27.749200,801.574200,0.756126,2.136585
28.249500,801.549300,0.757568,1.904208
28.750500,801.520600,0.755708,2.382841
29.250800,801.491900,0.755072,2.637954
29.750300,801.478900,0.753257,2.916186
30.249800,801.466000,0.752071,2.743059
30.749200,801.438200,0.754537,2.540915
31.249500,801.410500,0.756063,2.909920
31.750500,801.374500,0.752338,2.832780
32.250700,801.338400,0.748303,2.677278
32.750300,801.368900,0.749103,2.712205
33.249800,801.399400,0.738960,2.777054
33.749300,801.383900,0.728338,2.617399
34.249500,801.368500,0.721718,2.625388
34.750500,801.355400,0.703905,2.875527
35.250700,801.342400,0.692334,3.919638
35.750300,801.340400,0.689208,3.805721
36.249800,801.338300,0.684737,3.179228
36.749300,801.288000,0.688117,2.781957
37.249500,801.237700,0.689251,2.719797
37.750500,801.243600,0.694036,2.504000
38.250700,801.249500,0.708339,1.766265
38.750300,801.203700,0.732257,2.218189
39.249800,801.158000,0.745089,1.921266
39.749300,801.112300,0.742532,2.166401
40.249500,801.066500,0.728466,2.075382
40.750500,801.084400,0.728490,1.548622
41.250700,801.102300,0.732302,2.173243
41.750300,801.120100,0.735786,1.729968
42.249800,801.138000,0.748672,2.496990
42.749300,801.129200,0.762799,2.446935
43.249500,801.120500,0.775163,2.662222
43.750500,801.077700,0.793245,3.007092
44.250700,801.034900,0.817349,3.132178
44.750300,801.052400,0.838584,3.303070
45.249800,801.069900,0.858075,3.006600
45.749300,801.059000,0.878949,2.882635
46.249500,801.048100,0.897938,2.675201
46.750500,801.045000,0.917298,2.364325
47.250700,801.041900,0.937616,2.238520
47.750300,801.159900,0.945689,2.467727
48.249800,801.277900,0.947147,2.745068
48.749300,801.286600,0.962283,3.100685
49.249500,801.295400,1.021943,3.301667
49.750500,801.521400,1.056865,3.328234
50.500900,801.747400,1.056640,3.939666
51.500600,801.923400,1.108508,4.645289
52.500400,802.099400,1.150679,3.562746
53.500100,802.275400,1.135437,3.959073
54.249800,802.451300,1.185174,2.185332
54.749300,802.447400,1.182407,2.516128
55.249500,802.443500,1.153584,2.526011
55.750500,802.356400,1.137471,2.338813
56.250700,802.269400,1.127164,2.269815
56.750300,802.272900,1.121087,2.067839
57.249800,802.276400,1.114700,1.933036
57.749300,802.278200,1.108974,1.842814
58.249500,802.279900,1.103684,1.768068
58.750500,802.366800,1.098704,1.698262
59.250800,802.453800,1.093700,1.631815
59.750300,802.496400,1.089813,1.556586
60.249800,802.539000,1.086248,1.485899
60.749300,802.651600,1.082776,1.415160
61.249500,802.764200,1.079702,1.342622
61.750500,802.836100,1.077257,1.318815
62.250800,802.908000,1.074952,1.312198
62.750300,802.982100,1.071501,1.329636
63.249800,803.056200,1.068029,1.344746
63.749300,803.137700,1.063682,1.369440
64.249500,803.219300,1.055410,1.460610
64.750500,803.323000,1.057822,1.523262
65.250800,803.426700,1.113426,1.291884
65.750300,803.643600,1.096833,1.325535
66.000000,803.860500,1.091616,2.052927
0.000000,799.717600,1.024406,1.829111
0.249800,799.717600,1.013499,1.879667
0.749300,799.725200,0.993155,1.382056
1.249500,799.732800,0.899538,1.301757
1.750500,799.733000,0.899659,1.742346
2.250800,799.733300,0.918058,1.107421
2.750300,799.748300,0.921282,1.249928
3.249800,799.763300,0.916891,1.347212
3.749300,799.723300,0.911142,1.381729
4.249500,799.683300,0.904313,1.430260
4.750500,799.718200,0.898587,1.565749
5.250800,799.753200,0.894573,1.726040
5.750300,799.817900,0.890472,1.866164
6.249800,799.882600,0.886667,2.006283
6.749300,799.912500,0.882778,2.099494
7.249500,799.942400,0.876900,2.140485
7.750500,799.920700,0.871323,2.196868
8.250800,799.899000,0.865286,2.269473
8.750300,799.918900,0.859346,2.420260
9.249800,799.938800,0.854418,2.428954
9.749300,799.960900,0.849062,2.467395
10.249500,799.983000,0.842226,2.595952
10.750500,800.028300,0.837354,2.759450
11.250800,800.073700,0.833849,2.891862
11.750300,800.072300,0.829365,3.088430
12.249800,800.070900,0.824770,3.290551
12.749300,800.084600,0.820774,3.444804
13.249500,800.098300,0.817449,3.457190
13.750500,800.080300,0.814138,3.499911
14.250800,800.062300,0.810680,3.594552
14.750300,800.033700,0.808024,3.504168
15.249800,800.005100,0.805325,3.459388
15.749300,799.993400,0.802516,3.400931
16.249500,799.981700,0.800677,3.297556
16.750500,799.938200,0.799193,3.192199
17.250800,799.894700,0.795802,2.999732
17.750300,799.930800,0.792190,2.673747
18.249800,799.966800,0.790175,2.484203
18.749200,799.972300,0.788605,2.391884
19.249500,799.977900,0.786487,2.292539
19.750500,799.971200,0.785341,2.241325
20.250800,799.964500,0.784977,2.183944
20.750300,799.966100,0.784475,2.131807
21.249800,799.967600,0.784013,2.089721
21.749200,799.970900,0.783985,2.081523
22.249500,799.974300,0.784343,2.137697
22.750500,800.017700,0.784754,2.253343
23.250800,800.061100,0.783059,2.364272
23.750300,800.032800,0.782940,2.405209
24.249800,800.004600,0.785870,2.358390
24.749200,800.024600,0.788003,2.234597
25.249500,800.044600,0.786722,2.394155
25.750500,800.037200,0.784447,2.538145
26.250800,800.029700,0.785089,2.576169
26.750300,800.012800,0.787462,2.430955
27.249800,799.995900,0.784537,2.436646
27.749200,799.973900,0.784222,2.508340
28.249500,799.952000,0.782020,2.803600
28.750500,799.926800,0.777596,3.115590
29.250800,799.901500,0.774970,3.329765
29.750300,799.890100,0.771958,3.388929
30.249800,799.878700,0.768292,2.632007
30.749200,799.854300,0.767656,2.379689
31.249500,799.829900,0.769288,2.454604
31.750500,799.798200,0.764087,2.513736
32.250700,799.766500,0.762175,2.406066
32.750300,799.793300,0.760181,2.547162
33.249800,799.820100,0.748603,2.471064
33.749300,799.806500,0.736667,2.828312
34.249500,799.792900,0.729498,2.984014
34.750500,799.781500,0.712216,3.399402
35.250700,799.770000,0.703592,4.141924
35.750300,799.768200,0.699616,3.726150
36.249800,799.766400,0.693813,3.410391
36.749300,799.722200,0.694089,3.364065
37.249500,799.677900,0.693396,2.673465
37.750500,799.683100,0.695384,2.359240
38.250700,799.688200,0.704186,1.798821
38.750300,799.648000,0.722760,1.596817
39.249800,799.607800,0.738271,1.170904
39.749300,799.567600,0.739311,2.159182
40.249500,799.527300,0.727173,2.014249
40.750500,799.543000,0.728918,1.611616
41.250700,799.558700,0.731897,1.722386
41.750300,799.574500,0.736781,1.649850
42.249800,799.590200,0.749088,2.279751
42.749300,799.582500,0.769887,2.448574
43.249500,799.574800,0.779934,2.244343
43.750500,799.537200,0.785724,2.738277
44.250700,799.499500,0.798154,2.855743
44.750300,799.514900,0.809327,2.797194
45.249800,799.530300,0.825131,2.791028
45.749300,799.520700,0.844291,2.896270
46.249500,799.511100,0.859657,2.977781
46.750500,799.508300,0.873041,2.773243
47.250700,799.505600,0.886371,2.830998
47.750300,799.609400,0.891515,2.834780
48.249800,799.713300,0.890898,2.913391
48.749300,799.721000,0.901594,3.362414
49.249500,799.728700,0.947185,3.543341
49.750500,799.927500,0.954829,3.423342
50.500900,800.126300,0.906309,5.041857
51.500600,800.281100,0.976901,4.240356
52.500400,800.435900,1.094747,3.301334
53.500100,800.590700,1.114828,4.114492
54.249800,800.745500,1.124489,2.423844
54.749300,800.742100,1.125098,2.341206
55.249500,800.738600,1.110361,2.182783
55.750500,800.662000,1.096055,2.199720
56.250700,800.585500,1.090039,1.783893
56.750300,800.588600,1.089805,1.704842
57.249800,800.591600,1.086609,1.623061
57.749300,800.593200,1.083771,1.582226
58.249500,800.594700,1.081745,1.559385
58.750500,800.671200,1.079731,1.547906
59.250800,800.747700,1.078607,1.484176
59.750300,800.785100,1.077295,1.442578
60.249800,800.822600,1.075304,1.419878
60.749300,800.921700,1.072948,1.409002
61.249500,801.020700,1.070917,1.415504
61.750500,801.084000,1.069363,1.434693
62.250800,801.147200,1.067971,1.430434
62.750300,801.212400,1.066533,1.422733
63.249800,801.277600,1.064798,1.303267
63.749300,801.349300,1.062336,1.151961
64.249500,801.421100,1.055573,1.221301
64.750500,801.512300,1.062908,1.359557
65.250800,801.603500,1.135948,1.435055
65.750300,801.794300,1.077123,1.430648
66.000000,801.985100,1.047551,1.926474
0.000000,798.894800,1.061989,2.234718
0.249800,798.898400,1.054961,2.007665
0.749300,798.905400,1.042778,1.452612
1.249500,798.909100,0.921188,1.253908
1.750500,798.909400,0.922327,1.859920
2.250800,798.916500,0.942990,1.005925
2.750300,798.930500,0.945755,1.303120
3.249800,798.918800,0.943226,1.410183
3.749300,798.881500,0.938420,1.472927
4.249500,798.879100,0.932840,1.470894
4.750500,798.911700,0.927723,1.483952
5.250800,798.958200,0.922307,1.502178
5.750300,799.018400,0.916953,1.576039
6.249800,799.062500,0.912193,1.609858
6.749300,799.090400,0.908478,1.741332
7.249500,799.094200,0.903143,1.880957
7.750500,799.074000,0.898151,1.977973
8.250800,799.073200,0.892621,2.072804
8.750300,799.091800,0.885232,2.176279
9.249800,799.111300,0.878580,2.263952
9.749300,799.131900,0.873696,2.365373
10.249500,799.163300,0.867077,2.653571
10.750500,799.205600,0.860616,2.753955
11.250800,799.226100,0.855524,2.813749
11.750300,799.224800,0.850807,2.925575
12.249800,799.230500,0.845699,2.994226
12.749300,799.243300,0.840779,3.153811
13.249500,799.241300,0.837985,3.284286
13.750500,799.224600,0.835935,3.423407
14.250800,799.202800,0.831918,3.555555
14.750300,799.176200,0.828628,3.575263
15.249800,799.157400,0.826776,3.587044
15.749300,799.146500,0.822012,3.577109
16.249500,799.120800,0.819313,3.593941
16.750500,799.080200,0.818493,3.517335
17.250800,799.076700,0.816732,3.371290
17.750300,799.110300,0.812457,3.109551
18.249800,799.129700,0.812047,3.021340
18.749200,799.134900,0.812375,2.944865
19.249500,799.134300,0.810154,2.873535
19.750500,799.128100,0.809618,2.726354
20.250800,799.125700,0.809789,2.665737
20.750300,799.127100,0.808401,2.572720
21.249800,799.129400,0.807959,2.486505
21.749200,799.132500,0.807891,2.507757
22.249500,799.154300,0.808271,2.452623
22.750500,799.194700,0.808921,2.549097
23.250800,799.201800,0.806281,2.536665
23.750300,799.175500,0.803952,2.586638
24.249800,799.171700,0.805892,2.722302
24.749200,799.190300,0.809987,2.446693
25.249500,799.196200,0.805844,2.587789
25.750500,799.189200,0.801551,2.565190
26.250800,799.177900,0.801103,2.615768
26.750300,799.162100,0.804290,2.759322
27.249800,799.144000,0.799586,2.745064
27.749200,799.123500,0.798044,2.757426
28.249500,799.101500,0.794427,3.236416
28.750500,799.078000,0.788003,3.409411
29.250800,799.061000,0.784658,3.429166
29.750300,799.050300,0.780694,3.333800
30.249800,799.033600,0.776183,2.550218
30.749200,799.010900,0.774627,2.571205
31.249500,798.984800,0.775208,2.170069
31.750500,798.955200,0.769736,2.403421
32.250700,798.952900,0.768234,2.454092
32.750300,798.977900,0.764893,2.470848
33.249800,798.984100,0.753588,2.511414
33.749300,798.971400,0.740754,3.051977
34.249500,798.959700,0.733388,3.257753
34.750500,798.949000,0.717843,3.628618
35.250700,798.942900,0.708347,4.287374
35.750300,798.941200,0.703521,3.615865
36.249800,798.919700,0.696901,3.434548
36.749300,798.878400,0.696087,3.381023
37.249500,798.860200,0.695384,2.795077
37.750500,798.865100,0.695047,2.870539
38.250700,798.848700,0.700645,1.686593
38.750300,798.811200,0.719641,1.894849
39.249800,798.773700,0.735042,2.024843
39.749300,798.736200,0.737700,2.047859
40.249500,798.724800,0.727025,2.124647
40.750500,798.739400,0.730970,1.903687
41.250700,798.754100,0.731189,2.398319
41.750300,798.768700,0.740919,2.496555
42.249800,798.772500,0.751655,2.558910
42.749300,798.765300,0.771880,2.619400
43.249500,798.744200,0.779766,2.796994
43.750500,798.709100,0.781168,2.636647
44.250700,798.698700,0.788937,2.815862
44.750300,798.713100,0.795716,2.478336
45.249800,798.715800,0.809236,2.732501
45.749300,798.706800,0.825949,2.831803
46.249500,798.701100,0.838578,2.936003
46.750500,798.698500,0.849745,2.998209
47.250700,798.745600,0.859815,3.165073
47.750300,798.842400,0.864692,2.978693
48.249800,798.894400,0.862900,2.831574
48.749300,798.901500,0.870705,3.231908
49.249500,798.997800,0.908764,3.195684
49.750500,799.183100,0.904898,3.136327
50.500900,799.347900,0.833855,7.760475
51.500600,799.492200,0.904992,5.471428
52.500400,799.636500,1.071660,3.749857
53.500100,799.780800,1.105216,4.015811
54.249800,799.851400,1.097401,2.942780
54.749300,799.848100,1.098787,2.405989
55.249500,799.810800,1.087938,1.902659
55.750500,799.739500,1.076259,1.943924
56.250700,799.705200,1.073453,1.773344
56.750300,799.708100,1.075145,1.719898
57.249800,799.710300,1.074443,1.672319
57.749300,799.711700,1.073110,1.679946
58.249500,799.748000,1.072590,1.718430
58.750500,799.819300,1.071827,1.693843
59.250800,799.872400,1.071376,1.659919
59.750300,799.907400,1.071053,1.620416
60.249800,799.971000,1.070127,1.578888
60.749300,800.063300,1.068596,1.532488
61.249500,800.139000,1.067145,1.492643
61.750500,800.197900,1.066039,1.452547
62.250800,800.257800,1.065010,1.426380
62.750300,800.318500,1.064241,1.371621
63.249800,800.382400,1.062937,1.312447
63.749300,800.449200,1.061035,1.192545
64.249500,800.525200,1.055101,1.268429
64.750500,800.610200,1.065434,1.505900
65.250800,800.741600,1.146383,1.500888
65.750300,800.919500,1.064575,1.508550
66.000000,801.008400,1.028392,2.416095
```

**2　轉檔程式：msm_to_node_element.py**　·　Python 3；用法：python msm_to_node_element.py XP1_Part01_1_Level2_20_Repeat04_trial1_InvRes4_median.msm node-element.json

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""median MSM → node-element.json（必要核心，只取第 3 欄 log10 電阻率）。

用法：
    python msm_to_node_element.py XP1_Part01_1_Level2_20_Repeat04_trial1_InvRes4_median.msm node-element.json
"""
import json
import sys

COLS, ROWS = 130, 22                 # 2,860 行 = 22 列 × 130 欄；節點 22 × 130，元素 21 × 129
VALUE_FIELD = "resistivity_log10"    # 只取第 3 欄；第 4 欄 QCV 不進這份 JSON


def f6(value):
    return "%.6f" % value


def parse_msm(text):
    rows = [[float(t) for t in line.split(",")] for line in text.splitlines() if line.strip()]
    assert len(rows) == ROWS * COLS
    return rows


def build_ne(rows):
    x = [f6(rows[c][0]) for c in range(COLS)]                       # 第 1 欄 X：每欄共用
    y = [[f6(rows[r * COLS + c][1]) for c in range(COLS)]           # 第 2 欄 Y：逐點
         for r in range(ROWS)]
    z = [[f6(rows[r * COLS + c][2]) for c in range(COLS - 1)]       # 第 3 欄：元素值取左上節點
         for r in range(ROWS - 1)]
    return {
        "format": "earthimager2d.node-element", "version": "1.0",
        "units": {"length": "m", VALUE_FIELD: "log10(ohm.m)"},
        "value_field": VALUE_FIELD,
        "grid": {"nx": COLS - 1, "ny": ROWS - 1},
        "print_format": {
            "coordinates": {"notation": "fixed", "decimals": 6},
            VALUE_FIELD: {"notation": "fixed", "decimals": 6},
        },
        "nodes": {"x": x, "y": y},
        "elements": {VALUE_FIELD: z},
    }


def dumps_ne(ne):
    """把 node-element.json 排成每列一行的緊湊格式。"""
    q = lambda v: json.dumps(v, ensure_ascii=False)
    arr = lambda row: ", ".join(q(v) for v in row)
    pf = ne["print_format"]
    field = ne["value_field"]
    out = [
        "{",
        '  "format": %s,' % q(ne["format"]),
        '  "version": %s,' % q(ne["version"]),
        '  "units": { "length": %s, "%s": %s },'
        % (q(ne["units"]["length"]), field, q(ne["units"][field])),
        '  "value_field": %s,' % q(field),
        '  "grid": { "nx": %d, "ny": %d },' % (ne["grid"]["nx"], ne["grid"]["ny"]),
        '  "print_format": {',
        '    "coordinates": { "notation": %s, "decimals": %d },'
        % (q(pf["coordinates"]["notation"]), pf["coordinates"]["decimals"]),
        '    "%s": { "notation": %s, "decimals": %d }'
        % (field, q(pf[field]["notation"]), pf[field]["decimals"]),
        '  },',
        '  "nodes": {',
        '    "x": [%s],' % arr(ne["nodes"]["x"]),
        '    "y": [',
    ]
    rows = ne["nodes"]["y"]
    out += ['      [%s]%s' % (arr(row), "," if i < len(rows) - 1 else "")
            for i, row in enumerate(rows)]
    out += ['    ]', '  },', '  "elements": {', '    "%s": [' % field]
    rows = ne["elements"][field]
    out += ['      [%s]%s' % (arr(row), "," if i < len(rows) - 1 else "")
            for i, row in enumerate(rows)]
    out += ['    ]', '  }', '}']
    return "\n".join(out) + "\n"


def main():
    src, dst = sys.argv[1], sys.argv[2]
    with open(src, encoding="utf-8") as f:
        rows = parse_msm(f.read())
    ne = build_ne(rows)
    with open(dst, "w", encoding="utf-8", newline="\n") as f:
        f.write(dumps_ne(ne))


if __name__ == "__main__":
    main()
```

**3　產出：node-element.json**　·　nx = 129、ny = 21；節點 22 × 130、元素 21 × 129

```json
{
  "format": "earthimager2d.node-element",
  "version": "1.0",
  "units": { "length": "m", "resistivity_log10": "log10(ohm.m)" },
  "value_field": "resistivity_log10",
  "grid": { "nx": 129, "ny": 21 },
  "print_format": {
    "coordinates": { "notation": "fixed", "decimals": 6 },
    "resistivity_log10": { "notation": "fixed", "decimals": 6 }
  },
  "nodes": {
    "x": ["0.000000", "0.249800", "0.749300", "1.249500", "1.750500", "2.250800", "2.750300", "3.249800", "3.749300", "4.249500", "4.750500", "5.250800", "5.750300", "6.249800", "6.749300", "7.249500", "7.750500", "8.250800", "8.750300", "9.249800", "9.749300", "10.249500", "10.750500", "11.250800", "11.750300", "12.249800", "12.749300", "13.249500", "13.750500", "14.250800", "14.750300", "15.249800", "15.749300", "16.249500", "16.750500", "17.250800", "17.750300", "18.249800", "18.749200", "19.249500", "19.750500", "20.250800", "20.750300", "21.249800", "21.749200", "22.249500", "22.750500", "23.250800", "23.750300", "24.249800", "24.749200", "25.249500", "25.750500", "26.250800", "26.750300", "27.249800", "27.749200", "28.249500", "28.750500", "29.250800", "29.750300", "30.249800", "30.749200", "31.249500", "31.750500", "32.250700", "32.750300", "33.249800", "33.749300", "34.249500", "34.750500", "35.250700", "35.750300", "36.249800", "36.749300", "37.249500", "37.750500", "38.250700", "38.750300", "39.249800", "39.749300", "40.249500", "40.750500", "41.250700", "41.750300", "42.249800", "42.749300", "43.249500", "43.750500", "44.250700", "44.750300", "45.249800", "45.749300", "46.249500", "46.750500", "47.250700", "47.750300", "48.249800", "48.749300", "49.249500", "49.750500", "50.500900", "51.500600", "52.500400", "53.500100", "54.249800", "54.749300", "55.249500", "55.750500", "56.250700", "56.750300", "57.249800", "57.749300", "58.249500", "58.750500", "59.250800", "59.750300", "60.249800", "60.749300", "61.249500", "61.750500", "62.250800", "62.750300", "63.249800", "63.749300", "64.249500", "64.750500", "65.250800", "65.750300", "66.000000"],
    "y": [
      ["813.007000", "813.021700", "813.051200", "813.066500", "813.067600", "813.097300", "813.155800", "813.107100", "812.951200", "812.941400", "813.077500", "813.271400", "813.523100", "813.707200", "813.823600", "813.839600", "813.755300", "813.751900", "813.829300", "813.911000", "813.996900", "814.128100", "814.304700", "814.390200", "814.384700", "814.408700", "814.462200", "814.453900", "814.383800", "814.293100", "814.181700", "814.103300", "814.057800", "813.950400", "813.781000", "813.766500", "813.906800", "813.987700", "814.009200", "814.007000", "813.981000", "813.971000", "813.977000", "813.986500", "813.999500", "814.090400", "814.259300", "814.288800", "814.178900", "814.163000", "814.240900", "814.265400", "814.236400", "814.188900", "814.123000", "814.047300", "813.961900", "813.870100", "813.772000", "813.700700", "813.656200", "813.586500", "813.491600", "813.382400", "813.259000", "813.249400", "813.353800", "813.379500", "813.326600", "813.277800", "813.233300", "813.207500", "813.200500", "813.110800", "812.938500", "812.862400", "812.882600", "812.814400", "812.657800", "812.501200", "812.344600", "812.296900", "812.358000", "812.419200", "812.480400", "812.496000", "812.466000", "812.377800", "812.231400", "812.188100", "812.248000", "812.259300", "812.221800", "812.197800", "812.187100", "812.383900", "812.788000", "813.005000", "813.035000", "813.436900", "814.210800", "814.899100", "815.501600", "816.104200", "816.706700", "817.001300", "816.987800", "816.832000", "816.534000", "816.391000", "816.403000", "816.412000", "816.418000", "816.569800", "816.867500", "817.089200", "817.235100", "817.500800", "817.886400", "818.202300", "818.448400", "818.698400", "818.952100", "819.218600", "819.497800", "819.815000", "820.170000", "820.718900", "821.461600", "821.833000"],
      ["812.923600", "812.923600", "812.952500", "812.981400", "812.982500", "812.983500", "813.040800", "813.098100", "812.945400", "812.792600", "812.926000", "813.059400", "813.306100", "813.552800", "813.666900", "813.781000", "813.698300", "813.615700", "813.691600", "813.767500", "813.851700", "813.935900", "814.108900", "814.282000", "814.276600", "814.271200", "814.323600", "814.376000", "814.307300", "814.238600", "814.129500", "814.020300", "813.975800", "813.931200", "813.765200", "813.599200", "813.736700", "813.874300", "813.895300", "813.916400", "813.890900", "813.865500", "813.871400", "813.877200", "813.890000", "813.902700", "814.068200", "814.233700", "814.126000", "814.018400", "814.094700", "814.171100", "814.142700", "814.114300", "814.049600", "813.985000", "813.901300", "813.817600", "813.721400", "813.625300", "813.581700", "813.538100", "813.445100", "813.352100", "813.231100", "813.110100", "813.212400", "813.314700", "813.262800", "813.210900", "813.167200", "813.123600", "813.116700", "813.109800", "812.941000", "812.772100", "812.791800", "812.811600", "812.658100", "812.504700", "812.351200", "812.197700", "812.257700", "812.317600", "812.377600", "812.437500", "812.408200", "812.378800", "812.235200", "812.091700", "812.150400", "812.209200", "812.172500", "812.135800", "812.125300", "812.114900", "812.510900", "812.907000", "812.936300", "812.965700", "813.724200", "814.482700", "815.073200", "815.663800", "816.254300", "816.844800", "816.831600", "816.818400", "816.526300", "816.234300", "816.246000", "816.257800", "816.263600", "816.269500", "816.561200", "816.852900", "816.995900", "817.138800", "817.516700", "817.894700", "818.135900", "818.377100", "818.625800", "818.874500", "819.148100", "819.421800", "819.769700", "820.117700", "820.845600", "821.573500"],
      ["812.742500", "812.742500", "812.770200", "812.797900", "812.798900", "812.799900", "812.854900", "812.909800", "812.763300", "812.616800", "812.744700", "812.872700", "813.109400", "813.346100", "813.455500", "813.564900", "813.485600", "813.406400", "813.479200", "813.552000", "813.632700", "813.713500", "813.879500", "814.045600", "814.040400", "814.035200", "814.085500", "814.135700", "814.069900", "814.004000", "813.899300", "813.794500", "813.751800", "813.709100", "813.549800", "813.390500", "813.522500", "813.654400", "813.674600", "813.694800", "813.670400", "813.646000", "813.651600", "813.657300", "813.669500", "813.681700", "813.840500", "813.999300", "813.896000", "813.792700", "813.865900", "813.939200", "813.911900", "813.884700", "813.822700", "813.760700", "813.680400", "813.600100", "813.507800", "813.415500", "813.373800", "813.332000", "813.242700", "813.153500", "813.037400", "812.921300", "813.019400", "813.117600", "813.067800", "813.018000", "812.976100", "812.934200", "812.927700", "812.921100", "812.759100", "812.597000", "812.616000", "812.635000", "812.487700", "812.340500", "812.193300", "812.046100", "812.103600", "812.161100", "812.218600", "812.276100", "812.247900", "812.219800", "812.082100", "811.944300", "812.000700", "812.057100", "812.021800", "811.986600", "811.976600", "811.966600", "812.346500", "812.726500", "812.754600", "812.782800", "813.510500", "814.238100", "814.804600", "815.371100", "815.937700", "816.504200", "816.491500", "816.478800", "816.198600", "815.918500", "815.929700", "815.941000", "815.946600", "815.952300", "816.232100", "816.512000", "816.649100", "816.786200", "817.148800", "817.511300", "817.742800", "817.974200", "818.212800", "818.451300", "818.713800", "818.976400", "819.310200", "819.643900", "820.342300", "821.040600"],
      ["812.530900", "812.530900", "812.557400", "812.584000", "812.584900", "812.585900", "812.638600", "812.691200", "812.550800", "812.410500", "812.533100", "812.655600", "812.882300", "813.109000", "813.213800", "813.318600", "813.242700", "813.166800", "813.236500", "813.306200", "813.383500", "813.460900", "813.619900", "813.778900", "813.774000", "813.769000", "813.817100", "813.865300", "813.802200", "813.739100", "813.638800", "813.538500", "813.497600", "813.456600", "813.304100", "813.151600", "813.277900", "813.404300", "813.423700", "813.443000", "813.419600", "813.396200", "813.401600", "813.407000", "813.418700", "813.430400", "813.582500", "813.734600", "813.635700", "813.536700", "813.606900", "813.677000", "813.650900", "813.624800", "813.565500", "813.506100", "813.429200", "813.352300", "813.263900", "813.175500", "813.135500", "813.095500", "813.010000", "812.924600", "812.813400", "812.702200", "812.796200", "812.890200", "812.842500", "812.794800", "812.754700", "812.714600", "812.708300", "812.702000", "812.546800", "812.391600", "812.409800", "812.428000", "812.287000", "812.146000", "812.004900", "811.863900", "811.919000", "811.974100", "812.029200", "812.084300", "812.057300", "812.030300", "811.898400", "811.766500", "811.820500", "811.874500", "811.840700", "811.807000", "811.797400", "811.787800", "812.151700", "812.515600", "812.542600", "812.569600", "813.266400", "813.963300", "814.505900", "815.048500", "815.591000", "816.133600", "816.121500", "816.109300", "815.841000", "815.572600", "815.583400", "815.594200", "815.599600", "815.605000", "815.873100", "816.141100", "816.272400", "816.403700", "816.751000", "817.098200", "817.319800", "817.541500", "817.770000", "817.998400", "818.249900", "818.501300", "818.821000", "819.140700", "819.809500", "820.478300"],
      ["812.285900", "812.285900", "812.311300", "812.336700", "812.337600", "812.338500", "812.388800", "812.439200", "812.305000", "812.170800", "812.288000", "812.405200", "812.621900", "812.838600", "812.938800", "813.039000", "812.966400", "812.893800", "812.960500", "813.027100", "813.101100", "813.175000", "813.327000", "813.479000", "813.474300", "813.469600", "813.515600", "813.561600", "813.501300", "813.441000", "813.345100", "813.249200", "813.210100", "813.170900", "813.025100", "812.879300", "813.000100", "813.120900", "813.139400", "813.157900", "813.135600", "813.113200", "813.118400", "813.123500", "813.134700", "813.145900", "813.291300", "813.436700", "813.342100", "813.247500", "813.314600", "813.381600", "813.356700", "813.331700", "813.275000", "813.218200", "813.144700", "813.071200", "812.986700", "812.902200", "812.863900", "812.825700", "812.744000", "812.662300", "812.556000", "812.449700", "812.539500", "812.629400", "812.583800", "812.538200", "812.499900", "812.461500", "812.455500", "812.449500", "812.301100", "812.152800", "812.170200", "812.187500", "812.052700", "811.917900", "811.783100", "811.648300", "811.701000", "811.753600", "811.806300", "811.859000", "811.833200", "811.807400", "811.681300", "811.555200", "811.606800", "811.658400", "811.626100", "811.593900", "811.584700", "811.575600", "811.923400", "812.271300", "812.297100", "812.322900", "812.989100", "813.655300", "814.174000", "814.692700", "815.211400", "815.730100", "815.718500", "815.706900", "815.450400", "815.193800", "815.204200", "815.214500", "815.219600", "815.224800", "815.481000", "815.737300", "815.862800", "815.988400", "816.320300", "816.652300", "816.864100", "817.076000", "817.294500", "817.512900", "817.753300", "817.993600", "818.299200", "818.604900", "819.244200", "819.883600"],
      ["812.004200", "812.004200", "812.028400", "812.052600", "812.053500", "812.054400", "812.102400", "812.150400", "812.022400", "811.894400", "812.006200", "812.118000", "812.324700", "812.531500", "812.627100", "812.722700", "812.653500", "812.584200", "812.647800", "812.711400", "812.782000", "812.852500", "812.997600", "813.142600", "813.138100", "813.133600", "813.177500", "813.221400", "813.163800", "813.106300", "813.014800", "812.923300", "812.886000", "812.848600", "812.709500", "812.570400", "812.685600", "812.800900", "812.818600", "812.836200", "812.814900", "812.793500", "812.798500", "812.803400", "812.814000", "812.824700", "812.963400", "813.102200", "813.011900", "812.921700", "812.985700", "813.049700", "813.025800", "813.002000", "812.947900", "812.893700", "812.823600", "812.753400", "812.672800", "812.592200", "812.555700", "812.519200", "812.441200", "812.363300", "812.261900", "812.160400", "812.246200", "812.331900", "812.288400", "812.245000", "812.208400", "812.171800", "812.166000", "812.160300", "812.018700", "811.877200", "811.893800", "811.910300", "811.781700", "811.653100", "811.524500", "811.395900", "811.446100", "811.496300", "811.546600", "811.596800", "811.572200", "811.547600", "811.427300", "811.307000", "811.356200", "811.405500", "811.374700", "811.343900", "811.335200", "811.326500", "811.658400", "811.990300", "812.014900", "812.039500", "812.675100", "813.310800", "813.805700", "814.300600", "814.795500", "815.290400", "815.279300", "815.268300", "815.023500", "814.778700", "814.788600", "814.798400", "814.803300", "814.808300", "815.052700", "815.297200", "815.417000", "815.536800", "815.853500", "816.170300", "816.372400", "816.574600", "816.783000", "816.991400", "817.220700", "817.450100", "817.741700", "818.033300", "818.643300", "819.253400"],
      ["811.682100", "811.682100", "811.705100", "811.728200", "811.729000", "811.729900", "811.775600", "811.821300", "811.699400", "811.577500", "811.684000", "811.790400", "811.987300", "812.184100", "812.275100", "812.366100", "812.300200", "812.234300", "812.294800", "812.355400", "812.422600", "812.489800", "812.627800", "812.765900", "812.761600", "812.757300", "812.799100", "812.840900", "812.786100", "812.731300", "812.644200", "812.557100", "812.521600", "812.486000", "812.353600", "812.221100", "812.330900", "812.440600", "812.457400", "812.474200", "812.453900", "812.433600", "812.438300", "812.443000", "812.453100", "812.463300", "812.595400", "812.727400", "812.641500", "812.555600", "812.616500", "812.677400", "812.654800", "812.632100", "812.580500", "812.529000", "812.462200", "812.395400", "812.318700", "812.241900", "812.207200", "812.172400", "812.098200", "812.024000", "811.927400", "811.830800", "811.912500", "811.994100", "811.952700", "811.911300", "811.876400", "811.841600", "811.836100", "811.830700", "811.695900", "811.561100", "811.576900", "811.592700", "811.470200", "811.347800", "811.225300", "811.102900", "811.150700", "811.198500", "811.246400", "811.294200", "811.270800", "811.247300", "811.132800", "811.018300", "811.065100", "811.112000", "811.082700", "811.053400", "811.045100", "811.036800", "811.352800", "811.668800", "811.692200", "811.715700", "812.320900", "812.926100", "813.397300", "813.868500", "814.339700", "814.810900", "814.800300", "814.789800", "814.556700", "814.323700", "814.333100", "814.342400", "814.347100", "814.351800", "814.584600", "814.817300", "814.931400", "815.045500", "815.347000", "815.648600", "815.841000", "816.033500", "816.231900", "816.430400", "816.648700", "816.867100", "817.144700", "817.422300", "818.003200", "818.584000"],
      ["811.315500", "811.315500", "811.337400", "811.359300", "811.360100", "811.360900", "811.404300", "811.447700", "811.331900", "811.216200", "811.317300", "811.418400", "811.605400", "811.792400", "811.878800", "811.965300", "811.902700", "811.840000", "811.897500", "811.955000", "812.018900", "812.082700", "812.213800", "812.345000", "812.340900", "812.336900", "812.376600", "812.416300", "812.364200", "812.312200", "812.229400", "812.146700", "812.112900", "812.079200", "811.953300", "811.827500", "811.931800", "812.036000", "812.052000", "812.067900", "812.048600", "812.029300", "812.033800", "812.038200", "812.047900", "812.057500", "812.183000", "812.308500", "812.226800", "812.145200", "812.203100", "812.261000", "812.239400", "812.217900", "812.168900", "812.120000", "812.056500", "811.993100", "811.920200", "811.847300", "811.814300", "811.781200", "811.710700", "811.640200", "811.548500", "811.456800", "811.534300", "811.611900", "811.572500", "811.533200", "811.500100", "811.467000", "811.461800", "811.456600", "811.328600", "811.200600", "811.215600", "811.230600", "811.114300", "810.997900", "810.881600", "810.765300", "810.810700", "810.856100", "810.901600", "810.947100", "810.924800", "810.902500", "810.793700", "810.684900", "810.729500", "810.774000", "810.746200", "810.718300", "810.710400", "810.702500", "811.002700", "811.302900", "811.325100", "811.347400", "811.922300", "812.497200", "812.944700", "813.392300", "813.839900", "814.287500", "814.277500", "814.267400", "814.046100", "813.824700", "813.833600", "813.842500", "813.847000", "813.851400", "814.072500", "814.293600", "814.402000", "814.510300", "814.796800", "815.083200", "815.266000", "815.448900", "815.637400", "815.825800", "816.033200", "816.240700", "816.504400", "816.768100", "817.319800", "817.871500"],
      ["810.900000", "810.900000", "810.920700", "810.941500", "810.942200", "810.943000", "810.984100", "811.025300", "810.915600", "810.805900", "810.901700", "810.997500", "811.174600", "811.351800", "811.433700", "811.515600", "811.456300", "811.397000", "811.451500", "811.506000", "811.566400", "811.626900", "811.751200", "811.875400", "811.871600", "811.867700", "811.905300", "811.942900", "811.893600", "811.844300", "811.765900", "811.687500", "811.655500", "811.623600", "811.504300", "811.385100", "811.483900", "811.582700", "811.597800", "811.612900", "811.594600", "811.576300", "811.580600", "811.584800", "811.593900", "811.603100", "811.721900", "811.840800", "811.763500", "811.686100", "811.741000", "811.795800", "811.775400", "811.755000", "811.708600", "811.662200", "811.602100", "811.542000", "811.472900", "811.403800", "811.372600", "811.341300", "811.274500", "811.207700", "811.120800", "811.033900", "811.107300", "811.180800", "811.143500", "811.106300", "811.074900", "811.043600", "811.038600", "811.033700", "810.912400", "810.791100", "810.805300", "810.819500", "810.709300", "810.599100", "810.488900", "810.378700", "810.421700", "810.464800", "810.507800", "810.550900", "810.529800", "810.508700", "810.405600", "810.302500", "810.344700", "810.386900", "810.360600", "810.334200", "810.326700", "810.319200", "810.603600", "810.888000", "810.909100", "810.930200", "811.474900", "812.019600", "812.443700", "812.867700", "813.291800", "813.715900", "813.706400", "813.696900", "813.487200", "813.277400", "813.285900", "813.294300", "813.298500", "813.302700", "813.512200", "813.721700", "813.824400", "813.927000", "814.198400", "814.469800", "814.643100", "814.816300", "814.994900", "815.173500", "815.370000", "815.566500", "815.816400", "816.066200", "816.589000", "817.111700"],
      ["810.430700", "810.430700", "810.450300", "810.469900", "810.470600", "810.471300", "810.510200", "810.549100", "810.445400", "810.341800", "810.432300", "810.522800", "810.690200", "810.857600", "810.935000", "811.012400", "810.956300", "810.900300", "810.951800", "811.003200", "811.060400", "811.117500", "811.234900", "811.352300", "811.348700", "811.345000", "811.380600", "811.416100", "811.369500", "811.322900", "811.248900", "811.174800", "811.144600", "811.114400", "811.001700", "810.889100", "810.982400", "811.075700", "811.090000", "811.104300", "811.087000", "811.069700", "811.073700", "811.077700", "811.086400", "811.095000", "811.207300", "811.319600", "811.246500", "811.173500", "811.225300", "811.277100", "811.257800", "811.238600", "811.194700", "811.150900", "811.094100", "811.037300", "810.972000", "810.906800", "810.877200", "810.847600", "810.784500", "810.721400", "810.639300", "810.557200", "810.626600", "810.696000", "810.660800", "810.625600", "810.596000", "810.566300", "810.561700", "810.557000", "810.442400", "810.327900", "810.341300", "810.354700", "810.250500", "810.146400", "810.042300", "809.938200", "809.978800", "810.019500", "810.060200", "810.100900", "810.080900", "810.061000", "809.963600", "809.866200", "809.906100", "809.945900", "809.921000", "809.896100", "809.889000", "809.882000", "810.150700", "810.419400", "810.439300", "810.459200", "810.973900", "811.488500", "811.889200", "812.289900", "812.690600", "813.091300", "813.082300", "813.073300", "812.875200", "812.677000", "812.685000", "812.692900", "812.696900", "812.700900", "812.898900", "813.096800", "813.193800", "813.290800", "813.547200", "813.803600", "813.967300", "814.131000", "814.299700", "814.468400", "814.654100", "814.839800", "815.075900", "815.312000", "815.805900", "816.299800"],
      ["809.902200", "809.902200", "809.920700", "809.939200", "809.939800", "809.940500", "809.977100", "810.013700", "809.916100", "809.818500", "809.903700", "809.989000", "810.146700", "810.304400", "810.377300", "810.450200", "810.397300", "810.344500", "810.393000", "810.441500", "810.495300", "810.549200", "810.659800", "810.770400", "810.766900", "810.763500", "810.797000", "810.830400", "810.786600", "810.742700", "810.672900", "810.603100", "810.574700", "810.546200", "810.440100", "810.334000", "810.421900", "810.509800", "810.523300", "810.536700", "810.520400", "810.504200", "810.507900", "810.511700", "810.519800", "810.528000", "810.633700", "810.739500", "810.670700", "810.601900", "810.650700", "810.699500", "810.681300", "810.663200", "810.621900", "810.580600", "810.527100", "810.473600", "810.412100", "810.350700", "810.322800", "810.295000", "810.235500", "810.176100", "810.098700", "810.021400", "810.086800", "810.152200", "810.119000", "810.085800", "810.057900", "810.030000", "810.025600", "810.021200", "809.913300", "809.805400", "809.818000", "809.830600", "809.732500", "809.634500", "809.536400", "809.438300", "809.476600", "809.514900", "809.553200", "809.591600", "809.572800", "809.554000", "809.462300", "809.370500", "809.408100", "809.445600", "809.422100", "809.398700", "809.392000", "809.385400", "809.638500", "809.891600", "809.910400", "809.929100", "810.413900", "810.898700", "811.276100", "811.653500", "812.030900", "812.408300", "812.399900", "812.391400", "812.204800", "812.018100", "812.025600", "812.033100", "812.036900", "812.040600", "812.227100", "812.413500", "812.504900", "812.596200", "812.837800", "813.079300", "813.233500", "813.387600", "813.546600", "813.705500", "813.880400", "814.055300", "814.277700", "814.500100", "814.965300", "815.430500"],
      ["809.308700", "809.308700", "809.326000", "809.343300", "809.344000", "809.344600", "809.379000", "809.413400", "809.321700", "809.230100", "809.310100", "809.390100", "809.538100", "809.686200", "809.754600", "809.823000", "809.773500", "809.723900", "809.769400", "809.814900", "809.865500", "809.916000", "810.019800", "810.123600", "810.120400", "810.117200", "810.148600", "810.180000", "810.138800", "810.097600", "810.032100", "809.966600", "809.939900", "809.913200", "809.813600", "809.714000", "809.796500", "809.879000", "809.891700", "809.904300", "809.889000", "809.873700", "809.877300", "809.880800", "809.888400", "809.896100", "809.995400", "810.094700", "810.030100", "809.965500", "810.011300", "810.057100", "810.040100", "810.023000", "809.984200", "809.945500", "809.895200", "809.845000", "809.787300", "809.729600", "809.703500", "809.677400", "809.621600", "809.565700", "809.493100", "809.420500", "809.481900", "809.543300", "809.512200", "809.481000", "809.454800", "809.428600", "809.424500", "809.420400", "809.319100", "809.217800", "809.229600", "809.241500", "809.149400", "809.057300", "808.965300", "808.873200", "808.909100", "808.945100", "808.981100", "809.017100", "808.999400", "808.981800", "808.895700", "808.809600", "808.844800", "808.880100", "808.858000", "808.836000", "808.829700", "808.823500", "809.061100", "809.298700", "809.316300", "809.333900", "809.789000", "810.244000", "810.598300", "810.952600", "811.306900", "811.661200", "811.653300", "811.645300", "811.470100", "811.294900", "811.301900", "811.309000", "811.312500", "811.316000", "811.491100", "811.666100", "811.751800", "811.837600", "812.064300", "812.291100", "812.435800", "812.580500", "812.729700", "812.878900", "813.043100", "813.207200", "813.416000", "813.624700", "814.061500", "814.498200"],
      ["808.643600", "808.643600", "808.659800", "808.676000", "808.676600", "808.677200", "808.709300", "808.741400", "808.655700", "808.570100", "808.644900", "808.719700", "808.858100", "808.996600", "809.060600", "809.124500", "809.078200", "809.031800", "809.074400", "809.117000", "809.164200", "809.211500", "809.308500", "809.405600", "809.402600", "809.399600", "809.429000", "809.458400", "809.419800", "809.381300", "809.320100", "809.258800", "809.233800", "809.208800", "809.115700", "809.022600", "809.099700", "809.176900", "809.188700", "809.200500", "809.186200", "809.172000", "809.175300", "809.178600", "809.185700", "809.192800", "809.285700", "809.378600", "809.318200", "809.257700", "809.300600", "809.343400", "809.327500", "809.311500", "809.275300", "809.239000", "809.192100", "809.145100", "809.091200", "809.037200", "809.012800", "808.988300", "808.936100", "808.883900", "808.816000", "808.748100", "808.805500", "808.862900", "808.833800", "808.804700", "808.780200", "808.755700", "808.751900", "808.748000", "808.653300", "808.558500", "808.569600", "808.580700", "808.494600", "808.408500", "808.322400", "808.236300", "808.269900", "808.303600", "808.337200", "808.370800", "808.354400", "808.337900", "808.257300", "808.176800", "808.209800", "808.242700", "808.222100", "808.201500", "808.195700", "808.189800", "808.412000", "808.634200", "808.650700", "808.667200", "809.092700", "809.518300", "809.849600", "810.180900", "810.512200", "810.843500", "810.836100", "810.828600", "810.664800", "810.500900", "810.507500", "810.514100", "810.517400", "810.520700", "810.684400", "810.848000", "810.928200", "811.008400", "811.220500", "811.432500", "811.567800", "811.703200", "811.842700", "811.982200", "812.135700", "812.289300", "812.484500", "812.679700", "813.088100", "813.496500"],
      ["807.899700", "807.899700", "807.914800", "807.929900", "807.930400", "807.931000", "807.960900", "807.990800", "807.911000", "807.831200", "807.900900", "807.970600", "808.099500", "808.228400", "808.288000", "808.347600", "808.304400", "808.261200", "808.300900", "808.340500", "808.384500", "808.428500", "808.518900", "808.609300", "808.606500", "808.603700", "808.631000", "808.658400", "808.622500", "808.586700", "808.529600", "808.472600", "808.449300", "808.426100", "808.339300", "808.252600", "808.324500", "808.396300", "808.407300", "808.418300", "808.405000", "808.391700", "808.394800", "808.397800", "808.404500", "808.411100", "808.497600", "808.584100", "808.527800", "808.471600", "808.511500", "808.551400", "808.536500", "808.521700", "808.487900", "808.454200", "808.410400", "808.366700", "808.316500", "808.266200", "808.243500", "808.220700", "808.172100", "808.123500", "808.060300", "807.997100", "808.050500", "808.104000", "808.076900", "808.049800", "808.026900", "808.004100", "808.000600", "807.997000", "807.908700", "807.820500", "807.830800", "807.841200", "807.761000", "807.680800", "807.600700", "807.520500", "807.551800", "807.583100", "807.614400", "807.645800", "807.630400", "807.615100", "807.540100", "807.465100", "807.495800", "807.526500", "807.507300", "807.488100", "807.482700", "807.477200", "807.684100", "807.891000", "807.906300", "807.921700", "808.317900", "808.714100", "809.022600", "809.331100", "809.639600", "809.948100", "809.941200", "809.934300", "809.781700", "809.629200", "809.635300", "809.641400", "809.644500", "809.647600", "809.800000", "809.952400", "810.027000", "810.101700", "810.299100", "810.496600", "810.622600", "810.748600", "810.878500", "811.008400", "811.151400", "811.294300", "811.476100", "811.657900", "812.038100", "812.418400"],
      ["807.069200", "807.069200", "807.083200", "807.097200", "807.097700", "807.098200", "807.125900", "807.153700", "807.079700", "807.005800", "807.070400", "807.134900", "807.254400", "807.373800", "807.429000", "807.484200", "807.444200", "807.404200", "807.441000", "807.477700", "807.518400", "807.559200", "807.643000", "807.726700", "807.724100", "807.721500", "807.746900", "807.772200", "807.739000", "807.705800", "807.652900", "807.600100", "807.578500", "807.557000", "807.476600", "807.396200", "807.462800", "807.529400", "807.539600", "807.549800", "807.537500", "807.525100", "807.528000", "807.530800", "807.537000", "807.543100", "807.623300", "807.703400", "807.651300", "807.599100", "807.636100", "807.673100", "807.659300", "807.645600", "807.614300", "807.583000", "807.542500", "807.502000", "807.455400", "807.408900", "807.387800", "807.366700", "807.321700", "807.276600", "807.218000", "807.159500", "807.209000", "807.258500", "807.233400", "807.208300", "807.187100", "807.166000", "807.162700", "807.159400", "807.077600", "806.995900", "807.005400", "807.015000", "806.940700", "806.866400", "806.792100", "806.717800", "806.746800", "806.775900", "806.804900", "806.833900", "806.819700", "806.805500", "806.736000", "806.666500", "806.694900", "806.723400", "806.705600", "806.687800", "806.682800", "806.677700", "806.869500", "807.061200", "807.075400", "807.089600", "807.456800", "807.823900", "808.109800", "808.395600", "808.681500", "808.967300", "808.960900", "808.954500", "808.813200", "808.671800", "808.677500", "808.683200", "808.686000", "808.688900", "808.830100", "808.971300", "809.040500", "809.109700", "809.292600", "809.475500", "809.592300", "809.709100", "809.829500", "809.949800", "810.082300", "810.214800", "810.383200", "810.551600", "810.904000", "811.256400"],
      ["806.143500", "806.143500", "806.156400", "806.169300", "806.169700", "806.170200", "806.195800", "806.221300", "806.153200", "806.085000", "806.144500", "806.204000", "806.314100", "806.424200", "806.475000", "806.525900", "806.489100", "806.452200", "806.486000", "806.519900", "806.557500", "806.595000", "806.672200", "806.749400", "806.747000", "806.744600", "806.768000", "806.791300", "806.760700", "806.730100", "806.681400", "806.632700", "806.612800", "806.592900", "806.518900", "806.444800", "806.506200", "806.567500", "806.576900", "806.586300", "806.575000", "806.563600", "806.566200", "806.568900", "806.574500", "806.580200", "806.654000", "806.727900", "806.679800", "806.631800", "806.665900", "806.699900", "806.687300", "806.674600", "806.645800", "806.616900", "806.579600", "806.542300", "806.499400", "806.456500", "806.437000", "806.417600", "806.376100", "806.334600", "806.280600", "806.226600", "806.272300", "806.317900", "806.294800", "806.271600", "806.252100", "806.232700", "806.229600", "806.226600", "806.151200", "806.075900", "806.084700", "806.093500", "806.025100", "805.956600", "805.888100", "805.819700", "805.846400", "805.873200", "805.899900", "805.926700", "805.913600", "805.900500", "805.836400", "805.772400", "805.798600", "805.824800", "805.808400", "805.792000", "805.787400", "805.782700", "805.959400", "806.136100", "806.149200", "806.162300", "806.500600", "806.838900", "807.102400", "807.365800", "807.629200", "807.892600", "807.886700", "807.880800", "807.750500", "807.620300", "807.625500", "807.630700", "807.633400", "807.636000", "807.766100", "807.896200", "807.960000", "808.023700", "808.192300", "808.360900", "808.468500", "808.576100", "808.687000", "808.798000", "808.920000", "809.042100", "809.197300", "809.352500", "809.677200", "810.001900"],
      ["805.113000", "805.113000", "805.124800", "805.136600", "805.137000", "805.137500", "805.160800", "805.184200", "805.121900", "805.059500", "805.114000", "805.168400", "805.269200", "805.370000", "805.416600", "805.463100", "805.429400", "805.395600", "805.426600", "805.457600", "805.492000", "805.526400", "805.597100", "805.667800", "805.665600", "805.663400", "805.684800", "805.706200", "805.678100", "805.650100", "805.605500", "805.560900", "805.542700", "805.524500", "805.456700", "805.388900", "805.445100", "805.501300", "805.509900", "805.518500", "805.508100", "805.497700", "805.500100", "805.502500", "805.507700", "805.512900", "805.580500", "805.648100", "805.604100", "805.560100", "805.591300", "805.622500", "805.610900", "805.599300", "805.572900", "805.546500", "805.512300", "805.478100", "805.438800", "805.399600", "805.381800", "805.364000", "805.326000", "805.288000", "805.238600", "805.189100", "805.230900", "805.272700", "805.251500", "805.230300", "805.212500", "805.194600", "805.191800", "805.189000", "805.120100", "805.051100", "805.059200", "805.067200", "805.004600", "804.941900", "804.879200", "804.816500", "804.841000", "804.865500", "804.890000", "804.914500", "804.902500", "804.890500", "804.831800", "804.773200", "804.797200", "804.821200", "804.806200", "804.791200", "804.786900", "804.782700", "804.944400", "805.106200", "805.118200", "805.130200", "805.440000", "805.749700", "805.990900", "806.232100", "806.473300", "806.714500", "806.709100", "806.703700", "806.584400", "806.465100", "806.469900", "806.474700", "806.477100", "806.479500", "806.598700", "806.717800", "806.776200", "806.834600", "806.988900", "807.143300", "807.241800", "807.340300", "807.441900", "807.543500", "807.655200", "807.767000", "807.909100", "808.051200", "808.348500", "808.645800"],
      ["803.967200", "803.967200", "803.978000", "803.988700", "803.989100", "803.989500", "804.010700", "804.032000", "803.975300", "803.918600", "803.968100", "804.017600", "804.109200", "804.200800", "804.243100", "804.285500", "804.254800", "804.224100", "804.252300", "804.280500", "804.311700", "804.343000", "804.407200", "804.471400", "804.469400", "804.467400", "804.486900", "804.506300", "804.480800", "804.455300", "804.414800", "804.374300", "804.357800", "804.341200", "804.279600", "804.218000", "804.269000", "804.320100", "804.327900", "804.335700", "804.326300", "804.316800", "804.319000", "804.321200", "804.325900", "804.330600", "804.392100", "804.453500", "804.413600", "804.373600", "804.401900", "804.430300", "804.419700", "804.409200", "804.385200", "804.361200", "804.330100", "804.299100", "804.263400", "804.227700", "804.211500", "804.195300", "804.160800", "804.126300", "804.081400", "804.036400", "804.074400", "804.112400", "804.093100", "804.073900", "804.057700", "804.041400", "804.038900", "804.036400", "803.973700", "803.911000", "803.918300", "803.925700", "803.868700", "803.811700", "803.754800", "803.697800", "803.720100", "803.742300", "803.764600", "803.786800", "803.775900", "803.765000", "803.711700", "803.658400", "803.680300", "803.702100", "803.688400", "803.674800", "803.670900", "803.667100", "803.814100", "803.961100", "803.972000", "803.982900", "804.264400", "804.545900", "804.765100", "804.984300", "805.203500", "805.422700", "805.417800", "805.412900", "805.304500", "805.196100", "805.200400", "805.204800", "805.207000", "805.209200", "805.317400", "805.425700", "805.478800", "805.531800", "805.672100", "805.812400", "805.901900", "805.991500", "806.083800", "806.176100", "806.277600", "806.379200", "806.508400", "806.637500", "806.907700", "807.177900"],
      ["802.694800", "802.694800", "802.704400", "802.714100", "802.714400", "802.714800", "802.733900", "802.753100", "802.702000", "802.650900", "802.695500", "802.740100", "802.822600", "802.905100", "802.943300", "802.981400", "802.953800", "802.926100", "802.951500", "802.976900", "803.005000", "803.033200", "803.091100", "803.148900", "803.147100", "803.145300", "803.162800", "803.180300", "803.157400", "803.134400", "803.097900", "803.061400", "803.046500", "803.031600", "802.976100", "802.920600", "802.966600", "803.012600", "803.019600", "803.026700", "803.018200", "803.009700", "803.011600", "803.013600", "803.017800", "803.022100", "803.077400", "803.132800", "803.096800", "803.060800", "803.086300", "803.111800", "803.102300", "803.092800", "803.071200", "803.049600", "803.021600", "802.993700", "802.961500", "802.929300", "802.914800", "802.900200", "802.869100", "802.838000", "802.797500", "802.757100", "802.791300", "802.825500", "802.808100", "802.790800", "802.776200", "802.761600", "802.759300", "802.757000", "802.700500", "802.644100", "802.650700", "802.657300", "802.606000", "802.554700", "802.503400", "802.452000", "802.472100", "802.492100", "802.512200", "802.532200", "802.522400", "802.512600", "802.464600", "802.416600", "802.436200", "802.455900", "802.443600", "802.431300", "802.427800", "802.424300", "802.556800", "802.689200", "802.699000", "802.708800", "802.962400", "803.216000", "803.413500", "803.610900", "803.808400", "804.005800", "804.001400", "803.997000", "803.899300", "803.801700", "803.805600", "803.809500", "803.811500", "803.813500", "803.911000", "804.008500", "804.056300", "804.104100", "804.230500", "804.356800", "804.437500", "804.518200", "804.601300", "804.684400", "804.775900", "804.867400", "804.983800", "805.100100", "805.343500", "805.586900"],
      ["801.282800", "801.282800", "801.291500", "801.300100", "801.300400", "801.300700", "801.317800", "801.334800", "801.289300", "801.243800", "801.283600", "801.323300", "801.396800", "801.470300", "801.504300", "801.538300", "801.513700", "801.489100", "801.511700", "801.534300", "801.559400", "801.584500", "801.636100", "801.687600", "801.686000", "801.684400", "801.700000", "801.715600", "801.695200", "801.674700", "801.642200", "801.609700", "801.596400", "801.583100", "801.533600", "801.484200", "801.525100", "801.566100", "801.572400", "801.578700", "801.571100", "801.563500", "801.565300", "801.567000", "801.570800", "801.574600", "801.623900", "801.673300", "801.641200", "801.609100", "801.631800", "801.654600", "801.646100", "801.637700", "801.618400", "801.599100", "801.574200", "801.549300", "801.520600", "801.491900", "801.478900", "801.466000", "801.438200", "801.410500", "801.374500", "801.338400", "801.368900", "801.399400", "801.383900", "801.368500", "801.355400", "801.342400", "801.340400", "801.338300", "801.288000", "801.237700", "801.243600", "801.249500", "801.203700", "801.158000", "801.112300", "801.066500", "801.084400", "801.102300", "801.120100", "801.138000", "801.129200", "801.120500", "801.077700", "801.034900", "801.052400", "801.069900", "801.059000", "801.048100", "801.045000", "801.041900", "801.159900", "801.277900", "801.286600", "801.295400", "801.521400", "801.747400", "801.923400", "802.099400", "802.275400", "802.451300", "802.447400", "802.443500", "802.356400", "802.269400", "802.272900", "802.276400", "802.278200", "802.279900", "802.366800", "802.453800", "802.496400", "802.539000", "802.651600", "802.764200", "802.836100", "802.908000", "802.982100", "803.056200", "803.137700", "803.219300", "803.323000", "803.426700", "803.643600", "803.860500"],
      ["799.717600", "799.717600", "799.725200", "799.732800", "799.733000", "799.733300", "799.748300", "799.763300", "799.723300", "799.683300", "799.718200", "799.753200", "799.817900", "799.882600", "799.912500", "799.942400", "799.920700", "799.899000", "799.918900", "799.938800", "799.960900", "799.983000", "800.028300", "800.073700", "800.072300", "800.070900", "800.084600", "800.098300", "800.080300", "800.062300", "800.033700", "800.005100", "799.993400", "799.981700", "799.938200", "799.894700", "799.930800", "799.966800", "799.972300", "799.977900", "799.971200", "799.964500", "799.966100", "799.967600", "799.970900", "799.974300", "800.017700", "800.061100", "800.032800", "800.004600", "800.024600", "800.044600", "800.037200", "800.029700", "800.012800", "799.995900", "799.973900", "799.952000", "799.926800", "799.901500", "799.890100", "799.878700", "799.854300", "799.829900", "799.798200", "799.766500", "799.793300", "799.820100", "799.806500", "799.792900", "799.781500", "799.770000", "799.768200", "799.766400", "799.722200", "799.677900", "799.683100", "799.688200", "799.648000", "799.607800", "799.567600", "799.527300", "799.543000", "799.558700", "799.574500", "799.590200", "799.582500", "799.574800", "799.537200", "799.499500", "799.514900", "799.530300", "799.520700", "799.511100", "799.508300", "799.505600", "799.609400", "799.713300", "799.721000", "799.728700", "799.927500", "800.126300", "800.281100", "800.435900", "800.590700", "800.745500", "800.742100", "800.738600", "800.662000", "800.585500", "800.588600", "800.591600", "800.593200", "800.594700", "800.671200", "800.747700", "800.785100", "800.822600", "800.921700", "801.020700", "801.084000", "801.147200", "801.212400", "801.277600", "801.349300", "801.421100", "801.512300", "801.603500", "801.794300", "801.985100"],
      ["798.894800", "798.898400", "798.905400", "798.909100", "798.909400", "798.916500", "798.930500", "798.918800", "798.881500", "798.879100", "798.911700", "798.958200", "799.018400", "799.062500", "799.090400", "799.094200", "799.074000", "799.073200", "799.091800", "799.111300", "799.131900", "799.163300", "799.205600", "799.226100", "799.224800", "799.230500", "799.243300", "799.241300", "799.224600", "799.202800", "799.176200", "799.157400", "799.146500", "799.120800", "799.080200", "799.076700", "799.110300", "799.129700", "799.134900", "799.134300", "799.128100", "799.125700", "799.127100", "799.129400", "799.132500", "799.154300", "799.194700", "799.201800", "799.175500", "799.171700", "799.190300", "799.196200", "799.189200", "799.177900", "799.162100", "799.144000", "799.123500", "799.101500", "799.078000", "799.061000", "799.050300", "799.033600", "799.010900", "798.984800", "798.955200", "798.952900", "798.977900", "798.984100", "798.971400", "798.959700", "798.949000", "798.942900", "798.941200", "798.919700", "798.878400", "798.860200", "798.865100", "798.848700", "798.811200", "798.773700", "798.736200", "798.724800", "798.739400", "798.754100", "798.768700", "798.772500", "798.765300", "798.744200", "798.709100", "798.698700", "798.713100", "798.715800", "798.706800", "798.701100", "798.698500", "798.745600", "798.842400", "798.894400", "798.901500", "798.997800", "799.183100", "799.347900", "799.492200", "799.636500", "799.780800", "799.851400", "799.848100", "799.810800", "799.739500", "799.705200", "799.708100", "799.710300", "799.711700", "799.748000", "799.819300", "799.872400", "799.907400", "799.971000", "800.063300", "800.139000", "800.197900", "800.257800", "800.318500", "800.382400", "800.449200", "800.525200", "800.610200", "800.741600", "800.919500", "801.008400"]
    ]
  },
  "elements": {
    "resistivity_log10": [
      ["1.148086", "1.163179", "1.199133", "0.757295", "0.808802", "1.060868", "0.880706", "1.073749", "1.051668", "1.042924", "1.116064", "0.964052", "0.989860", "1.224313", "1.286235", "0.857221", "0.833481", "1.010228", "1.037645", "1.060388", "1.213490", "0.927274", "1.060447", "0.893520", "0.979505", "0.901153", "0.706004", "1.117100", "0.931262", "1.015808", "0.680928", "1.416693", "1.180595", "0.555442", "1.129441", "0.704636", "0.862625", "0.918358", "0.814288", "1.075940", "0.804251", "1.507508", "1.493455", "1.129090", "1.514228", "0.349994", "0.412825", "2.404573", "1.195457", "0.931534", "2.921719", "-0.256196", "1.003371", "0.600066", "1.333391", "0.759851", "0.887222", "1.149779", "0.850337", "1.112680", "0.519988", "1.311237", "0.840871", "1.009493", "0.875703", "1.089523", "1.085689", "1.113478", "1.499807", "0.538029", "1.089518", "0.845958", "1.196871", "1.129916", "0.920828", "1.366483", "1.272577", "0.676748", "0.700138", "0.757173", "0.448361", "1.314438", "1.477312", "0.702167", "1.713621", "0.206611", "1.950623", "0.301191", "1.143302", "1.285152", "0.963238", "1.866698", "1.135168", "1.391182", "1.559680", "0.482230", "1.900925", "1.197309", "0.969974", "1.369818", "2.100760", "2.370663", "1.655887", "1.203072", "1.704740", "1.193688", "1.504638", "1.107063", "0.717169", "1.171450", "0.798899", "1.205707", "0.784278", "1.265771", "1.303942", "0.305206", "0.471889", "1.047074", "0.615506", "2.069920", "0.881539", "0.892199", "0.795939", "0.924820", "1.291741", "0.749636", "0.797004", "-0.100540", "-0.485408"],
      ["1.168800", "1.180997", "1.206290", "0.799715", "0.846315", "1.085015", "0.873359", "1.050115", "1.044521", "0.998424", "1.060281", "0.948780", "0.941952", "1.117895", "1.283424", "1.001650", "0.853644", "0.976106", "0.954429", "1.064381", "1.270186", "0.929877", "1.052353", "0.914695", "0.982150", "0.899918", "0.725096", "1.114406", "1.004901", "1.023966", "0.691034", "1.412852", "1.188008", "0.551053", "1.009733", "0.649203", "0.806030", "0.896381", "0.804634", "1.040971", "0.909034", "1.479023", "1.522636", "1.195876", "1.473632", "0.434895", "0.328542", "2.068350", "1.081535", "0.938588", "2.456673", "-0.145197", "0.985979", "0.692409", "1.315914", "0.915785", "1.049264", "1.192916", "0.898325", "1.097930", "0.511161", "1.170811", "0.872566", "1.037955", "0.861505", "1.067547", "0.978888", "1.120075", "1.552017", "0.617078", "1.065115", "0.972981", "1.219344", "1.191995", "1.038492", "1.361645", "1.210596", "0.660163", "0.701881", "0.756262", "0.470297", "1.338967", "1.523722", "0.676055", "1.683679", "0.494664", "1.847968", "0.410303", "1.268231", "1.483103", "1.149902", "1.814581", "1.184876", "1.452196", "1.596869", "0.665152", "1.724130", "1.581302", "1.360399", "1.370655", "1.763321", "2.121687", "1.675705", "1.257048", "1.680281", "1.330714", "1.610182", "1.289321", "1.007484", "1.372799", "1.105339", "1.259072", "1.011265", "1.272951", "1.278573", "0.518077", "0.576345", "1.055366", "0.731729", "1.716522", "0.913109", "0.945376", "0.774564", "0.824584", "1.077571", "0.644257", "0.687592", "-0.219321", "-0.306206"],
      ["1.230458", "1.216787", "1.211946", "0.888611", "0.913280", "1.135538", "0.857723", "0.994259", "1.032617", "0.912189", "0.951831", "0.909265", "0.846915", "0.916784", "1.285199", "1.233873", "0.882151", "0.916778", "0.778949", "1.072372", "1.378571", "0.935266", "1.035644", "0.955105", "0.987550", "0.894575", "0.778822", "1.106484", "1.140110", "1.033093", "0.720037", "1.429155", "1.211488", "0.519710", "0.820044", "0.546613", "0.690954", "0.840349", "0.800477", "1.055578", "1.120016", "1.467360", "1.569197", "1.338540", "1.353505", "0.593286", "0.174732", "1.483275", "0.815517", "0.948630", "1.642341", "0.070165", "0.948873", "0.889088", "1.274381", "1.231563", "1.340344", "1.280785", "1.005404", "1.067030", "0.478054", "0.878316", "0.954089", "1.095473", "0.831410", "1.031621", "0.753882", "1.122363", "1.672259", "0.819162", "1.011370", "1.194222", "1.269807", "1.317030", "1.251408", "1.336201", "1.088151", "0.636464", "0.708851", "0.746569", "0.532449", "1.369785", "1.614434", "0.636980", "1.613698", "1.063694", "1.656319", "0.619494", "1.516639", "1.876395", "1.528743", "1.707155", "1.283046", "1.573167", "1.628330", "1.019802", "1.373107", "2.375066", "2.166864", "1.342638", "1.054239", "1.623975", "1.708648", "1.366343", "1.649657", "1.536591", "1.751917", "1.647928", "1.579709", "1.795855", "1.722188", "1.458007", "1.504057", "1.286473", "1.232915", "1.002460", "0.803080", "1.054933", "0.960143", "1.056929", "0.980928", "1.088412", "0.739656", "0.623118", "0.660941", "0.424954", "0.446381", "-0.454617", "0.033898"],
      ["1.466745", "1.428875", "1.342328", "1.086570", "1.073234", "1.124778", "0.744131", "0.683864", "0.886042", "0.766541", "0.533593", "0.769678", "0.759261", "0.816093", "1.246419", "1.426460", "0.825655", "0.702923", "0.708466", "0.843768", "1.224889", "0.980374", "1.024401", "0.979204", "0.964929", "0.928690", "0.916340", "1.092143", "1.161211", "0.978719", "0.818072", "1.091202", "0.864621", "0.609475", "0.774291", "0.609566", "0.646545", "0.787464", "0.888644", "1.146595", "1.283786", "1.419758", "1.564448", "1.600734", "1.406040", "0.792266", "0.273910", "0.796931", "0.852509", "1.090218", "0.950872", "0.394718", "0.962713", "1.256558", "1.458941", "1.787070", "1.734035", "1.495911", "1.228583", "1.007951", "0.492245", "0.638907", "1.007434", "0.981494", "0.742056", "0.787904", "0.673925", "0.961906", "1.602575", "1.105395", "1.191273", "1.656786", "1.612250", "1.826600", "1.540696", "1.352882", "0.938420", "0.698427", "0.766705", "0.971118", "0.628269", "1.574116", "1.699467", "0.849333", "1.725062", "1.596383", "1.784101", "1.225925", "2.027322", "2.863392", "2.122695", "1.880497", "1.422704", "1.668739", "1.705228", "1.358016", "1.500525", "3.014136", "3.075503", "1.715226", "1.016103", "2.213712", "1.953593", "1.411586", "1.569945", "1.721562", "1.914969", "1.962942", "1.998403", "2.180871", "1.900326", "1.775674", "1.796821", "1.613235", "1.450018", "1.278221", "1.107648", "1.154613", "1.149380", "0.966227", "0.849474", "0.929271", "0.694474", "0.579507", "0.412434", "0.287874", "0.185042", "-0.100348", "0.160054"],
      ["1.120277", "1.227300", "1.450892", "1.216893", "1.033122", "1.028339", "0.612059", "0.564724", "0.710279", "0.756020", "0.662213", "0.706794", "0.665808", "0.687470", "0.952884", "0.961580", "0.606915", "0.560195", "0.558995", "0.577120", "0.891896", "0.922965", "0.950152", "0.934642", "0.924725", "0.895832", "0.903386", "1.028041", "1.044446", "0.905240", "0.749029", "0.924278", "0.805360", "0.659210", "0.848633", "0.792316", "0.811868", "0.850047", "0.960574", "1.143948", "1.322660", "1.438113", "1.577403", "1.576167", "1.439458", "1.016079", "0.647053", "1.030863", "0.958482", "1.322629", "1.265537", "0.685182", "0.975870", "1.563053", "1.816741", "2.013640", "1.694871", "1.528994", "1.241908", "0.890022", "0.573989", "0.604928", "0.811513", "0.764870", "0.676145", "0.730782", "0.653022", "0.833894", "1.293565", "1.232769", "1.491022", "1.688943", "1.656719", "1.763409", "1.528527", "1.172395", "0.919754", "0.817929", "0.875254", "0.901935", "0.790184", "1.538566", "1.555204", "1.171576", "1.869166", "2.180238", "2.000773", "1.915467", "2.174159", "2.983481", "2.415523", "1.896911", "1.576502", "1.660796", "1.571795", "1.537041", "1.771344", "2.822339", "3.111674", "1.901265", "1.582023", "3.034969", "2.466885", "1.686162", "1.501757", "1.712864", "1.968647", "2.085743", "2.167477", "2.206636", "2.049803", "1.924108", "1.856354", "1.729230", "1.586684", "1.428271", "1.347137", "1.318694", "1.310836", "1.079354", "0.821205", "0.854974", "0.525195", "0.517964", "0.514556", "0.388850", "0.372300", "0.400709", "0.575577"],
      ["0.995984", "1.090775", "1.283787", "1.107276", "0.961735", "0.886985", "0.503895", "0.410479", "0.526318", "0.670869", "0.658158", "0.679022", "0.651261", "0.620100", "0.632897", "0.611434", "0.465412", "0.410992", "0.398747", "0.387248", "0.584890", "0.801991", "0.815435", "0.804650", "0.803314", "0.796676", "0.830488", "0.864682", "0.858359", "0.762843", "0.708278", "0.818080", "0.785544", "0.735177", "0.862425", "0.948372", "0.947847", "0.962079", "1.006902", "1.137621", "1.289202", "1.422246", "1.554705", "1.591981", "1.540366", "1.265641", "1.086570", "1.084727", "1.122720", "1.366421", "1.349963", "1.056195", "1.092969", "1.419227", "1.707137", "1.716368", "1.577157", "1.423354", "1.154836", "0.799259", "0.638159", "0.630702", "0.667048", "0.653450", "0.666036", "0.704633", "0.656851", "0.751453", "1.081780", "1.187041", "1.466035", "1.560870", "1.546873", "1.562722", "1.337903", "1.049183", "0.936740", "0.903472", "0.937938", "0.921663", "0.940210", "1.460068", "1.463810", "1.440102", "2.031249", "2.447329", "2.289775", "2.228946", "2.278474", "2.764585", "2.504588", "1.887673", "1.663027", "1.633244", "1.575949", "1.567207", "1.914668", "2.517346", "2.840020", "2.117475", "2.303742", "3.401729", "2.960748", "1.925187", "1.436004", "1.748527", "1.994031", "2.189765", "2.254978", "2.187942", "2.072784", "1.961914", "1.815838", "1.667763", "1.599765", "1.459150", "1.381410", "1.400899", "1.375364", "1.099225", "0.824835", "0.727971", "0.484449", "0.405395", "0.426312", "0.494106", "0.553595", "0.705542", "0.835200"],
      ["0.855006", "0.921890", "1.062837", "0.969336", "0.856993", "0.725369", "0.407121", "0.281701", "0.368358", "0.590187", "0.629917", "0.667656", "0.631155", "0.532236", "0.459677", "0.418102", "0.355144", "0.310976", "0.314270", "0.313598", "0.412015", "0.691217", "0.682145", "0.636448", "0.629222", "0.637202", "0.686275", "0.692412", "0.681200", "0.637082", "0.630252", "0.730371", "0.731422", "0.734336", "0.833981", "0.973480", "0.992824", "1.005745", "1.024327", "1.092291", "1.181806", "1.335518", "1.431288", "1.534232", "1.586835", "1.393013", "1.370065", "1.341218", "1.294127", "1.303770", "1.316749", "1.227102", "1.226610", "1.318949", "1.487099", "1.552219", "1.421294", "1.176883", "0.944843", "0.750665", "0.674220", "0.640773", "0.631814", "0.642585", "0.695890", "0.749843", "0.754441", "0.769281", "0.904741", "1.110163", "1.319345", "1.376688", "1.371993", "1.283473", "1.097685", "0.953736", "0.950253", "0.939686", "0.930307", "0.907395", "1.020023", "1.389638", "1.366496", "1.448076", "1.941543", "2.351809", "2.389420", "2.291684", "2.308308", "2.493316", "2.458762", "2.081594", "1.860334", "1.715996", "1.623843", "1.518360", "1.850218", "2.149922", "2.399056", "2.309219", "2.329817", "2.607978", "2.117926", "1.953976", "1.640424", "1.861163", "2.127767", "2.245709", "2.267534", "2.137630", "1.995457", "1.865234", "1.722329", "1.548331", "1.525268", "1.442188", "1.332050", "1.368097", "1.345055", "1.030865", "0.790359", "0.630660", "0.469256", "0.365676", "0.352331", "0.464994", "0.595415", "0.790874", "0.932429"],
      ["0.605952", "0.683452", "0.851638", "0.815815", "0.721218", "0.578621", "0.322737", "0.226891", "0.264676", "0.448192", "0.550555", "0.599919", "0.553799", "0.436772", "0.329077", "0.310253", "0.299937", "0.283565", "0.307337", "0.335116", "0.373405", "0.520690", "0.543967", "0.506323", "0.487876", "0.487910", "0.531085", "0.530682", "0.541155", "0.531282", "0.572140", "0.647279", "0.679571", "0.751823", "0.806228", "0.929836", "0.980684", "0.983880", "1.006186", "1.040064", "1.123971", "1.239248", "1.382811", "1.521598", "1.542897", "1.526734", "1.527765", "1.512963", "1.384159", "1.268961", "1.313960", "1.280303", "1.145873", "1.155480", "1.121475", "1.064406", "0.985633", "0.877290", "0.772941", "0.729110", "0.692446", "0.696068", "0.675520", "0.676953", "0.758382", "0.795963", "0.777783", "0.754469", "0.860837", "0.992549", "1.113779", "1.146566", "1.135273", "1.008198", "0.938899", "0.883695", "0.923535", "0.941734", "0.929090", "0.915996", "1.043527", "1.287855", "1.243091", "1.399153", "1.719365", "2.048254", "2.133220", "2.078085", "2.006004", "2.316299", "2.296897", "2.141636", "2.007832", "1.820910", "1.640404", "1.446946", "1.610613", "1.816585", "1.979169", "2.265126", "2.292004", "2.279662", "2.216979", "2.026245", "1.775545", "2.044068", "2.211268", "2.222900", "2.148524", "2.016598", "1.890029", "1.752972", "1.608663", "1.431543", "1.408809", "1.381978", "1.295308", "1.282204", "1.255932", "0.990365", "0.754034", "0.601035", "0.459889", "0.374327", "0.345396", "0.436035", "0.570536", "0.770118", "0.878824"],
      ["0.562929", "0.607530", "0.702256", "0.669506", "0.583256", "0.442130", "0.251774", "0.205975", "0.225176", "0.315615", "0.441875", "0.505497", "0.465040", "0.361188", "0.267505", "0.265241", "0.266937", "0.267040", "0.308269", "0.327123", "0.374506", "0.434086", "0.484461", "0.472072", "0.445240", "0.403513", "0.426670", "0.431436", "0.476469", "0.467909", "0.524759", "0.564756", "0.652608", "0.729358", "0.749128", "0.839210", "0.893610", "0.924671", "0.944056", "0.978966", "1.036710", "1.134868", "1.270032", "1.389172", "1.455800", "1.488091", "1.512692", "1.448241", "1.394003", "1.296263", "1.230634", "1.194531", "1.117213", "0.971810", "0.859413", "0.794326", "0.740286", "0.710507", "0.730285", "0.721731", "0.728272", "0.722844", "0.683277", "0.693928", "0.803148", "0.833992", "0.828472", "0.812985", "0.848968", "0.910408", "0.964703", "0.972634", "0.985370", "0.845070", "0.862739", "0.853047", "0.880097", "0.942738", "0.927147", "0.895641", "0.993082", "1.180420", "1.177712", "1.256335", "1.470396", "1.712082", "1.795377", "1.962778", "2.001565", "2.077674", "2.136448", "2.123576", "2.038960", "1.896622", "1.660348", "1.416232", "1.446305", "1.590619", "1.635220", "1.986978", "2.234386", "2.104973", "1.755515", "1.672256", "1.921452", "2.123288", "2.175808", "2.084455", "2.009964", "1.893000", "1.764266", "1.621417", "1.480812", "1.327582", "1.304130", "1.285587", "1.234366", "1.168193", "1.121867", "0.941437", "0.750166", "0.611148", "0.491640", "0.414528", "0.389874", "0.430696", "0.566911", "0.732329", "0.686761"],
      ["0.570176", "0.573214", "0.571643", "0.548881", "0.470067", "0.339398", "0.216553", "0.208675", "0.201063", "0.235756", "0.341646", "0.411034", "0.384556", "0.308115", "0.250082", "0.239999", "0.250763", "0.253598", "0.294931", "0.327755", "0.359268", "0.382489", "0.394083", "0.390763", "0.391339", "0.364850", "0.378820", "0.372271", "0.423793", "0.447528", "0.460092", "0.522275", "0.574223", "0.637151", "0.664237", "0.710191", "0.764065", "0.802634", "0.833270", "0.861258", "0.911746", "0.992470", "1.096059", "1.217174", "1.297795", "1.361877", "1.393212", "1.360545", "1.350003", "1.245393", "1.179024", "1.139926", "1.054136", "0.910023", "0.811272", "0.734402", "0.710239", "0.722452", "0.718132", "0.728756", "0.734468", "0.718305", "0.679218", "0.699858", "0.813541", "0.845605", "0.852338", "0.831856", "0.844566", "0.867768", "0.881592", "0.884411", "0.852911", "0.768117", "0.805857", "0.835110", "0.839514", "0.948094", "0.957195", "0.900373", "0.903896", "1.039993", "1.052818", "1.112080", "1.261785", "1.410938", "1.645662", "1.820445", "1.906740", "1.941151", "1.993658", "2.063500", "2.064924", "1.971152", "1.738786", "1.451459", "1.412733", "1.476916", "1.467358", "1.593967", "2.021914", "2.289925", "2.210553", "2.063742", "1.927910", "2.112033", "2.043513", "2.012134", "1.925054", "1.772414", "1.610034", "1.490933", "1.370317", "1.243215", "1.202450", "1.195213", "1.150170", "1.069972", "1.005976", "0.885964", "0.752577", "0.632215", "0.541911", "0.479323", "0.443548", "0.458620", "0.563008", "0.631240", "0.559134"],
      ["0.544414", "0.533875", "0.509430", "0.472294", "0.398659", "0.300401", "0.227309", "0.225390", "0.207418", "0.230145", "0.291419", "0.347215", "0.328841", "0.275755", "0.243970", "0.239574", "0.257257", "0.266550", "0.288477", "0.361629", "0.371233", "0.357907", "0.366976", "0.366256", "0.383892", "0.384237", "0.400418", "0.385276", "0.415494", "0.445172", "0.447907", "0.447817", "0.486785", "0.547648", "0.577514", "0.597463", "0.625050", "0.667600", "0.715825", "0.747634", "0.798557", "0.866368", "0.942564", "1.025490", "1.077928", "1.156367", "1.246944", "1.241763", "1.259118", "1.210312", "1.146773", "1.071894", "0.983991", "0.895895", "0.820031", "0.785852", "0.752320", "0.755169", "0.733869", "0.735244", "0.729301", "0.709966", "0.697077", "0.719257", "0.812706", "0.854186", "0.830502", "0.827648", "0.840690", "0.856438", "0.849274", "0.849558", "0.809764", "0.767930", "0.772754", "0.811130", "0.846454", "0.877045", "0.932240", "0.928806", "0.868785", "0.896293", "0.944357", "0.988518", "1.119181", "1.277519", "1.470726", "1.660312", "1.791664", "1.878563", "1.934519", "2.023618", "2.079372", "2.025888", "1.851407", "1.554555", "1.483308", "1.482562", "1.429179", "1.447239", "1.693842", "1.878945", "1.889669", "1.891536", "1.900881", "2.089063", "2.019134", "1.989473", "1.822857", "1.652982", "1.511904", "1.385368", "1.277898", "1.187666", "1.146442", "1.131602", "1.081007", "1.003382", "0.939983", "0.860868", "0.759884", "0.671263", "0.604712", "0.559854", "0.540509", "0.546067", "0.577054", "0.608055", "0.505644"],
      ["0.533968", "0.516971", "0.482523", "0.461236", "0.404920", "0.312658", "0.270510", "0.277639", "0.267693", "0.250858", "0.273567", "0.323722", "0.307995", "0.266165", "0.258353", "0.261828", "0.276729", "0.291674", "0.323104", "0.362267", "0.364861", "0.352474", "0.354940", "0.355682", "0.383513", "0.385899", "0.401544", "0.392486", "0.415102", "0.435313", "0.417582", "0.426125", "0.452549", "0.487083", "0.512690", "0.563427", "0.560106", "0.566964", "0.602683", "0.634982", "0.669631", "0.724497", "0.784023", "0.858593", "0.905796", "0.978206", "1.062543", "1.070943", "1.064736", "1.062001", "1.061429", "1.016046", "0.967555", "0.902546", "0.842046", "0.797407", "0.770116", "0.765699", "0.751505", "0.741590", "0.729438", "0.706525", "0.711563", "0.734196", "0.770342", "0.844420", "0.836557", "0.830861", "0.845498", "0.848369", "0.854037", "0.838341", "0.819531", "0.772391", "0.770622", "0.784759", "0.809669", "0.816116", "0.850801", "0.894224", "0.845190", "0.851508", "0.885685", "0.943642", "1.038605", "1.126928", "1.326218", "1.511450", "1.666732", "1.782174", "1.854888", "1.961391", "2.047038", "2.044280", "1.923153", "1.705235", "1.645372", "1.609358", "1.573215", "1.425635", "1.514129", "1.654092", "1.730951", "1.775423", "1.871637", "1.965818", "1.912304", "1.847920", "1.677244", "1.524938", "1.407735", "1.300563", "1.214338", "1.172264", "1.150850", "1.113434", "1.061895", "0.962616", "0.911310", "0.863579", "0.782229", "0.727289", "0.677353", "0.641644", "0.630308", "0.625356", "0.655777", "0.664644", "0.590855"],
      ["0.530553", "0.514522", "0.484100", "0.464018", "0.406618", "0.346940", "0.333986", "0.334125", "0.331666", "0.333162", "0.331209", "0.338961", "0.322883", "0.307071", "0.325811", "0.331733", "0.320306", "0.331415", "0.349432", "0.369059", "0.372238", "0.365036", "0.367347", "0.368128", "0.399963", "0.390773", "0.383838", "0.382571", "0.401106", "0.415992", "0.416641", "0.405005", "0.450244", "0.474588", "0.481722", "0.551261", "0.549790", "0.535049", "0.546205", "0.568927", "0.589922", "0.627557", "0.659215", "0.719472", "0.761319", "0.817997", "0.890502", "0.901753", "0.913832", "0.931556", "0.929854", "0.909122", "0.881670", "0.849866", "0.820093", "0.786008", "0.766231", "0.756086", "0.754314", "0.744425", "0.714542", "0.715155", "0.723089", "0.741317", "0.756304", "0.825816", "0.804036", "0.821815", "0.839655", "0.849664", "0.824019", "0.833873", "0.828350", "0.777572", "0.760616", "0.778178", "0.756405", "0.721453", "0.748770", "0.813363", "0.822231", "0.831953", "0.837918", "0.878816", "0.923143", "1.022789", "1.204507", "1.373201", "1.535625", "1.674169", "1.755118", "1.850731", "1.969604", "1.988276", "1.940847", "1.805558", "1.776666", "1.772512", "1.704569", "1.551321", "1.578791", "1.639856", "1.731825", "1.719488", "1.827111", "1.883364", "1.846291", "1.699685", "1.551025", "1.414020", "1.307640", "1.221617", "1.185936", "1.173106", "1.152782", "1.100889", "1.039878", "0.958314", "0.909981", "0.866784", "0.827098", "0.789235", "0.755469", "0.729025", "0.730433", "0.728215", "0.742439", "0.751934", "0.751175"],
      ["0.535293", "0.522999", "0.500580", "0.483882", "0.454024", "0.417935", "0.401002", "0.394339", "0.384349", "0.377976", "0.367449", "0.366473", "0.354852", "0.348777", "0.379740", "0.380688", "0.376995", "0.382474", "0.389334", "0.396263", "0.399575", "0.401664", "0.401582", "0.402244", "0.426445", "0.422258", "0.403120", "0.395848", "0.408026", "0.416859", "0.420128", "0.409387", "0.413775", "0.471572", "0.476820", "0.545618", "0.568097", "0.556583", "0.550509", "0.570030", "0.576948", "0.589675", "0.613772", "0.638451", "0.658523", "0.695685", "0.748846", "0.777512", "0.787651", "0.804989", "0.801190", "0.799845", "0.794895", "0.783639", "0.775332", "0.765837", "0.755697", "0.748212", "0.735042", "0.713746", "0.707398", "0.712939", "0.719642", "0.725960", "0.757850", "0.784412", "0.789429", "0.796427", "0.822777", "0.829064", "0.815727", "0.819313", "0.833210", "0.776581", "0.749314", "0.757472", "0.708990", "0.669153", "0.688801", "0.719543", "0.758247", "0.772014", "0.772367", "0.789053", "0.847482", "0.942028", "1.102945", "1.235602", "1.380106", "1.535528", "1.629470", "1.713884", "1.827761", "1.876729", "1.829487", "1.809663", "1.827169", "1.838186", "1.765527", "1.685693", "1.698629", "1.753770", "1.823387", "1.946766", "1.905731", "1.798755", "1.684862", "1.572048", "1.436302", "1.333068", "1.252024", "1.191498", "1.153023", "1.147509", "1.130599", "1.116064", "1.044777", "0.967331", "0.935552", "0.906832", "0.877570", "0.852516", "0.830748", "0.813922", "0.817839", "0.808802", "0.817570", "0.828823", "0.887581"],
      ["0.563951", "0.557042", "0.545201", "0.539805", "0.521441", "0.503596", "0.491728", "0.482674", "0.469775", "0.455848", "0.440079", "0.435987", "0.430001", "0.426501", "0.455785", "0.458346", "0.455678", "0.455943", "0.452957", "0.458353", "0.457570", "0.454585", "0.460768", "0.458692", "0.460092", "0.456608", "0.446692", "0.429761", "0.433164", "0.443027", "0.448112", "0.440146", "0.432992", "0.457571", "0.469688", "0.527847", "0.558180", "0.571203", "0.577531", "0.597201", "0.605173", "0.607172", "0.622125", "0.643892", "0.648055", "0.645341", "0.671329", "0.685921", "0.707610", "0.726395", "0.725220", "0.729006", "0.730122", "0.727845", "0.724216", "0.719186", "0.715971", "0.708497", "0.701710", "0.697433", "0.709595", "0.715380", "0.718061", "0.725970", "0.761169", "0.775604", "0.766556", "0.763466", "0.780697", "0.782526", "0.790021", "0.782550", "0.793586", "0.758334", "0.726501", "0.731598", "0.691336", "0.661329", "0.673633", "0.687367", "0.701868", "0.717880", "0.722014", "0.746524", "0.801205", "0.871863", "0.994198", "1.098676", "1.228264", "1.370802", "1.469360", "1.549830", "1.646663", "1.710682", "1.731707", "1.763387", "1.774090", "1.770493", "1.761774", "1.752212", "1.764160", "1.844034", "1.918693", "1.878160", "1.741547", "1.669108", "1.561548", "1.450401", "1.354034", "1.279713", "1.222986", "1.179093", "1.153466", "1.134859", "1.115465", "1.110034", "1.084375", "1.024051", "0.975342", "0.957313", "0.934926", "0.916476", "0.901787", "0.891637", "0.895402", "0.886355", "0.888667", "0.898262", "0.951863"],
      ["0.625686", "0.622270", "0.616044", "0.618083", "0.618210", "0.610801", "0.582646", "0.570800", "0.559023", "0.543058", "0.526423", "0.526037", "0.524743", "0.522267", "0.543931", "0.546382", "0.544606", "0.544802", "0.533187", "0.532312", "0.523257", "0.519236", "0.529395", "0.527120", "0.518380", "0.521916", "0.520567", "0.497372", "0.493347", "0.509615", "0.516191", "0.466991", "0.493850", "0.517227", "0.520257", "0.547780", "0.566945", "0.571126", "0.587866", "0.601857", "0.627219", "0.629838", "0.644173", "0.646953", "0.650336", "0.657890", "0.666021", "0.664585", "0.676601", "0.681810", "0.685179", "0.691957", "0.694192", "0.692796", "0.692536", "0.691571", "0.690472", "0.692414", "0.693610", "0.699045", "0.711828", "0.704015", "0.704762", "0.711884", "0.726863", "0.749925", "0.749063", "0.764697", "0.777067", "0.768508", "0.745574", "0.732712", "0.738246", "0.720537", "0.708497", "0.710639", "0.696254", "0.673300", "0.674756", "0.685149", "0.692669", "0.701259", "0.703900", "0.728174", "0.766768", "0.813252", "0.896292", "0.969585", "1.070251", "1.199194", "1.288114", "1.366951", "1.449643", "1.509629", "1.544146", "1.598511", "1.621471", "1.621402", "1.649068", "1.690903", "1.732695", "1.728545", "1.729681", "1.708151", "1.588905", "1.522560", "1.446221", "1.371320", "1.303668", "1.247932", "1.206259", "1.175971", "1.153853", "1.135513", "1.122128", "1.112013", "1.100696", "1.085052", "1.060112", "1.013687", "0.989995", "0.977868", "0.966779", "0.958172", "0.951906", "0.951930", "0.947439", "0.949174", "0.994759"],
      ["0.714335", "0.700858", "0.670798", "0.662308", "0.669736", "0.680703", "0.675946", "0.656290", "0.645119", "0.630472", "0.620450", "0.622003", "0.620707", "0.617703", "0.628445", "0.629336", "0.626719", "0.625307", "0.613586", "0.607148", "0.606598", "0.603886", "0.606868", "0.603528", "0.597897", "0.599413", "0.590992", "0.571991", "0.576137", "0.577127", "0.569178", "0.550993", "0.544827", "0.572125", "0.574531", "0.559992", "0.582399", "0.583551", "0.595618", "0.612273", "0.632723", "0.646348", "0.654175", "0.652856", "0.659323", "0.667532", "0.671148", "0.668149", "0.676414", "0.679611", "0.680317", "0.682163", "0.686243", "0.687965", "0.688540", "0.690004", "0.693296", "0.695481", "0.698555", "0.703187", "0.706908", "0.708850", "0.711860", "0.715072", "0.723472", "0.723096", "0.722094", "0.721076", "0.725952", "0.720975", "0.707502", "0.706452", "0.711065", "0.697638", "0.694093", "0.705135", "0.710259", "0.699562", "0.693958", "0.690753", "0.691407", "0.693448", "0.702731", "0.719244", "0.750854", "0.777789", "0.825446", "0.873010", "0.946736", "1.041718", "1.112516", "1.175508", "1.242339", "1.293295", "1.334439", "1.393019", "1.416300", "1.423395", "1.453883", "1.514901", "1.549577", "1.557143", "1.545436", "1.544661", "1.498989", "1.393286", "1.360560", "1.307482", "1.260758", "1.223464", "1.193228", "1.168452", "1.151483", "1.134086", "1.120390", "1.112248", "1.108421", "1.097456", "1.090387", "1.074242", "1.057683", "1.032085", "1.019384", "1.011630", "1.004749", "0.998487", "0.995188", "0.991767", "1.026882"],
      ["0.804014", "0.784442", "0.745650", "0.728160", "0.732897", "0.755030", "0.756073", "0.733327", "0.724051", "0.711496", "0.706430", "0.707927", "0.706355", "0.704248", "0.709569", "0.710748", "0.705514", "0.699770", "0.696451", "0.693234", "0.686601", "0.688503", "0.687122", "0.681311", "0.674434", "0.668142", "0.661783", "0.660659", "0.656537", "0.653699", "0.649279", "0.645768", "0.640622", "0.638192", "0.635259", "0.626966", "0.621366", "0.615879", "0.626748", "0.636830", "0.647927", "0.662501", "0.666095", "0.665011", "0.670165", "0.675397", "0.681510", "0.679865", "0.685394", "0.688867", "0.689514", "0.691532", "0.696678", "0.700849", "0.702050", "0.703503", "0.704393", "0.707642", "0.709021", "0.712957", "0.715770", "0.717882", "0.719866", "0.721693", "0.725296", "0.732384", "0.731341", "0.722916", "0.716861", "0.713462", "0.693207", "0.689058", "0.679038", "0.677456", "0.680924", "0.694450", "0.707482", "0.714336", "0.725484", "0.709610", "0.706359", "0.704515", "0.702127", "0.720479", "0.745095", "0.764114", "0.788557", "0.818184", "0.861912", "0.925599", "0.976160", "1.020252", "1.068551", "1.105838", "1.140703", "1.190558", "1.206534", "1.216037", "1.247057", "1.311576", "1.362024", "1.345773", "1.352138", "1.365415", "1.330771", "1.297633", "1.279842", "1.246277", "1.214384", "1.191811", "1.174658", "1.159253", "1.145367", "1.131296", "1.119305", "1.110207", "1.103811", "1.099673", "1.095655", "1.088200", "1.079846", "1.071499", "1.062698", "1.051164", "1.043174", "1.036783", "1.031699", "1.047142", "1.047893"],
      ["0.876010", "0.859488", "0.824708", "0.800772", "0.801351", "0.814488", "0.817665", "0.803902", "0.795375", "0.784828", "0.780779", "0.781973", "0.782654", "0.782015", "0.776916", "0.767915", "0.765588", "0.760189", "0.758585", "0.763106", "0.757259", "0.742710", "0.738153", "0.734947", "0.728426", "0.721129", "0.721294", "0.717376", "0.712240", "0.710039", "0.707608", "0.699988", "0.687643", "0.686451", "0.687832", "0.683493", "0.665491", "0.683439", "0.685348", "0.676651", "0.681992", "0.684484", "0.683792", "0.686214", "0.693172", "0.697469", "0.700553", "0.699316", "0.706114", "0.708759", "0.709654", "0.711654", "0.716749", "0.720090", "0.721887", "0.723002", "0.725737", "0.727142", "0.727985", "0.728755", "0.730227", "0.733824", "0.737751", "0.739530", "0.737503", "0.738257", "0.739338", "0.735011", "0.723861", "0.718363", "0.700640", "0.687127", "0.682613", "0.680595", "0.682488", "0.690860", "0.698784", "0.713267", "0.729899", "0.738766", "0.735545", "0.711287", "0.711363", "0.718629", "0.739478", "0.757982", "0.771959", "0.789230", "0.814965", "0.852957", "0.886998", "0.917523", "0.948016", "0.973501", "0.999838", "1.034897", "1.046288", "1.053257", "1.076858", "1.147531", "1.196226", "1.165331", "1.186005", "1.211514", "1.218296", "1.222128", "1.209965", "1.191150", "1.173323", "1.161151", "1.151126", "1.141178", "1.131887", "1.122196", "1.113531", "1.106059", "1.099828", "1.094217", "1.090457", "1.087460", "1.082706", "1.078323", "1.072494", "1.065987", "1.059482", "1.051590", "1.049067", "1.087779", "1.082218"],
      ["0.948143", "0.929357", "0.896582", "0.856877", "0.851690", "0.868192", "0.872935", "0.864492", "0.856944", "0.848416", "0.842622", "0.840870", "0.839120", "0.836060", "0.830305", "0.823574", "0.820023", "0.816224", "0.813590", "0.811033", "0.804605", "0.795135", "0.790577", "0.787961", "0.782904", "0.778152", "0.776305", "0.772446", "0.767805", "0.765112", "0.762417", "0.757942", "0.757409", "0.758494", "0.753515", "0.746398", "0.744822", "0.742610", "0.739181", "0.739853", "0.739302", "0.738509", "0.739161", "0.739521", "0.739859", "0.741048", "0.742018", "0.742118", "0.745004", "0.747235", "0.747846", "0.748931", "0.750612", "0.753516", "0.753920", "0.755291", "0.756126", "0.757568", "0.755708", "0.755072", "0.753257", "0.752071", "0.754537", "0.756063", "0.752338", "0.748303", "0.749103", "0.738960", "0.728338", "0.721718", "0.703905", "0.692334", "0.689208", "0.684737", "0.688117", "0.689251", "0.694036", "0.708339", "0.732257", "0.745089", "0.742532", "0.728466", "0.728490", "0.732302", "0.735786", "0.748672", "0.762799", "0.775163", "0.793245", "0.817349", "0.838584", "0.858075", "0.878949", "0.897938", "0.917298", "0.937616", "0.945689", "0.947147", "0.962283", "1.021943", "1.056865", "1.056640", "1.108508", "1.150679", "1.135437", "1.185174", "1.182407", "1.153584", "1.137471", "1.127164", "1.121087", "1.114700", "1.108974", "1.103684", "1.098704", "1.093700", "1.089813", "1.086248", "1.082776", "1.079702", "1.077257", "1.074952", "1.071501", "1.068029", "1.063682", "1.055410", "1.057822", "1.113426", "1.096833"],
      ["1.024406", "1.013499", "0.993155", "0.899538", "0.899659", "0.918058", "0.921282", "0.916891", "0.911142", "0.904313", "0.898587", "0.894573", "0.890472", "0.886667", "0.882778", "0.876900", "0.871323", "0.865286", "0.859346", "0.854418", "0.849062", "0.842226", "0.837354", "0.833849", "0.829365", "0.824770", "0.820774", "0.817449", "0.814138", "0.810680", "0.808024", "0.805325", "0.802516", "0.800677", "0.799193", "0.795802", "0.792190", "0.790175", "0.788605", "0.786487", "0.785341", "0.784977", "0.784475", "0.784013", "0.783985", "0.784343", "0.784754", "0.783059", "0.782940", "0.785870", "0.788003", "0.786722", "0.784447", "0.785089", "0.787462", "0.784537", "0.784222", "0.782020", "0.777596", "0.774970", "0.771958", "0.768292", "0.767656", "0.769288", "0.764087", "0.762175", "0.760181", "0.748603", "0.736667", "0.729498", "0.712216", "0.703592", "0.699616", "0.693813", "0.694089", "0.693396", "0.695384", "0.704186", "0.722760", "0.738271", "0.739311", "0.727173", "0.728918", "0.731897", "0.736781", "0.749088", "0.769887", "0.779934", "0.785724", "0.798154", "0.809327", "0.825131", "0.844291", "0.859657", "0.873041", "0.886371", "0.891515", "0.890898", "0.901594", "0.947185", "0.954829", "0.906309", "0.976901", "1.094747", "1.114828", "1.124489", "1.125098", "1.110361", "1.096055", "1.090039", "1.089805", "1.086609", "1.083771", "1.081745", "1.079731", "1.078607", "1.077295", "1.075304", "1.072948", "1.070917", "1.069363", "1.067971", "1.066533", "1.064798", "1.062336", "1.055573", "1.062908", "1.135948", "1.077123"]
    ]
  }
}
```

**4　繪圖比對：由 node-element.json 畫出（同一份 JSON）**

![由 node-element.json 繪製的圖](md-assets/msm-pcolor.svg)

圖 2：步驟 4 由 `node-element.json` 經 `JSON.parse` 後以 HTML + SVG 繪製的 median MSM pcolor（faceted）。X 軸 Distance \[m\]（0–66 m）、Y 軸 Elevation \[m\]（約 798–822 m）；右側色尺為電阻率 Ω·m，刻度 0、1、3、10、30、90、274、831、2522。繪圖只使用 `nodes` 與 `elements`，不讀原始 MSM；本圖使用第 3 欄電阻率，QCV 不在此圖中。

---

## 09 無損驗證與不採用的做法

| 轉換 | 結果 | 說明 |
| --- | --- | --- |
| **MSM → cell-centered.json → node-element 核心 → cell-centered.json** | 核心不變；完整外框需 `msm_frame` | 選第 3 欄只取欄 1,2,3，選第 4 欄只取欄 1,2,4；元素值與內部座標不變；但只靠節點取中點回推，外框閉合值可能與原始 MSM 有差，所以完整外框一律用 `msm_frame` |
| **cell-centered.json → node-element.json（含 msm\_frame）→ cell-centered.json** | **逐位相同** | `msm_frame` 保存原始欄位 X、上下外框列、最後元素列與外圈數值，全部直接套回 |
| **node-element 核心 → cell-centered.json → node-element** | **核心逐位相同** | 節點 X／Y 與元素值都不變；不需要 `msm_frame`。外圈數值不在核心內，也不能由內部值重算 |
| **cell-centered.json → 三欄 MSM → cell-centered.json** | **逐位相同** | 三欄是 `x, y, 所選欄位`：選電阻率是 `x, y, resistivity_log10`，選 QCV 是 `x, y, qcv` |
| **兩份 cell-centered.json（含 frame）→ 完整四欄 MSM** | **逐位相同** | 座標取兩份共用的同一組；第 3 欄取電阻率那份、第 4 欄取 QCV 那份，用 `merge_to_msm` 合併 |
| **把兩欄放進同一份 JSON** | **不採用** | 一次只考慮一個欄位：電阻率與 QCV 分開存成兩份 `cell-centered.json`（檔名由使用者決定），各自只有一個數值欄位、一個 `value_field` |
| **第 4 欄取 `10^q`** | **錯誤做法** | 欄位標籤 `QCV_in_log10[%]` 的單位是 `%`，再取 `10^q` 會變成天文數字 |

> [!WARNING]
> **為什麼不靠「重算閉合」來補外框：**不帶 `msm_frame`、只靠節點取中點回推，算出來的閉合值可能與原始 MSM 有差。**既然有差，本規範就不採用這種做法**：不去量差多少、不去修補，也不留下那些差異給後續處理。要逐位還原該欄的 `cell-centered.json`，就必須使用帶 `msm_frame` 的 node-element.json；不帶 `msm_frame` 時，node-element.json 只當塊狀模型的核心用，回推結果不當成原始 MSM。

> [!TIP]
> **最終一句話：**`MSM → cell-centered.json ⇄ node-element.json`。選第 1、2、3 欄時 `value_field` 是 `resistivity_log10`、單位 `log10(Ω·m)`；選第 1、2、4 欄時 `value_field` 是 `qcv`、單位 `%`。**一份 JSON 只包含一種數值欄位，檔名由使用者決定；讀檔的人從 `value_field` 與 `units` 就能明確知道欄位及單位。**規則格點時座標轉換公式見第 04 節；完整四欄 MSM 要由兩份 JSON 合併。

---

---

*MSM 格式規範 · 以繁體中文說明 · 小範例的數值為自洽示意，實際檔案統計來自 `00` 資料夾的 median MSM*
