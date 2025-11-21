# ECO-SWARM  
### Interactive Emergent Behavior Simulator
（群體湧現行為互動模擬器）

ECO-SWARM is an interactive web-based simulation that demonstrates how **complex collective behavior can emerge from simple individual rules**. Hundreds (or thousands) of simple agents follow only a few basic rules, yet the overall system exhibits rich, dynamic, and often surprising patterns.

ECO-SWARM 是一個互動式群體模擬系統，用來展示：  
即使每個個體只遵循極其簡單的行為規則，整體群體仍然可以展現出**複雜、多變、自我調節的行為**。

---

## 🐟 Fish Archetypes / 魚種
- 五種小魚（Navigator、Scout、Anchor、Trickster、Protector），各自擁有不同的速度、視野、混沌度等偏好。
- 透過「Fish Mix」滑桿可以調整各魚種的生成比例（數值會自動正規化顯示百分比）。
- **Navigator（blue）**：穩定、略快，高分離與高對齊，視野寬、慣性高、混沌低，擅長保持隊形。
- **Scout（yellow）**：最快之一，分離與對齊較低但視野極廣，慣性低、混沌高，常突破隊形探索。
- **Anchor（green）**：速度較慢，分離和凝聚都強、慣性最高、混沌很低，是群體的穩定核心。
- **Trickster（purple）**：最高速度與混沌，分離/對齊/凝聚都低，行為詭譎、最容易脫隊。
- **Protector（red）**：平衡型，分離與凝聚偏高、視野廣、混沌低中等，傾向在群邊維持距離。

---

## 🖱️ Controls / 操作方式

| Action | Effect |
|------|------|
| **Left Click** | Disturbance (Instant shockwave) |
| **Right Click & Hold** | Panic Source (Continuous repulsion) |
| **Shift + Click** | Temporary Attraction Point |

- **左鍵點擊** → 瞬間擾動（衝擊波）
- **右鍵按住** → 恐慌源（持續驅散）
- **Shift + 點擊** → 暫時吸引點（聚集）

---

## ⚙️ Parameter Reference

| Parameter | 中文名稱 | Description (EN) | 說明（中文） |
|------|------|------|------|
| **Agent Count** | 個體數量 | Total number of agents | 個體總數，越多越複雜 |
| **Separation Weight** | 分離強度 | Strength of avoiding nearby agents | 避免擁擠的力度 |
| **Alignment Weight** | 對齊強度 | Strength of matching neighbors' direction | 與他人方向保持一致 |
| **Cohesion Weight** | 群聚強度 | Attraction to group center | 向群體中心靠攏 |
| **Group Affinity** | 群體親和力 | Desire to stay close to others | 偏好群居的程度 |
| **Max Speed** | 最大速度 | Maximum agent velocity | 個體的最高速度 |
| **Inertia** | 慣性 / 平滑度 | Resistance to direction change | 數值越大越平滑 |
| **Perception Radius** | 感知半徑 | Range to detect neighbors | 可以感知的距離 |
| **Field of View** | 視角範圍 | Vision angle of agent | 視野角度，影響方向性 |
| **Chaos / Randomness** | 混沌度 | Degree of randomness | 加入隨機行為 |
| **Leader Influence** | 領導力 | Influence of leader agents | 跟隨領導者程度 |
| **Disturbance Strength** | 擾動強度 | Strength of shockwave | 擾動的衝擊力 |
