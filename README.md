# ECO-SWARM
### Interactive Emergent Behavior Simulator
（群體湧現行為互動模擬器）

ECO-SWARM is an interactive web-based simulation that demonstrates how **complex collective behavior can emerge from simple individual rules**. Hundreds (or thousands) of simple agents follow only a few basic rules, yet the overall system exhibits rich, dynamic, and often surprising patterns.

ECO-SWARM 是一個互動式群體模擬系統，用來展示：
即使每個個體只遵循極其簡單的行為規則，整體群體仍然可以展現出**複雜、多變、自我調節的行為**。

單一 `index.html`，無外部依賴，直接用瀏覽器開啟即可。

---

## 🐟 Fish Archetypes / 魚種
- 五種小魚（Navigator、Scout、Anchor、Trickster、Protector），各自擁有不同的速度、視野、混沌度等偏好。
- 透過「Fish Mix」滑桿可以調整各魚種的生成比例（數值會自動正規化顯示百分比），旁邊顯示各魚種「被吃數／生成數」，可用來比較不同策略在掠食壓力下的存活率。
- **Navigator（blue）**：穩定、略快，高分離與高對齊，視野寬、慣性高、混沌低，擅長保持隊形。
- **Scout（yellow）**：最快之一，分離與對齊較低但視野極廣，慣性低、混沌高，常突破隊形探索。
- **Anchor（green）**：速度較慢，分離和凝聚都強、慣性最高、混沌很低，是群體的穩定核心。
- **Trickster（purple）**：最高速度與混沌，分離/對齊/凝聚都低，行為詭譎、最容易脫隊。
- **Protector（red）**：平衡型，分離與凝聚偏高、視野廣、混沌低中等，傾向在群邊維持距離。

帶金色光暈的是 Leader（約 5%），其他魚會被附近的 Leader 牽引。魚閃白光代表正處於恐慌狀態。

---

## 🖱️ Controls / 操作方式

畫面下方的工具列可切換滑鼠／觸控的作用：

| Tool | Key | Effect |
|------|-----|--------|
| 衝擊波 Shockwave | `1` | 點擊產生向外擴散的衝擊波，波前經過時推開魚群 |
| 恐慌源 Panic | `2` | 按住持續驅散，可拖曳 |
| 誘餌 Lure | `3` | 暫時吸引點，逐漸消失 |
| 飼料 Food | `4` | 點擊或按住撒飼料，飼料緩慢下沉，魚會覓食 |
| 岩石 Rock | `5` | 放置障礙物；點擊既有岩石可移除 |
| 鯊魚 Shark | `6` | 放置掠食者；點擊既有鯊魚可移除 |

不管目前選哪個工具都可用的捷徑：

| Action | Effect |
|------|------|
| **Right Click & Hold** 右鍵按住 | Panic Source 恐慌源 |
| **Shift + Click** | Temporary Attraction 誘餌 |
| `Space` | 暫停／繼續（暫停時 `.` 單步） |
| `R` / `C` / `H` / `D` / `T` | 重生／清除物件／隱藏面板／Debug／拖尾 |

Debug 模式會顯示空間網格、掠食者的追獵目標，以及焦點魚的感知半徑、視野扇形、分離半徑與鄰居連線；在 Debug 模式下點擊魚可切換焦點。

---

## 🎛️ Presets / 行為預設

| Preset | 特徵 |
|------|------|
| Default | 原始參數 |
| Highway 高速魚群 | 高對齊、低混沌，極化度可接近 1，形成長條狀的同向魚群 |
| Bait Ball 餌球 | 高凝聚、低對齊，多數個體逐漸聚成一團 |
| Mega School 千魚大群 | 1200 隻、小感知半徑，大規模同向移動 |
| Chaos 混沌 | 高分離、高混沌，幾乎不成群 |
| Reef Life 掠食生態 | 隨機岩礁 + 3 隻鯊魚，開啟恐慌傳染 |

所有設定都會寫進網址的 `#` 參數，按 **Share** 可複製帶設定的連結。

---

## 📈 Emergence Metrics / 湧現指標

- **Polarization 極化度**：所有個體單位速度向量平均的長度，0 = 方向完全隨機，1 = 全體同向。
- **Schools 群數**：距離 50px 內互相串連的個體視為同一群（連通元件，union-find），計算 ≥ 4 隻的群數。
- **Largest 最大群**：最大一群占全部個體的比例。個體密度很高時（小螢幕、上千隻魚）會趨近 100%。

---

## ⚙️ Parameter Reference

| Parameter | 中文名稱 | Description (EN) | 說明（中文） |
|------|------|------|------|
| **Fish Count** | 個體數量 | Total number of agents (up to 3000) | 個體總數，越多越複雜 |
| **Separation Weight** | 分離強度 | Strength of avoiding nearby agents | 避免擁擠的力度（全方位，不受視野限制） |
| **Alignment Weight** | 對齊強度 | Strength of matching neighbors' direction | 與他人方向保持一致 |
| **Cohesion Weight** | 群聚強度 | Attraction to group center | 向群體中心靠攏 |
| **Group Affinity** | 群體親和力 | Desire to stay close to others | 偏好群居的程度（乘在凝聚力上） |
| **Max Speed** | 最大速度 | Maximum agent velocity | 個體的最高速度 |
| **Inertia** | 慣性 / 平滑度 | Resistance to direction change | 數值越大越平滑 |
| **Perception Radius** | 感知半徑 | Range to detect neighbors | 可以感知的距離 |
| **Field of View** | 視角範圍 | Vision angle of agent | 視野角度，影響方向性 |
| **Chaos / Randomness** | 混沌度 | Degree of randomness | 平滑的側向漫遊＋少量隨機擾動 |
| **Leader Influence** | 領導力 | Influence of leader agents | 跟隨領導者程度 |
| **Panic Contagion** | 恐慌傳染 | Chance that alarm spreads to neighbours | 看見恐慌鄰居時被傳染的機率，會形成一波波驚擾 |
| **Disturbance Strength** | 擾動強度 | Strength of shockwave / panic / lure | 衝擊波、恐慌源、誘餌的力度 |
| **Sharks** | 掠食者數量 | Number of predators | 鯊魚會追獵並吃掉視野內最近的魚，飽食後減速一段時間 |
| **Shark Speed** | 掠食者速度 | Predator speed relative to Max Speed | 相對於最大速度的倍數 |
| **Flee Strength** | 逃避強度 | How strongly fish flee predators | 魚躲避鯊魚的力度 |

---

## 🛠️ Implementation Notes / 實作說明

- 個體狀態以 typed array（structure of arrays）儲存，鄰居搜尋使用環繞式均勻網格（spatial hash），每步成本約為 O(n·k)，而非 O(n²)。
- 固定 60 Hz 時間步長，模擬速度不受螢幕更新率影響；可切換 0.5×–3×。
- 所有個體以同步方式更新（先算完全部新速度再一起套用），結果與處理順序無關。
- 鄰居距離考慮畫面邊緣環繞，群體跨越邊界時不會被切斷。
- 依 `devicePixelRatio` 繪製，Retina 螢幕不會模糊；支援觸控。
