# Two-Colour Photostationary Toggling Bilirubinometer on a Superelastic Nitinol Blanching Head

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Biomedical Measurement](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=biomedical-measurement)

---

### Why We Invented This Technology
Severe newborn jaundice is treatable with cheap phototherapy, but it is mostly missed where babies have dark skin and go home within hours of birth. Older global estimates (recalled from memory, not re-checked in this search) put it at roughly 100,000 deaths and tens of thousands of children left with lifelong brain damage (kernicterus) each year, mostly in sub-Saharan Africa and South Asia. A September 2026 medRxiv preprint covering five low- and middle-income countries found that community health workers using the WHO visual check missed more than four in five jaundice cases. A 2026 review puts transcutaneous bilirubin meters at USD 2,000-10,000 each and notes weaker accuracy in dark-skinned babies, and a May 2026 Acta Paediatrica study found a smartphone app caught only 64% of high-bilirubin cases in darkly pigmented newborns, against 95% for a conventional meter. The new opening is the 'optical convolutional spectrometer' (Yao et al., Nature Photonics, reported June 2026), a roughly $10 silicon nitride chip with lab-grade precision in a wearable-sized package. It could make full-spectrum skin measurement, which can separate melanin from bilirubin, affordable at community level. It has not been tested for bilirubin, so that link is my inference; if nothing changes, preventable deaths and disability continue at today's rate.

### The Innovation
## Abstract
Bilirubin is reversibly photochromic: blue light drives albumin-bound 4Z,15Z-bilirubin toward the 4Z,15E isomer, and green light drives it back. Melanin and haemoglobin do not respond this way. This device blanches a skin spot at a fixed force using post-buckled superelastic nitinol wires. It then toggles the dermis between blue and green photostationary states and reads the sign-alternating fractional reflectance change with a chip-scale multispectral sensor. Epidermal melanin acts as a multiplicative filter and cancels from a fractional signal; photostationary saturation removes dependence on delivered dose. Shape-memory wires deploy and retract the floating head, borrowing gimbal and payload-release practice from unmanned aerial systems. The result is a roughly $10-class (estimate), calibration-light jaundice measurement.

