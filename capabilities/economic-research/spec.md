# Spec — Hawaiʻi Coffee 51% Labeling Mandate (HRS §486-120.6)

**Economic rule.** Information asymmetry and adverse selection ("market for lemons") under the 10% blend floor allow low-cost foreign beans to free-ride on Hawaiʻi's geographic brand; raising the minimum to 51% interacts with inelastic short-run supply (multi-year tree maturation and Coffee Leaf Rust) and price-elastic consumer demand in the tourist-blend segment, driving cost pass-through, brand exit, and market segmentation across grower tiers.

**Source.** brief.md (engagement: hawaii-coffee-51-percent-labeling, committed 2026-11-29).

## 1. Data sources

| ID | Publisher | Series or document | Years | Unit and basis | Supports which claim | Verified against original (date) |
|---|---|---|---|---|---|---|
| D1 | USDA NASS | Noncitrus Fruits and Nuts Summary (May 2023, May 2024, May 2025, May 2026 editions) | 2021–2022 through 2025–2026 | Bearing acreage (acres); utilized production (1,000 lbs, cherry, parchment, and green bases); average grower price ($/lb, nominal, marketing year) | Multi-year contraction in bearing acreage (7,400 acres in 2023–24 to 6,500 in 2025–26) and utilized output against high grower prices | Pending direct PDF pull (May 2026 summary confirmed) |
| D2 | USDA NASS | Coffee (Annual Forecast, ISSN 2471-6812, released Jan 23, 2026) | 2023–2024 through 2025–2026 | Parchment and green equivalent production (1,000 lbs) and $/lb (nominal); harvested-not-sold (1,000 lbs, cherry basis) | Green-basis grower price benchmarks ($19.50–$25.40/lb green equivalent) vs. global commodity Arabica to model blender input-cost shock | 2026-12-06 (cafean26.pdf) |
| D3 | Hawaiʻi Dept. of Agriculture (HDOA), Quality Assurance Division | Act 222 Coffee Labeling Economic Impact Report (Jan 17, 2024) | 2012–2023 (with scenario projections) | Farm counts, Kona vs. statewide acreage share (52% of farms, 38% of acreage), hedonic price premiums, and surplus redistribution across 10%, 51%, and 100% scenarios | Baseline market structure, grower tier split, and primary counterargument benchmark | 2026-12-06 (FINAL-2024-1-17-HDOA-Coffee-Labeling-Report-FINAL.pdf) |
| D4 | Hawaiʻi Dept. of Agriculture & Biosecurity (HDOA/DAB) | CBB/CLR Pesticide Subsidy Program Guidelines (Sept 2026) | FY 2024–2025 and FY 2025–2026 | Nominal USD ($600/acre/year per pest, 75% cost share, capped at 10 acres / $12,000 per farmer) | Existing state fiscal precedent and per-acre cost benchmark for evaluating targeted CLR/replanting support | 2026-12-06 (CBB-CLR-Subsidy.pdf) |
| D5 | World Bank / ICE Futures | Commodity Markets Outlook ("Pink Sheet") — Coffee, Arabica | 2021–2026 | Nominal USD/kg (converted to $/lb, green basis, annual/monthly) | Baseline input cost of non-Hawaiʻi Arabica beans used in 10% vs. 51% blends; anchors the "no global price shock" assumption | Pending direct pull |
| D6 | Hawaiʻi DBEDT | Monthly Visitor Statistics (Research & Economic Analysis Division) | 2021–2026 | Visitor arrivals (headcount, calendar year) and per-person daily spending (nominal USD) | Anchors the "stable visitor arrival volume" assumption for tourist-oriented blend demand | Pending direct pull |

### 1.1 Legal and policy sources

- **HRS §486-120.6 (Hawaiʻi-Grown Coffee Labeling):** Core statute governing geographic origin claims on roasted, instant, and ready-to-drink coffee sold in Hawaiʻi. Requires two-line identity statements listing exact weight percentages by origin and two-year lot-level sourcing records. Notably, it does not apply to roasted or green coffee exported outside Hawaiʻi.
- **Act 211, SLH 2023 (effective July 1, 2024):** Expanded HRS §486-120.6 to cover ready-to-drink (RTD) beverages and complimentary single-brew pouches in transient accommodations (hotels, resorts, B&Bs), required full 100% regional origin disclosure on blends, and restricted "ALL HAWAIIAN" to coffee 100% grown and processed (including decaffeination) in Hawaiʻi.
- **Act 198, SLH 2024 (signed July 3, 2024; compliance deadline July 1, 2027):** Amended HRS §486-120.6 to raise the minimum Hawaiʻi-grown content for origin-labeled coffee blends from 10% to 51% by weight, effective July 1, 2027.
- **HDOA Measurement Standards Branch, General Guidelines for Labeling Roasted Hawaii-Grown Coffee (Aug 2024):** Establishes enforcement mechanics, typography/placement rules, and compliant vs. non-compliant identity statements. Note: HDOA Chair Sharon Hurd publicly noted that the 2024 law did not fund additional inspection staff, creating an enforcement capacity constraint.

