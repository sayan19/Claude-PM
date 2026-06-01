# Market Discovery: Esper Airwave vs. SOTI

**Topic:** Competitive positioning of SOTI against Esper Airwave (newly launched Android firmware / OTA infrastructure)
**Prepared:** June 1, 2026
**Trigger:** Esper announced Airwave on May 22, 2026 ([BusinessWire](https://www.businesswire.com/news/home/20260522053362/en/Esper-Announces-Airwave-an-Enterprise-Grade-Managed-OTA-Solution-for-Android-OEMs-That-Have-Gone-Without))
**Template basis:** *Market Discovery & Go / No-Go Decision Template* — sections selected for a competitive-threat assessment: §1 Executive Summary, §2 Market Definition & Trends, §4 Competitive Landscape, §6 GTM & Differentiation, §8 Assumptions & Risks, §10 Go / No-Go.

> **Reading note / scope:** This is a *competitive intelligence* read on a single launch, not a full new-market entry case. I deliberately used only the template sections that answer "where does SOTI stand against this?" Sections like detailed sizing math (§2.2/2.3 revenue model), personas (§3), and the full discovery action plan (§9) are stubbed or omitted because they need internal SOTI numbers I don't have. Flagged inline where that matters.

---

## 1. Executive Summary

### 1.1 The Opportunity / The Threat

**What launched.** Esper Airwave is an **enterprise-grade, fully-managed over-the-air (OTA) firmware-update platform** that Esper sells **to Android OEMs** (device makers), not to end-enterprises. It lets an OEM offer modern, signed, staged, observable firmware/OS updates to its dedicated-device customers **without building or operating OTA infrastructure in-house**, and **without changing existing build processes**. It is **MDM-agnostic** — it works with any AOSP build regardless of which management tool the end customer runs. ([Esper Airwave](https://www.esper.io/products/esper-airwave); [BusinessWire](https://www.businesswire.com/news/home/20260522053362/en/Esper-Announces-Airwave-an-Enterprise-Grade-Managed-OTA-Solution-for-Android-OEMs-That-Have-Gone-Without))

**The strategic read (most important finding).** Airwave is **OEM-facing build/delivery infrastructure**, whereas **SOTI MobiControl is enterprise-facing device management**. These are **adjacent layers in the stack, not the same product**:

- **Airwave** = the *supply side*: how an OEM signs, packages, and delivers firmware/OS to a fleet (B2B2C: OEM → its enterprise customers).
- **SOTI** = the *demand side*: how an enterprise enrolls, locks down, monitors, and controls already-shipped devices (enterprise → device).

An enterprise could run **SOTI MobiControl to manage devices whose firmware is delivered by Airwave**. So in the strict sense, **Airwave is not a direct replacement for SOTI**. The competitive concern is **indirect but real** (see §1.2 and §4).

**Why it matters now.** Compliance is forcing the issue: **PCI DSS 4.0.1** and tightening healthcare requirements push security patches to be applied within tight windows (~30 days), and the **EU Cyber Resilience Act** (in force Dec 2024; main obligations Dec 2027) mandates a **5-year minimum security-update window** plus SBOMs for connected devices. Many dedicated-device OEMs have **no enterprise-grade OTA at all** — that gap is exactly what Airwave monetizes. ([Yahoo Finance / BusinessWire](https://finance.yahoo.com/sectors/technology/articles/esper-announces-airwave-enterprise-grade-130000829.html); [EU CRA](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act))

### 1.2 Why SOTI should care (the honest version)

Airwave does **not** take a single seat away from SOTI MobiControl on day one. But it is strategically meaningful for three reasons:

1. **It deepens Esper's moat with OEMs.** Esper already ships a custom Android OS (Esper Foundation, up to ~10 years of patch support) and per-device MDM. Adding OEM-side OTA lets Esper own the device **from silicon-up to app**, then upsell its own MDM. Every OEM that standardizes on Airwave is an OEM whose customers Esper can later steer toward Esper Manage instead of SOTI.
2. **It reframes the buying criteria.** As "longer support windows + staged rollback + per-device update observability" become **procurement requirements**, buyers will ask SOTI to match capabilities that today live partly outside SOTI's control (firmware is delivered via OEM mechanisms — Zebra LifeGuard, Samsung Knox E-FOTA — not SOTI's own pipeline).
3. **Esper is the smaller but faster-moving Android-native challenger.** PeerSpot mindshare (Feb 2026): **SOTI ~5.3%, declining from 6.9% YoY**; **Esper ~0.5%, rising from ~0.2% YoY**. Small base, but the vector is the concern. ([PeerSpot: Esper vs SOTI](https://www.peerspot.com/products/comparisons/esper_vs_soti-mobicontrol))

### 1.3 Bottom line up front

> **Airwave is an adjacency/flanking move, not a frontal assault on SOTI MobiControl.** It does not currently compete for SOTI's core EMM seats. The right SOTI response is **defensive/strategic monitoring plus a capability-gap review on firmware/OTA orchestration**, not a crash program. Recommendation in §10: **Conditional Go** on a focused initiative to close the OEM-side firmware/OTA gap (or partner for it), gated on validating OEM demand and SOTI's right-to-win.

---

## 2. Market Definition & Sizing

### 2.1 Market Definition

- **Industry / vertical:** Dedicated / purpose-built Android device operators and the OEMs who build their hardware — retail (POS, self-checkout, kiosks), QSR/restaurants, healthcare, logistics/warehousing, transportation, digital signage, EV charging.
- **Layer:** Two distinct layers are in play —
  - **(A) Enterprise device management (EMM/UEM)** — SOTI's home turf.
  - **(B) OEM firmware-build & OTA-delivery infrastructure** — Airwave's home turf; a layer SOTI does **not** currently occupy.
- **Regulatory constraints:** PCI DSS 4.0.1 patch timelines; HIPAA security expectations; **EU Cyber Resilience Act** (5-yr update window, SBOM, vulnerability reporting to ENISA from Sep 2026); Android Enterprise Recommended (AER) patch cadence (90-day patches, 3–5 yr support). ([EU CRA](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act); [Android Enterprise Recommended](https://www.android.com/intl/en_us/enterprise/recommended/requirements/))

### 2.2 Market Sizing (directional — *needs internal validation before any Go decision*)

Third-party analyst figures vary widely by definition and scope; treat as directional ranges, not board-grade numbers:

| Market | Base (year) | Forecast | CAGR | Source |
|---|---|---|---|---|
| **EMM** | $19.05B (2024) | $69.12B (2030) | ~24% | [Grand View Research](https://www.grandviewresearch.com/industry-analysis/enterprise-mobility-management-emm-market-report) |
| **EMM (alt.)** | $33.27B (2024) | $189.02B (2032) | ~24.5% | [Fortune Business Insights](https://www.fortunebusinessinsights.com/enterprise-mobility-management-market-109956) |
| **UEM** | $10.15B (2024) | $118.94B (2033) | ~31% | [Market Report Analytics](https://www.marketreportanalytics.com/reports/unified-endpoint-management-uem-market-10181) |
| **MDM** | $11.11B (2026) | $26.04B (2031) | ~18.6% | [Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/mobile-device-management-market) |
| **OTA / FOTA software** | ~$4.7B (2024) | ~$19.8–23.6B (2033) | ~17–18% | [DataIntelo](https://dataintelo.com/report/ota-update-fotasota-platform-market) / [Growth Market Reports](https://growthmarketreports.com/report/firmware-over-the-air-market) |
| **Rugged handhelds** | ~$7.3B (2025) | ~$11.8B (2034) | ~5.5% | [Market Research Future](https://www.marketresearchfuture.com/reports/rugged-handheld-devices-market-8047) |
| **Android kiosk software** | $11.25B (2024) | $26.54B (2032) | ~11.8% | [Wise Guy Reports](https://www.wiseguyreports.com/reports/android-kiosk-software-market) |

> **Caveat:** OTA/FOTA figures are heavily automotive-weighted in analyst coverage; the **enterprise-Android OEM OTA** slice Airwave targets is a narrower, less-measured sub-segment. The figure that actually sizes Airwave's opportunity (number of dedicated-Android OEMs × their device fleets × willingness to pay for managed OTA) is **not publicly available** and would need primary research.

### 2.4 Market Trends & Timing

- **Technology shift:** Native Android OTA is device-level and self-correcting but **unmanageable at fleet scale** — the gap between per-device recovery and fleet orchestration is an *infrastructure* gap, not a config gap. This is the wedge Airwave (and Memfault, etc.) exploit. ([Esper FOTA explainer](https://www.esper.io/blog/firmware-over-the-air-fota-updates-on-android))
- **Regulatory:** EU CRA + PCI DSS 4.0.1 turn "staged rollout, rollback, update observability, 5-yr support" from nice-to-haves into **buying requirements**.
- **Behavioral / economic:** Build-vs-buy is shifting decisively toward **buy** — building in-house OTA is described as "a business unto itself," diverting engineers from the OEM's core product. That tailwind benefits managed-OTA vendors broadly.
- **Timing for SOTI:** Airwave is in **preview only** (full release "later in 2026"), with **no public customer references yet**. There is a window to respond before it has lighthouse OEM logos.

---

## 4. Competitive Landscape *(core section)*

### 4.1 Direct Competitor — Esper (and Airwave specifically)

**Esper, the company**
- **Positioning:** "DevOps for Devices" — edge/dedicated-device management distinct from BYOD MDM. Founded ~2017–18, HQ Bellevue WA; $100M+ raised (Series C $60M, Insight Partners, 2021), with a further round reported in 2026. Private; revenue/headcount figures from third parties are **unreliable and conflicting** (estimates range widely) — treat as unknown. ([Crunchbase](https://www.crunchbase.com/organization/esper-9f13); [PRWeb Series C](https://www.prweb.com/releases/esper_the_leader_in_devops_for_devices_announces_60_million_series_c_funding_as_market_demand_explodes/prweb18236006.htm))
- **Portfolio:** Esper Cloud/Manage (MDM, tiers $0–$6/device/mo, 25-device min), **Esper Foundation** (custom AOSP OS for OEMs, 3–10 yr patch support), Blueprints/Pipelines (CI/CD-style device automation), APIs/SDK/CLI, and now **Airwave**. Multi-OS claimed (Android-first; iOS added 2024; Windows/Linux), but **reviewers say iOS support is weak**. ([Esper pricing](https://www.esper.io/pricing); [Esper Foundation](https://www.esper.io/products/esper-foundation))
- **Target customer:** Dedicated-device OEMs and operators — retail, QSR, healthcare, logistics, kiosks, signage, EV charging; expanding into US state/local government.

**Esper Airwave — capabilities (verified from launch materials)**
- Secure **signed, encrypted** firmware delivery; payloads verified chunk-by-chunk before partition access; KMS-managed keys.
- **Staged rollouts** with **health-aware progression gates** and **automatic rollback** when failure thresholds are exceeded.
- **A/B, virtual A/B, and traditional** update models; **full OS and delta builds**; scheduling with **blackout windows**.
- **Per-device observability** across **download / install / boot** status (which devices failed and why).
- Works across **Android 8–15**, mixed device generations; **any AOSP build**; **MDM-agnostic**; **no build-time integration** required; leverages ODM OTA for secure bootstrap.
- **Availability:** preview / early access now (announced May 22, 2026); GA later 2026. **Pricing not disclosed.** ([Esper Airwave](https://www.esper.io/products/esper-airwave); [Yahoo Finance/BusinessWire](https://finance.yahoo.com/sectors/technology/articles/esper-announces-airwave-enterprise-grade-130000829.html))

- **Strengths:** Android-native/AOSP depth; modern cloud architecture; OEM relationships + custom-OS pairing (Foundation + Airwave = silicon-to-app control); developer/DevOps tooling; **occupies a layer SOTI does not.**
- **Weaknesses:** Tiny install base/mindshare (~0.5%); preview-stage with no public Airwave references; weak iOS/cross-platform; no Gartner/Forrester/IDC coverage; OEM-infra sales cycles are long and technical.

### 4.2 Where SOTI stands — its position vs. this launch

**SOTI, the company:** Canadian, founded 1995; **15,000+ customers across 170 countries**; ~$357M revenue; 29 consecutive profitable years; long-standing **Gartner Visionary** in EMM/UEM and described by Gartner as the most-established vendor in **special-purpose device management**. ([SOTI About](https://soti.net/about/about-us/))

**SOTI ONE Platform (relevant pieces):** MobiControl (EMM/UEM core), **XSight** (advanced diagnostics/remote control — a genuine differentiator), Snap (low-code apps), Connect (IoT/printer mgmt, incl. **printer firmware updates**), Hub, Identity, Surf.

**SOTI's firmware/OTA reality — the crucial nuance:**
- SOTI provides **device-side OS/firmware update management**, *consuming* OEM-provided OTA mechanisms — **Zebra LifeGuard OTA**, **Samsung Knox E-FOTA** (SOTI was first EMM with single-pane Knox E-FOTA), Android Enterprise System Update Policy, OEMConfig (Zebra/Honeywell/Datalogic/Panasonic/Samsung). ([Zebra FOTA](https://soti.net/resources/blog/2021/soti-mobicontrol-supports-zebra-fota/); [Knox E-FOTA](https://soti.net/resources/blog/2024/single-pane-of-glass-experience-soti-mobicontrol-and-samsung-knox-e-fota/))
- **SOTI does NOT offer OEM-facing firmware-build / OTA-delivery infrastructure.** It is a *consumer* of OEM firmware, not a *producer/distributor* of it. With Android 15, SOTI even requires OEMs to allowlist its permissions in firmware — underscoring that SOTI sits **above** the firmware layer. ([SOTI Android 15 note](https://pulse.soti.net/support/soti-mobicontrol/articles/ka2OF0000001nLFYAY))

**This is the gap Airwave targets — and where SOTI has nothing to offer an OEM today.**

#### Head-to-head (reviewer-sourced; opinion, not fact)

| Dimension | Esper | SOTI |
|---|---|---|
| Primary target | Dedicated-device OEMs & operators | Multi-OS, rugged-device enterprises |
| OS coverage | Android-native (weak iOS) | **Android, iOS, macOS, Windows, Linux** |
| Core strength | DevOps tooling, AOSP custom OS, **OEM OTA infra (Airwave)** | **Cross-platform breadth, rugged expertise, XSight diagnostics** |
| Maturity / install base | Emerging (~0.5% mindshare, rising) | Established (~5.3%, 15K+ customers, declining) |
| OEM firmware layer | **Owns it (Foundation + Airwave)** | **Device-side control only — gap** |
| Pricing | Public, tiered ($0–$6/device/mo) | Negotiated (~$3.25–$4/device/mo list) |
| Reviewer knocks | Weak iOS; narrow to dedicated devices | Legacy UI, remote-access reliability, support responsiveness, price increases |

*Sources: [PeerSpot](https://www.peerspot.com/products/comparisons/esper_vs_soti-mobicontrol), [NinjaOne](https://www.ninjaone.com/versus/esper-vs-soti-mobicontrol/), [G2](https://www.g2.com/products/soti-mobicontrol/reviews), [Capterra](https://www.capterra.com/p/133554/Soti-MobiControl/reviews/). Reviewer sentiment ≠ verified fact.*

### 4.3 Switching Costs (why Airwave is *not* an easy SOTI displacement)

- Airwave requires the **OEM** to adopt it at the build/firmware layer — a deep, technical integration decision made by device makers, not by SOTI's enterprise buyers. It does not "rip and replace" an enterprise's existing SOTI deployment.
- SOTI's enterprise stickiness (policy, enrollment, XSight diagnostics, rugged-device validation, cross-OS) is **orthogonal** to who delivers the firmware.

### 4.4 SOTI's Unique Value Proposition (vs. this launch)

- **Cross-platform breadth** (Android + iOS + Windows + Linux + macOS + IoT/printers) — Airwave is Android-firmware-only.
- **Established enterprise trust** at scale (15K+ customers, Gartner Visionary, 29 profitable years) vs. a preview-stage feature.
- **XSight diagnostics + remote control** — a management-layer strength Airwave doesn't address.
- **Deep multi-OEM rugged ecosystem** (Zebra/Honeywell/Datalogic/Panasonic/Samsung) already integrated for firmware *control*.

### 4.5 Where SOTI Loses Today (the real exposure)

- **No OEM-facing OTA/firmware-delivery product.** If "managed OTA infrastructure" becomes an OEM buying requirement, SOTI has no offer for that buyer.
- **Firmware delivery is dependent on OEM mechanisms** (Zebra/Samsung), not a SOTI-owned, OEM-agnostic pipeline — less control, less differentiation as compliance pressure rises.
- **Android-native modernity & developer experience** — Esper's DevOps tooling and modern console resonate with technical buyers; SOTI's UI is repeatedly called "legacy."
- **Momentum narrative:** declining mindshare vs. a rising Android-native challenger.

---

## 6. Go-to-Market & Differentiation (SOTI's response angle)

### 6.2 Why customers buy SOTI (defensible message vs. Airwave)
"Airwave delivers firmware to one OS from the OEM side; **SOTI manages, secures, diagnoses, and supports your entire mixed fleet** — Android, iOS, Windows, Linux, rugged and IoT — across its whole lifecycle, regardless of who built it." SOTI should explicitly position Airwave as **complementary plumbing**, not a substitute, and avoid validating it as a peer EMM.

### 6.3 Channel reality
- Airwave is sold **direct to OEMs** — a motion SOTI partly knows through its OEM partnerships (Zebra, Honeywell, Samsung, Datalogic, Panasonic). **Open question (validate):** does SOTI have the OEM-infrastructure sales muscle and engineering to sell a *build-layer* product, or is **partnering** (e.g., with an OTA-infra provider or deepening Knox E-FOTA/LifeGuard) the better path?

### 6.4 Pricing note
Esper publishes tiered per-device pricing; SOTI negotiates. If SOTI builds/partners an OTA-infra offer, **packaging it into existing per-device EMM tiers** (vs. a separate OEM-infra SKU) is a strategic choice to decide.

---

## 8. Assumptions & Risks

### 8.1 Key assumptions (to validate before any Go)
1. **Airwave and SOTI MobiControl are adjacent, not directly competitive** — *high confidence* from public evidence, but validate with 3–5 shared customers/prospects.
2. **OEM-side managed OTA will become a buying requirement** within ~2–3 years (CRA/PCI driven) — *medium confidence*; needs primary OEM interviews.
3. **SOTI's firmware gap is strategically material** (vs. acceptable, given partner mechanisms cover it) — *medium*; this is the crux of the Go/No-Go.

### 8.2 Risks & mitigation

| Risk | Type | Likelihood | Mitigation |
|---|---|---|---|
| Esper uses Airwave to pull OEMs → then upsell Esper MDM, eroding SOTI's Android base over time | Competitive | Med | Deepen OEM co-sell (Zebra/Honeywell/Samsung); strengthen Android-native UX; close firmware-orchestration gap |
| "Managed OTA" becomes a procurement checkbox SOTI can't tick for OEM buyers | Competitive / Product | Med | Build or **partner** for OEM-agnostic OTA orchestration; market XSight + Knox E-FOTA/LifeGuard as the answer for *operators* |
| Overreaction: SOTI builds OEM infra it can't sell or support | Internal capability / Financial | Med | Validate right-to-win first; prefer partner/integrate over build |
| Underreaction: dismiss Airwave as "just plumbing," miss the platform-encroachment vector | Strategic | Med | Quarterly monitoring of Airwave GA, OEM logos, and any SOTI-account overlap |
| Esper's preview stalls / limited traction | (reduces threat) | Med | Low-cost watch posture; don't overinvest pre-GA |

---

## 10. Go / No-Go Recommendation

> This is a competitive-response decision, not a market-entry decision, so §10 is framed as **how SOTI should respond to Airwave**.

**Recommendation: CONDITIONAL GO** — on a *scoped, low-cost* initiative, not a crash program.

**Go (do now):**
1. **Reposition, don't panic.** Internally and in field messaging, treat Airwave as **adjacent OEM plumbing**, not a MobiControl competitor. Arm sales with the §6.2 message.
2. **Run a 30–60 day capability-gap review** on OEM-side / OEM-agnostic firmware-OTA orchestration: build vs. partner vs. deepen existing Zebra LifeGuard + Samsung Knox E-FOTA integrations into a more unified, OEM-spanning "firmware command center."
3. **Monitor** Airwave GA, first OEM lighthouse logos, and any overlap with SOTI's Android accounts — quarterly.

**Conditional (gate before funding a product):**
- Validate (a) real OEM demand for managed OTA infra, (b) that SOTI has a **right-to-win** in that build-layer motion, and (c) that the firmware gap is costing SOTI deals today. **If all three hold → escalate to a funded Go.** If not → hold at "monitor + strengthen device-side firmware story."

**No-Go on:** building a from-scratch OEM firmware-build/OTA platform purely as a reaction to a preview-stage launch — premature and likely outside SOTI's current sales/engineering motion.

---

## Confidence & Gaps

**High confidence:** Airwave's capabilities, target (OEMs), preview status, MDM-agnostic design; SOTI's lack of an OEM-facing firmware/OTA product; the adjacent-layers framing; SOTI's cross-platform/rugged/XSight strengths.

**Lower confidence / open gaps:**
- Airwave **pricing** — undisclosed.
- **Sizing** of the specific dedicated-Android-OEM OTA opportunity — not public; needs primary research.
- **No analyst (Gartner/Forrester/IDC) coverage** of Airwave or of an Esper-vs-SOTI head-to-head — comparison rests on vendor materials + peer-review sites.
- Esper's true **revenue/headcount/device counts** — conflicting third-party estimates; treat as unknown.
- **SOTI's internal roadmap** on OEM firmware — unknown; the §10 gate depends on it.

*Reviewer-sentiment items (UI, support, iOS quality) are opinion from G2/Capterra/PeerSpot/NinjaOne/TrustRadius, not verified fact.*
