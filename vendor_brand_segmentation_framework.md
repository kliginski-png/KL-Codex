# Paid Search & Shopping Vendor Brand Segmentation Framework (Pet)

## 1) Strategic Design Principle (Account Architecture)

### Default Structure = **Consolidate at MC2 Level**
- **Shopping campaigns = discovery** → broad inventory, consolidated signals, stable learning.
- **Search campaigns = efficient demand capture** → intent-led coverage with disciplined breakouts.
- **Primary segmentation layer:**
  - Flea & Tick
  - Health & Wellness
  - OTC
  - Prescription Food & Treats

### Why this is the baseline
- Most brands are **long tail (≤2% each; many <1%)** with volatile CPGA.
- Fragmenting these brands would dilute data and reduce bidding stability.
- MC2 is the right middle layer: enough thematic control without over-segmentation.

---

## 2) Brand Breakout Rules (Data-Driven)

### A) Volume-Based Breakout Trigger
Break out a brand when it has enough scale to materially influence account outcomes.

- **Primary breakout threshold:** **≥5% of total Gross Ads**
  - Supported by current top-volume brands (DSA 11%, Nutramax 8%, Royal Canin Vet 7%, Virbac 5%, Seresto 5%).
- **Secondary candidate range:** **3–4% of total Gross Ads**
  - Break out only if efficiency meaningfully diverges (see CPGA rule below).
- **Default keep consolidated:** **<3%**
  - Remain within MC2 unless persistent efficiency outlier.

### B) Efficiency-Based Breakout Trigger (CPGA)
Break out when a brand is consistently meaningfully better/worse than its MC2 benchmark.

- **Efficiency divergence threshold:**
  - **CPGA ≥20% better** than MC2 average → isolate to scale efficiently.
  - **CPGA ≥20% worse** than MC2 average → isolate to control spend/bidding.
- **Minimum reliability condition:** apply only when brand has at least **~3% volume** (or clear sustained trend).

### C) Practical Implication from Current Data
- **Likely standalone now (volume-qualified):**
  - DSA (All Brand)
  - Nutramax
  - Royal Canin Veterinary Diet
  - Virbac
  - Seresto
- **Conditional breakout pool (3–4% tier):**
  - Embark
  - PetLab Co.
  - Hill’s Prescription Diet components (combined scale high; evaluate by sub-brand where threshold is met)
  - Purina Pro Plan Veterinary Diets components

---

## 3) Decision Tree (Text-Based)

**Start: Evaluate brand performance inside MC2**

1. **Does brand contribute ≥5% of total Gross Ads?**
   - **Yes** → **Create standalone brand segment** (Shopping + Search treatment rules).
   - **No** → go to Step 2.

2. **Does brand contribute 3–4% of total Gross Ads?**
   - **No (<3%)** → **Keep consolidated in MC2** (default).
   - **Yes** → go to Step 3.

3. **Is brand CPGA ≥20% better or ≥20% worse vs MC2 average?**
   - **Yes** → **Break out brand** (for scaling or containment).
   - **No** → **Keep consolidated in MC2**.

4. **For all consolidated brands (<3% or no efficiency divergence):**
   - Keep within MC2 pooled campaigns.
   - Re-evaluate monthly or when share rises above 3%.

---

## 4) Implementation by Campaign Type

### Shopping (Discovery)
- Keep broad MC2 consolidation as default.
- Break out only volume/efficiency-qualified brands to avoid signal dilution.

### Search (Demand Capture)
- Preserve intent structure first; overlay brand breakouts only when thresholds are met.
- Use breakouts to tighten bidding and query control on high-impact brands.

---

## 5) Connection to Growth Goals

### +5% Conversion Lift
- Concentrates optimization on high-impact brands where bid/control changes can move total outcomes.
- Avoids over-fragmentation that weakens learning on long-tail inventory.

### More Stable Bidding
- Consolidation at MC2 pools data for steadier auction-time bidding.
- Only high-signal brands are split, reducing noise from low-volume entities.

### Balance Brand vs Non-Brand Growth
- Standalone treatment for major brands protects brand efficiency and scale.
- Consolidated MC2 structure preserves non-brand discovery and category expansion.

---

## 6) Executive Rationale (Short)
- **Why consolidation is default:** long-tail brand distribution and inconsistent CPGA make heavy segmentation inefficient.
- **Why top brands are segmented:** brands at 5%+ share (and 3–4% with clear CPGA divergence) are large enough to change account performance.
- **Why MC2 is the right middle layer:** aligns to business priorities, supports intent-driven optimization, and prevents unnecessary campaign sprawl.