## Background & Prior Work
Dual-path transcutaneous meters (the Dräger/Konica JM-103 and JM-105 family) subtract a short optical path from a long one to suppress epidermal pigment, but residual skin-tone bias is reported and they cost thousands of dollars. US5353790A removes melanin and blood by spectral subtraction (https://patents.google.com/patent/US5353790A/en). Low-cost AS7341 wearables and a blue/green-ratio wearable exist (https://doi.org/10.3390/s25237293; https://www.science.org/doi/10.1126/sciadv.abe3793). All of these read static colour, so melanin, skin maturity and prior phototherapy enter the reading directly.

The closest art is WO2020145899A1 (https://patents.google.com/patent/WO2020145899A1/en). It alternates a bleaching source with sensing pulses and uses one-way conversion kinetics to separate "stationary" from "mobile" bilirubin. It does not, in the text retrieved, describe bidirectional two-colour switching between defined photostationary states, fractional sign-alternating demodulation as a melanin-cancelling quantity, or a force-regulated blanched volume. US5259382 blanches with a conventional spring plunger (https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5259382).

## Competitive Landscape & Strategic Edge
Incumbent meters compete on optics and population calibration. Smartphone and sclera approaches (Picterus, BiliCam, neoSCB) compete on software and colour cards. Low-cost entrants copy the blue/green ratio with cheaper sensors. All of them treat bilirubin as a passive pigment and treat photoisomerisation as a nuisance that invalidates readings during phototherapy.

The blind spot is that the same photochemistry is a molecule-specific modulation handle. Using it converts the problem from absolute colourimetry, which is confounded by pigment, into a self-referenced modulation measurement, as pulse oximetry did for oxygen saturation. Sensor gain, LED ageing, window soiling and skin tone all cancel from a fractional signal. This is what lets a $5 sensor substitute for calibrated spectrometer optics.

## Core Concept
**Photochemical principle.** Let x be the 4Z,15E fraction of the reversible dermal bilirubin pool. Under a pump at wavelength λp:

- dx/dt = k_f(1−x) − k_r·x, with k_f = σ_ZZ(λp)·Φ_Z→E·F and k_r = σ_ZE(λp)·Φ_E→Z·F, where F is the dermal photon fluence rate.
- The plateau x∞ = k_f/(k_f+k_r) depends only on wavelength. It does not depend on F, and therefore not on how much melanin attenuated the pump.
- The time constant τ = 1/(k_f+k_r) does depend on F.

Literature on albumin-bound bilirubin indicates a higher E-fraction under blue than under green, because the E isomer absorbs relatively more at longer wavelengths (to be re-measured on the bench). The device alternates a blue pump (450 ± 5 nm) with a green pump (505–520 nm), driving x between x_B and x_G.

**Melanin-cancelling observable.** Detected reflectance is R(λ,t) = K(λ)·T_epi(λ)²·R_d(λ,t), where K covers instrument and coupling, T_epi is epidermal (melanin) transmission, and R_d is dermal remission. Then:

- Δln R(λ) = Δln R_d(λ) = −2.303·Δε(λ)·(x_B − x_G)·c·ℓ(λ)
- Δε = ε_ZE − ε_ZZ, c is the dermal bilirubin concentration, and ℓ is the effective dermal path.
- K and T_epi vanish identically.

Because Δε is negative near 450 nm and positive near 515 nm, four sign-defined transients occur per cycle. In the blue phase R445 rises and R515 falls; in the green phase the reverse. The reported index is P = ½[Δln R445 − Δln R515], taken between the blue and green plateaus. Common-mode artefacts from motion and coupling cancel in the difference. The estimate is TSB = κ·P·g(τ_B, R630/R910), where κ is one global constant and g is a mild path correction. τ_B serves as an in-situ actinometer of epidermal attenuation, and the red/NIR ratio indexes dermal scattering, which matters for preterm skin.

**Why blanching and force control are essential.** The expected signal is small: Δln R of about 2–4×10⁻³ per mg/dL. This is an estimate assuming roughly 0.02 OD of skin bilirubin per mg/dL and a 5–8% fractional absorbance swing. Capillary pulsation and vasomotion produce changes of 10⁻²–10⁻³, and flowing blood would wash photoisomers out of the probed volume and break reversibility. A quasi-static, operator-independent blanch therefore creates a closed, blood-free "photochromic cell" in the dermis for the 40–60 s sequence.

**Superelastic constant-force gimbal.** This borrows UAS gimbal isolation of a payload from its airframe.

- The optical head weighs ≤2 g and has a 7 mm tip.
- It floats on three post-buckled superelastic NiTi wires (Af < 15 °C, 0.22 mm diameter, 25 mm free length, at 120° spacing).
- Euler load per wire is π²EI/L² ≈ 0.11 N (E ≈ 60 GPa, pinned ends), giving about 0.33 N total, or about 8.6 kPa (64 mmHg) on the tip.
- Post-buckled force rises only about 8% over a 4 mm stroke (elastica approximation), so hand tremor and chest motion of ±2 mm do not change pressure.
- Peak bending strain is about 1.1%, at or beyond the elastic limit of spring steel but far inside nitinol's recoverable range. Superelasticity is what permits a long-stroke constant-force flexure this small, with three-axis tilt compliance for normal seating.
- A snap-on 10 mm tip halves the pressure (about 4 kPa) for infants under 1500 g.

**Shape-memory deploy and retract.** This borrows UAS payload-release and perching practice.

- A 100 µm actuator wire (about 30 mm, about 0.2 A for under 1 s; manufacturer-typical ratings) trips a latch only after arming checks pass. The checks are: standoff ring seated (proximity channel), ambient dark-frame within limits, and the reference reading valid.
- A second V-routed wire (about 70 mm, 2:1 lever, about 0.35 J per pulse) retracts the head at completion, on fault, or at a 90 s dwell limit. This caps skin loading regardless of operator behaviour.
- Both wires sit at least 10 mm from skin inside the housing.
- The storage cap carries a white PTFE tile, read before every use like a pre-flight reflectance panel, to verify LED output and wavelength bin. LEDs-off frames act as the downwelling-light reference, rejecting phototherapy lamp leakage.

**Optics and sequence.** An ams AS7341 reads F2 (445 nm), F3 (480), F4 (515), F7 (630) and NIR. LEDs sit 2–2.5 mm from the sensor behind a light barrier. Surface pump irradiance is 20–40 mW/cm² over about 0.2 cm².

1. Deploy the head and wait 3 s for the blanch to settle.
2. Blue phase, 4–8 s. Every 250 ms, a 5 ms pump-off window carries a weak green probe flash.
3. Green phase, 8–15 s, with weak blue probe flashes.
4. Repeat for three cycles. Phases extend adaptively to at least 3τ.
5. Fit each transient as a + b·t + s·[1 − exp(−(t/τ)^β)]. The linear term absorbs irreversible drift such as lumirubin formation or melanin darkening.
6. Quality gates: the (+,−,−,+) sign pattern, S445/S515 within band, and F3 amplitude near the bench-determined isosbestic.
7. Retract the head and report TSB with a confidence flag.

With σ = 3.82×10⁻²¹·ε ≈ 1.8×10⁻¹⁶ cm² and Φ ≈ 0.1, a dermal fluence of 5 mW/cm² gives k_f ≈ 0.2 s⁻¹ and τ of about 1–5 s (estimate).

**Phototherapy.** Toggling drives the pool to defined states regardless of history, so P does not depend on the unknown starting isomer mix. The first-transient amplitude gives x₀ as (x_B − x₀)/(x_B − x_G), a free readout of whether phototherapy light is actually reaching the skin.

## Physics & Logical Feasibility
Configurational Z⇌E photoisomerisation of bilirubin is established and reversible on albumin. A photostationary composition is intensity-independent by definition. Cancellation of a static overlying absorber in a fractional signal follows directly from Beer–Lambert multiplication, and it is the same logic as pulse-oximetry AC/DC normalisation.

Total blue dose is about 0.5 J/cm² on a 7 mm spot, roughly five minutes of intensive phototherapy irradiance (estimate). Optical power is about 6 mW, so heating is negligible.

Critical assumptions:
- Skin bilirubin is predominantly albumin-bound and photochemically reversible in situ.
- Δε and x_B − x_G are large enough for 10⁻³-level signals.
- Melanin perturbs the dermal path ℓ only at second order, corrected via τ_B.
- Sensor noise below 5×10⁻⁴ in Δln R is reachable by averaging. If not, a discrete photodiode pair with a 24-bit ADC substitutes at similar cost.

The buckling and actuator numbers are computed from standard formulae and typical wire ratings.

## Implementation Readiness & Key Constraints
- **Months 0–6:** bench photophysics. Bilirubin–human serum albumin in Intralipid/agar phantoms under absorbing "melanin" films of graded density. Measure Δε(λ), plateaus, τ and film invariance.
- **Months 6–12:** twenty prototypes, built from the AS7341, binned LEDs, a low-cost MCU, NiTi wire from existing suppliers and moulded housings. Force and fatigue characterisation, and IEC 62471 photobiological assessment.
- **Months 12–30:** paired-TSB pilot of 150–250 newborns stratified by skin tone, gestational age and phototherapy status, to fix κ and g.

Estimated budget is about $450k, with the clinical pilot the largest item. Dependencies are LED wavelength binning (plateaus are wavelength-defined), assembly of fine NiTi wire, and ethics approval. The main challenge is motion robustness over 40–60 s on an awake newborn. The floating head and the differential index are the mitigations.

## Utility & Purpose
Severe hyperbilirubinaemia causes kernicterus and death, mostly where serum testing is far away and visual assessment fails on dark skin. Phototherapy is cheap and effective if started in time. A pocket device whose reading is structurally insensitive to pigment, needs no per-unit radiometric calibration, and enforces its own contact force lets a community health worker screen every newborn at home visits on days 1–7. Beneficiaries are newborns in sub-Saharan Africa and South Asia, preterm infants in step-down care, and district clinics rationing blood draws. Immediate uses are triage for referral and confirming that home or clinic phototherapy is working.

## Potential Applications & Impact
- Home-visit screening kits.
- Integration into phototherapy units for closed-loop dose control via the x₀ readout.
- Post-discharge rebound monitoring.
- Adult hepatology follow-up.

More broadly, the approach establishes "photostationary modulation spectroscopy" as a template: any reversibly photoswitchable endogenous or administered chromophore can be isolated from static pigment by two-colour toggling and fractional demodulation. The mechanical element, a long-stroke superelastic constant-force gimbal with shape-memory deploy and retract, is reusable for any contact optical probe where pressure artefacts dominate, including haemoglobin meters, tissue oximeters and hydration sensors.

Open publication keeps both the method and the head design available to low-cost manufacturers. It could also shift standards discussions on skin-tone equity from statistical correction toward measurements that are pigment-independent by construction.

## Market/Adoption Feasibility (If Applicable)
Estimated electronics and mechanism BOM is $10–15 at 10k units: sensor about $4–6, LEDs and MCU about $2, NiTi wires under $1, battery and housing the remainder. Incumbent meters cost $3,000–7,000. There are no consumables and no colour cards.

Adoption barriers are regulatory clearance as a Class II-type device, proof of agreement across skin tones, and health-worker training, which is eased by the automatic deploy/retract and pass/fail quality flag. Enablers are the commodity multispectral chips and SMA wire developed for wearables, phone-camera actuators and drones, WHO emphasis on postnatal home visits, and existing community health worker supply chains.

## Risk & Counterarguments
- **Signal may be smaller than estimated** if dermal bilirubin is substantially bound to lipid or collagen with different photochemistry.
- **Heavy pigmentation costs signal-to-noise and lengthens τ**, even though it does not bias P. Modelling literature notes melanin dominating reflectance information at high melanosome fractions.
- **Motion over tens of seconds** may defeat the quality gates in vigorous infants.
- **Skin–serum disequilibrium persists** under phototherapy in exposed skin, as with existing meters, so a shielded site remains advisable.
- **Blue-light darkening of melanin** must stay within the drift term.
- **Preterm skin fragility** limits pressure and dwell.
- **Regulatory concerns** cover photobiological safety and misuse of a screening value as a treatment threshold without confirmatory serum testing.

## Open Questions & Future Research Directions
- What are the in-vivo Δε spectrum, isosbestic point and plateau fractions as a function of pump wavelength, and are they invariant across gestational age and albumin level?
- Does τ_B fully correct second-order path effects of pigment?
- Which body site gives the best skin–serum agreement for the toggling signal?
- Can pseudo-random toggle codes shorten the measurement below 30 s?
- Can slow irreversible components (lumirubin) add an independent estimate?
- Can a brief unblanched toggle estimate the intravascular pool directly?

Future variants include a perching clip for hands-free reads, sclera or nail-bed heads, and embedding the sequence in phototherapy blankets.

## Novelty Threshold Justification
**Medium Novelty.** The photochemistry is textbook, and WO2020145899A1 already alternates a bleaching source with sensing pulses and exploits conversion kinetics. What is new relative to it, and to the dual-path and spectral-fit meters, is:

1. Bidirectional blue/green toggling between two wavelength-defined photostationary plateaus, read as a sign-alternating fractional reflectance signature from which epidermal attenuation and instrument gain cancel.
2. Use of the transient time constant as an in-situ pigment actinometer.
3. A blanch-sealed measurement volume held by a post-buckled superelastic NiTi constant-force gimbal with shape-memory deploy and retract.

The searches found no disclosure combining or anticipating these. Only snippets of the WO application were reviewed, so its full claims should be checked.

## References & Prior Art Checks
- [WO2020145899A1, Sensor and system for neonatal jaundice monitoring and management](https://patents.google.com/patent/WO2020145899A1/en)
- [US5353790A, Method and apparatus for optical measurement of bilirubin in tissue](https://patents.google.com/patent/US5353790A/en)
- [US5259382, Optical transcutaneous bilirubin detector](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5259382)
- [Neonatal wearable device for colorimetry-based real-time detection of jaundice, Science Advances 2021](https://www.science.org/doi/10.1126/sciadv.abe3793)
- [Wearable Multispectral Sensor for Newborn Jaundice Monitoring, Sensors 2025](https://doi.org/10.3390/s25237293)
- [Method for Estimating Bilirubin Isomerization Efficiency in Phototherapy](https://www.researchgate.net/publication/280553684_Method_for_Estimating_Bilirubin_Isomerization_Efficiency_in_Phototherapy_to_Treat_Neonatal_Jaundice)
- [Early changes in cutaneous bilirubin and serum bilirubin isomers during intensive phototherapy](https://pubmed.ncbi.nlm.nih.gov/9057990/)
- [Validity of transcutaneous bilirubin measurements during and after phototherapy](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11473562/)
- From recall, without links: Agati, Fusi, Pratesi and McDonagh, Photochem Photobiol 1992 (wavelength-dependent Z→E quantum yield); Yasuda et al., J Perinat Med 2003 (two-optical-path device).

**Prior art searched:**
1. "transcutaneous bilirubin measurement using reversible photoisomerization (4Z,15E) photostationary state two-wavelength switching skin reflectance modulation melanin independent". Used: WO2020145899A1, US5353790A, the isomerisation-efficiency paper, PMC11473562.
2. "transcutaneous bilirubinometer constant contact force probe nitinol superelastic OR "shape memory alloy" skin blanching low-cost multispectral sensor AS7341 neonatal jaundice". Used: Sensors 2025 AS7341 wearable, US5259382, Science Advances wearable. No nitinol probe found.
3. "WO2020145899A1 sensor system neonatal jaundice monitoring bleaching pulse 4Z,15E "stationary bilirubin" blue green pulses reversible green light reversion claims". Used: WO2020145899A1 snippet (no reversible toggling found), PubMed 9057990.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/two-colour-photostationary-toggling-bilirubinometer-on-a-superelastic-nitinol-blanching-head)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-two-colour-photostationary-toggling-bilirubinometer-on-a-superelastic-nitinol-blanching-head)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-two-colour-photostationary-toggling-bilirubinometer-on-a-superelastic-nitinol-blanching-head)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Two-Colour-Photostationary-Toggling-Bilirubinometer-on-a-Superelastic-Nitinol-Blanching-Head.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Two-Colour-Photostationary-Toggling-Bilirubinometer-on-a-Superelastic-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Two-Colour-Photostationary-Toggling-Bilirubinometer-on-a-Superelasti.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/nAQu_soOUSDw5Nge0pYjMdBk7LiS8rTOHNieS83KzEg)
- [View Implementation Guide on Arweave](https://arweave.net/lySkcuidcfNZPe-EOr1VoQ0skdgVHblTxgxf7fMs_V0)

**Suggested Citation:**
> Unpatentable.org (2026). *Two-Colour Photostationary Toggling Bilirubinometer on a Superelastic Nitinol Blanching Head.* Defensive Publication Series.
> https://unpatentable.org/innovation/two-colour-photostationary-toggling-bilirubinometer-on-a-superelastic-nitinol-blanching-head

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Biomedical Measurement",
  "published": "2026-12-07",
  "arweave_main_tx": "nAQu_soOUSDw5Nge0pYjMdBk7LiS8rTOHNieS83KzEg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "lySkcuidcfNZPe-EOr1VoQ0skdgVHblTxgxf7fMs_V0",
  "value_unlocked": "$35B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
