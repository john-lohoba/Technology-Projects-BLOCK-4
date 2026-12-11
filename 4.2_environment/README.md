
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
(a) AWS is very efficient at facility level, with a PUE of 1.14 and a WUE of 0.12 L/kWh in 2025, but Amazon’s absolute emissions rose 16% to about 80.9 MtCO₂e as AI-driven build-out accelerated, and trade-press coverage of the report notes that AWS absolute energy use is not disclosed.

(b) YouTube is dominated by video delivery and upload processing, yet Google reports energy, emissions and water only at company level. The latest dedicated academic estimate (about 10 MtCO₂e in 2016) predates today’s scale.

---

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
• Emissions (Amazon-wide, not AWS-only): 80.85 MtCO₂e in 2025, up 16%, the largest single-year rise since tracking began. Emissions from purchased electricity rose 34%. The supply chain is about 76% of the total and grew 20%. For reference, 2024 was 68.25 MtCO₂e, with Scope 2 and 3 calculated using the market-based method.

• Clean power: 100% of electricity consumed in 25 AWS regions was matched with renewable energy in 2025 [6]. This is annual contractual matching, not hourly.

### 2.2 LB vs MB in practice (2–4 sentences)
The location-based method (LB) multiplies energy use by the average emissions intensity of the grid where the electricity is consumed. The market-based method (MB) then adjusts this using contractual instruments such as energy attribute certificates and PPAs . In simple form: LB emissions = Σ (kWh × grid gCO₂/kWh at that place and time), whereas MB replaces the grid factor with a supplier-specific or certificate-adjusted one. LB is the right view for engineering choices because the physical grid is what responds to when and where a workload runs; MB can look close to zero while the local grid is still fossil-heavy. AWS’s Customer Carbon Footprint Tool (CCFT) added LB alongside MB in June 2025, displays MB by default, and treats the gap between the two as “emissions savings”. The CCFT was slated to be replaced by the AWS Sustainability console, which also covers both methods.


### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)

The IEA projects data-centre electricity use roughly doubling from 485 TWh in 2025 to about 950 TWh in 2030, and reports that coal and gas supply about 60% of the physical electricity meeting data-centre demand, with sector emissions on track to rise 70% by 2030. This creates a siting trade-off: regions with dense interconnection and low latency to users are often grid-constrained or fossil-heavy, while cleaner regions may add latency; the IEA suggests locating new capacity where grid power is available and operating servers more flexibly. On water, a low annual WUE such as AWS’s depends on the cooling mix: evaporative cooling saves electricity but consumes water, while air or refrigerant cooling reverses that trade, and Google explicitly describes choosing water cooling in some regions because grids are not yet clean. The figures I found for AWS are annual averages, which can hide hot-day water spikes in stressed basins. Metrics also differ between operators (AWS uses withdrawal per kWh; Google reports consumption and replenishment), making comparison hard.

---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)

YouTube publishes no standalone energy, carbon or water figures; its parent reports for the whole company:
• Electricity demand rose 37% in 2025, the largest increase in Google’s history; data-centre electricity reached about 42 TWh.
• Operational emissions (Scope 1 plus Scope 2 market-based) fell 2%, and electricity-related emissions fell 3%, while supply-chain emissions grew 25%.

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
YouTube’s workloads split into user-facing playback and search, which must run in real time, and flexible work such as transcoding uploads, re-encoding, analytics and model training. Google has already shown that carbon-aware scheduling works: since 2020 it delays non-urgent tasks, including YouTube video processing, to hours with more low-carbon power, and since 2021 it also shifts media processing between data centres based on regional hourly carbon-free-energy availability. The underlying system sets hourly capacity limits that push flexible jobs later while still finishing within 24 hours. A realistic next step, which is my proposal rather than something Google has published, is to extend this to more of the long tail (re-encoding older videos into newer codecs, batch analytics, recommendation training) using a location-based hourly intensity signal, leaving playback untouched so users see no change.

### 3.3 Water awareness (3–5 sentences)
YouTube runs on Google’s first-party data centres, so Google’s water figures apply. Google’s water consumption rose 34% to 10.9 billion gallons in 2025, and about 7.7 billion gallons (roughly 78%) were replenished. Google says cooling choices balance carbon-free energy against local water, and its new Horndal, Sweden site is designed to be air-cooled. I found no YouTube-specific water data, per-site WUE or peak-day figures. Google should report water intensity per service (for example, litres per 1,000 watch-hours) plus peak-day consumption for sites in water-stressed regions.

---

## 4) Two concrete recommendations (≈150–200 words total)
- For AWS: Within the next year, publish hourly, region-level LB grid intensity and WUE (including peak-day water) alongside the annual report, and disclose absolute AWS electricity use. AWS already computes LB per region, so this is mainly a disclosure change. Add a carbon-aware option for batch and Spot workloads that uses forecast LB intensity to pick the time and region.

- For YouTube: Make time- and region-shifting the default for non-urgent processing (transcoding backlogs, re-encoding, batch analytics, training), using hourly LB intensity, and publish an annual YouTube-level energy, carbon and water estimate with its methodology. This builds on infrastructure Google already runs and replaces decade-old external estimates.

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Google, 2026 Environmental Report announcement (2026)* [Link](https://blog.google/company-news/outreach-and-initiatives/sustainability/2026-environmental-report/)  
2. *AWS Sustainability (2025 PUE, WUE, water-positive progress).* [Link](https://aws.amazon.com/sustainability/)