### 1.2 Counterarguments and opposing evidence

- **HDOA Act 222 Economic Impact Report (2024) [D3]:** Finds via hedonic pricing that moving from 10% to 51% shifts economic surplus ("rents") from downstream blenders/roasters to growers and consumers, and predicts a rightward shift in inelastic demand as perceived quality rises. *How the paper engages:* Acknowledge the surplus-transfer mechanism for established/high-demand growers, but challenge the report's assumption that inelastic short-run supply and price-sensitive tourist-blend buyers will absorb a 5x local-bean cost jump without brand exit.
- **Corker v. Costco Wholesale Corp. (W.D. Wash., 2019–2023):** Lanham Act false-designation-of-origin class action brought by Kona farmers against ~20+ roasters and retailers (resulting in >$122 million in total settlements and injunctive label changes). *How the paper engages:* Use this as direct legal evidence of severe information asymmetry and brand free-riding under the 10% regime (validating the problem Act 198 targets), while arguing that raising the floor to 51% without supply-side transition support creates collateral damage for blend-dependent farms.
- **Kona Coffee Farmers Association (KCFA) & 100% Grower Advocates:** Argue that 10% blends depress farmgate prices and that farmers supplying blends can pivot to 51%/100% roasters or direct-to-consumer (DTC) channels. *How the paper engages:* Test this directly in §2.2 by modeling the switching friction (processing, marketing, and capital costs) faced by smaller, non-Kona or lower-tier farms.

### 1.3 Known data gaps

- **Channel-level farm sales split:** Public USDA NASS data reports statewide aggregate production and average price, not the share of Hawaiʻi green coffee sold into 10% tourist blends vs. 100% single-origin or DTC channels. *Handling:* Use HDOA Act 222 regional farm/acreage ratios and sensitivity bounds (e.g., 20%–50% blend-channel reliance) rather than a point estimate.
- **Retail scanner data & brand-level cost structures:** No public dataset tracks retail unit sales or profit margins of 10% Kona/Hawaiʻi blends at ABC Stores, Costco, or supermarkets. *Handling:* Construct a transparent unit-cost build-up model using USDA NASS green-equivalent prices and World Bank Arabica benchmarks [D5] to estimate required retail price increases.
- **Out-of-state export leakage:** Because HRS §486-120.6 does not govern coffee sold outside Hawaiʻi, mainland-marketed 10% blends are excluded from state compliance data. *Handling:* Explicitly scope the model to in-state retail/hospitality sales and note mainland export substitution as a strategic exit valve for large blenders.

## 2. Planned model and analysis

### 2.1 Current implications

- **Supply contraction trend:** Compute 5-year percentage changes in bearing acreage, utilized production (cherry and green equivalents), and nominal grower price per pound from D1 and D2 (2021–22 through 2025–26) to establish physical supply inelasticity ahead of 2027.
- **Input-cost gap:** Calculate the per-pound green-bean cost differential between Hawaiʻi-grown green coffee ($19.50–$25.40/lb in D2) and global Arabica (D5) to quantify the current cost advantage enjoyed by 10% blenders.
- **Grower-tier revenue split:** Map the structural divide between Kona/established 100% growers and smaller/non-Kona farms supplying commercial blends using D3.

### 2.2 Future outcomes under stated conditions

- **Unit-cost pass-through model:** Project the green-bean cost per 12 oz (or 1 lb) retail bag under 10% vs. 51% Hawaiʻi-grown content using D2 and D5, assuming constant roasting/packaging/distribution overhead.
- **Demand & exit scenarios:** Apply a range of price elasticities of demand ($\varepsilon_d \in [-0.8, -2.0]$) for tourist/mass-market blends (grounded in standard specialty vs. commercial coffee literature) to estimate volume loss and the retail price threshold at which tourist-oriented brands exit the Hawaiʻi-labeled segment (either dropping geographic claims or shifting to mainland-only distribution).

**Assumptions & sources:**

- On-schedule July 1, 2027 enforcement (Act 198, SLH 2024).
- Persistent short-run supply inelasticity due to CLR and tree maturation (D1, D4).
- Stable global Arabica prices and Hawaiʻi visitor arrivals near 2024–2026 trends (D5, D6).

### 2.3 Policy or strategy to examine

Compare three policy options against four criteria: (1) Brand integrity / information symmetry, (2) Farmgate revenue stability across grower tiers, (3) Consumer entry-level access, and (4) State fiscal cost:

- **Option A (Baseline):** Standalone 51% mandate on July 1, 2027 (current law under Act 198).
- **Option B (Phased rollout):** Delay/phase-in (e.g., 25% in 2027, 51% in 2030, echoing the Act 222 report's 3-year phase-in concept).
- **Option C (Recommended — Paired Mandate + Targeted Support):** Retain the July 1, 2027 51% mandate, paired with expanded HDOA CLR-resistant replanting grants (modeled on D4's $600/acre structure) and transition assistance (cooperative milling/DTC marketing grants) for smaller blend-supplying farms. Defend Option C against fiscal-burden and market-distortion critiques by comparing its bounded cost against the economic cost of permanent acreage loss.

### 2.4 Inputs that move the result most

- **Price elasticity of demand ($\varepsilon_d$) for tourist-oriented blends:** Determines whether blenders can pass through the 5x local-bean cost increase or must exit. *Test:* Run a 3-case sensitivity table (inelastic $-0.8$, unit-elastic $-1.2$, elastic $-2.0$).
- **Hawaiʻi-to-global green coffee price spread:** Determines the magnitude of the per-bag cost shock. *Test:* Test historical low, 2025–26 baseline (D2), and +20% tight-supply price spikes.
- **Channel-switching rate for blend-supplying farms:** Determines whether displaced growers lose revenue or get absorbed by 51%/100% buyers. *Test:* Model 25%, 50%, and 75% volume reabsorption rates.

## 3. Planned figures

### Figure 1

- **Question it answers:** Is Hawaiʻi's physical coffee supply expanding to meet the 5x local-bean requirement of the 2027 mandate, or is it structurally constrained?
- **Series used (IDs from §1):** D1 (bearing acreage, utilized production) and D2 (average grower price per pound, green/cherry equivalent) for 2021–2022 through 2025–2026.
- **Chart type, axes, units:** Dual-axis combo chart. X-axis: Marketing seasons (2021–22 to 2025–26). Left Y-axis (bars/area): Utilized production (million lbs, cherry basis) and bearing acreage (acres). Right Y-axis (line): Average grower price ($/lb, nominal).
- **Which sentence in the paper it supports:** "Despite sustained record grower prices, Hawaiʻi's bearing acreage and utilized output have contracted steadily since 2021, confirming an inelastic short-run supply curve heading into the July 2027 deadline."

## 4. Success criteria

| ID | Criterion | How I will check it |
|---|---|---|
| SC1 | Basis consistency | Verify that every production and price comparison explicitly states cherry, parchment, or green basis and never mixes bases in a single calculation. |
| SC2 | Sourced assumptions | Audit §2.2 to confirm zero unsourced numbers; every cost, price, and policy parameter traces to D1–D6 or cited literature. |
| SC3 | Steel-manned counterargument | Confirm the paper directly engages with the HDOA Act 222 surplus-transfer findings and Corker v. Costco rather than dismissing the 51% mandate as purely harmful. |
| SC4 | Actionable policy defense | Verify Option C includes a concrete fiscal-cost order-of-magnitude estimate anchored to HDOA's existing CBB/CLR subsidy cap ($600/acre). |
| SC5 | Clear falsifiability | Confirm the conclusion states the exact observable 2027–2028 market metrics that would prove the hypothesis wrong. |

## 5. Hypothesis test

**Hypothesis:** Enforcing the 51% Hawaiʻi-grown minimum on July 1, 2027 will push tourist-oriented brands and mass-market blenders out of the Hawaiʻi-labeled market because scaling local bean content 5x raises input costs beyond sustainable retail price points; while reduced brand dilution may maintain high prices for established 100% growers, those exits will eliminate an entry-level consumer tier and cut off demand for smaller farms supplying lower-demand blends.

**Confirms hypothesis:**

- Modeled retail cost of a 51% blend rises by greater than 40–60% over 10% blends, pushing shelf prices above the mass-market tourist threshold (e.g., >$18–$22 per 12 oz bag) and triggering projected brand exit/reformulation of greater than 30% of current 10% blend SKUs.
- Statewide utilized production remains flat or declining (less than 5% growth) while unabsorbed blend-tier farm volume leads to a greater than 10% revenue drop for non-Kona/blend-dependent growers.

**Contradicts hypothesis:**

- Commercial blend brands successfully pass through the input cost increase and retain greater than 75% of their Hawaiʻi-labeled SKU volume at 51% content, or
- Displaced blend-supplying growers reallocate greater than 80% of their harvest to remaining 51%/100% roasters or DTC channels with less than 5% loss in farm revenue.

## 6. Outputs

- `spec.md` — This completed research specification.
- `data/hawaii_coffee_nass_2021_2026.csv` — Cleaned USDA NASS series (bearing acreage, utilized production, grower price) for Figure 1.
- `figures/fig1_supply_constraints.png` — Dual-axis chart of Hawaiʻi coffee acreage, output, and price (2021–2026).
- `paper.md` — Final economic research paper structured around the brief and spec.
