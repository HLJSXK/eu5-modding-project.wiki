# Standard of Living (SOL) — Master Data & Changelog

Welcome to the detailed data repository for the SOL mod. This document compiles all code-level changes, providing an exact reference for hardcore players.

---

## I. Standard of Living (SOL) Calculation Logic

The system calculates a `gdp_per_capita_scale` multiplier across three layers, which is applied to the final demand of all goods. The final demand multiplier is capped at a minimum of 0.

### 1. Income-Driven Demand (Non-linear)
Calculates SOL pressure based on the actual "per capita income pool" of an estate, using a non-linear compression to prevent extreme values.
* **Income Pool Calculation**: Un-taxed profit of the estate + wealth lost to the populace due to lack of local control.
* **Estate Sensitivities (Linear Pressure)**:
    * **Nobles**: `GDP per capita × 0.05 - 0.3` (Low elasticity, high threshold)
    * **Clergy & Burghers**: `GDP per capita × 0.15 - 0.2`
    * **Commoners & Tribesmen**: `GDP per capita × 1.5 - 0.1` (Highly sensitive; even minor income boosts demand)
* **Non-linear Compression**: `Pressure / (1 + Pressure × 0.45)` ensures that extremely wealthy locations do not generate astronomical demand.

### 2. Savings Pressure Release Mechanism
Forces estates to spend money. Target savings are anchored to national tax and trade income.
* **Noble Target**: `200 + (National Monthly Income × 8)`
* **Clergy & Burgher Target**: `100 + (National Monthly Income × 3)`
* **Commoner Target**: `National Monthly Income × 2`
* **Tribesmen Target**: `National Monthly Income × 1`
* **Pressure Calculation**: `(Current Savings / Target Savings - 1) × 0.5`. The more savings exceed the target, the higher the demand multiplier (e.g., Noble pressure caps at 3.0, meaning +300% demand).

### 3. Institution Bonus
* For each institution embraced, the base goods demand of the entire population increases linearly by **5%** (`Institutions × 0.05`).

---

## II. Anti-Snowballing Mechanics

### 1. Macroeconomics & Buildings
* **Global Tax Efficiency**: All nations start with **-15%**.
* **AI Difficulty Bonus Nerfs**: Hard AI tax bonus reduced from +5% to **+2.5%**; Very Hard AI reduced from +20% to **+10%**. Player Easy reduced from +5% to **+2.5%**; Very Easy from +25% to **+12.5%**.
* **RGO Size**: Base max RGO size halved from 2 to **1**. RGO size bonus from total population nerfed from 0.025 to **0.020**.
* **Control Penalty**: Building in low-control areas increases construction cost by up to **50%**.
* **Age Penalties**:
    * Age 2 (Renaissance): Building Cost +20%, Food Consumption +10%
    * Age 3 (Discovery): Building Cost +40%, Food Consumption +20%
    * Age 4 (Reformation): Building Cost +60%, Food Consumption +30%
    * Age 5 (Absolutism): Building Cost +80%, Food Consumption +40%
    * Age 6 (Revolution): Building Cost +100%, Food Consumption +50%

### 2. Harsh Food & Environment
* **Double Winter Penalties**:
    * Mild Winter: Monthly food modifier from -0.25 to **-0.50**
    * Normal Winter: Monthly food modifier from -0.50 to **-1.00**
* **Levy Penalty**: When levies are raised, monthly food modifier is **-0.30** (was -0.20), and RGO output is **-0.30** (was -0.20).
* **Little Ice Age Balance**: To prevent overlapping mechanics from being too punishing, Little Ice Age modifiers are slightly weakened. E.g., `great_frost` wheat penalty changed from -100% to -50%.

### 3. Hardcoded Price Increases
* **Road Costs**: Dirt Road **20g** (was 10), Paved Road **50g** (was 25), Modern Road **150g** (was 50), Railroad **500g** (was 100).
* **Action Caps**: Embracing Institution capped at **3000g**, Move Capital capped at **2500g**.
* **Recruitment**: Explorer **250g** (was 1000). Generals, Admirals, Advisors, and Artists now cost **25g** to recruit (were free).

### 4. Diplomacy, Culture & Colonization
* **Diplomatic Spending**: Cost per diplomatic capacity increases as you use more capacity. Formula: `Used Capacity × 0.005 - 0.05`.
* **Cultural Tradition Dividend**: Higher cultural tradition reduces the cost of decreasing stability. Formula: `Decrease by 0.05 - 0.05 / (Cultural Tradition + 1)`.
* **AI Colonization**: AI requires a tax base of **500** to colonize (Historical colonizers are exempt). Does not apply to players.

---

## III. Harsher Wars System

### 1. War Exhaustion (WE) Generation & Locking
* **Faster Generation**: Capital occupied yields **+0.3** WE/month (was 0.1); Fully occupied yields **+2.0** WE/month (was 0.5).
* **Cabinet Lock**: **The "Reduce War Exhaustion" cabinet action is completely disabled while at war.** It can only be used during peacetime.

### 2. War Exhaustion Debuffs (Per WE Level)
Alongside vanilla morale penalties, each level of WE adds these severe debuffs:
* Levy Size: **-5%**
* Fort Defense: **-5%** (100% WE means -100% defense, leading to instant sieges)
* Monthly Population Growth: **-0.03%**
* Monthly Control: **-0.01%**
* Stability Decay: **+0.01%**
* Monthly Legitimacy: **-1%**

### 3. Devastating Siege/Occupation Penalties
* **Under Siege (`under_siege`)**: Hostile food multiplier **-100%** (Total starvation); Monthly Prosperity **-0.05**; Monthly Development **-0.20**; **All construction is paused**.
* **Occupied (`is_occupied`)**: Construction Speed **-75%**; Hostile food **-50%**; Monthly Development **-0.25**.
* **Horde Raiding**: Provinces recently raided/razed suffer **-25%** RGO efficiency and **-30%** food. Looted provinces suffer a **-0.5%** population penalty.