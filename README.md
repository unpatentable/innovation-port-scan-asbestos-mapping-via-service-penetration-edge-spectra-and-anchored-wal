# Port-Scan Asbestos Mapping via Service Penetration Edge Spectra and Anchored Wall Fingerprints

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Building Information Modeling](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=building-information-modeling)

---

### Why We Invented This Technology
Electricians, plumbers, carpenters and demolition crews drill and cut into older buildings every day without knowing which boards, coatings, tiles and pipe lagging contain asbestos. WHO attributes more than 200,000 deaths a year worldwide to occupational asbestos exposure (roughly 550 a day), and the UK regulator alone counts about 5,000 asbestos-related deaths a year, around 20 of them tradespeople each week. Current responses fail because asbestos surveys are slow, sample-and-lab based, and end up as PDFs or paper registers that are not tied to exact locations in a building model the worker can check at the point of work; most pre-2000 buildings have no as-built model at all, and hidden material behind finishes is missed. If nothing changes, renovation and energy-retrofit programmes will keep disturbing this material for decades, with each exposure causing incurable mesothelioma or lung cancer 20-40 years later.

### The Innovation
## Abstract
Existing service penetrations (socket and switch back-boxes, ceiling roses, downlight cut-outs, hatches, pipe sleeves) already expose the cut edge of every finish layer. This concept treats them as "open ports". A side-looking near-infrared probe steps across each exposed edge and records a depth-resolved asbestos stratigraphy without new cutting. Each port then acts as known ground truth that locally calibrates non-specific through-finish sensors (magnetic susceptibility, tap response). Those sensors are used only to test whether the hidden build-up continues unchanged between ports. Results are written into the as-built model as depth-limited, fail-closed cut envelopes with a statistically bounded miss rate, and shown on tradespeople's phones at the point of work.

## Background & Prior Work
Handheld NIR analysers such as the Thermo microPHAZIR AS identify asbestos on exposed surfaces in seconds. One vendor quotes a 3% by-mass detection limit ([Physitek](https://www.physitek.fr/en/produit/microphazir-asbestos/), [Analyticon](https://www.analyticon.eu/en/asbestos.html)). Research restricting analysis to the 7300–7000 cm⁻¹ O–H overtone band reports sub-1 wt% sensitivity ([in-situ six-type study](https://www.researchgate.net/publication/347977548_In_situ_spectroscopic_identification_of_the_six_types_of_asbestos)). A PHAZIR evaluation lists readings taken at a breaking edge ([Quick detection of asbestos](https://www.researchgate.net/publication/273885093_Quick_detection_of_asbestos)), and portable NIR-SWIR imagers map asbestos in cement ([ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1386142525001994)). All of these need an exposed surface.

Survey practice (HSE HSG264, ASTM E2356) samples visible suspect materials and presumes the rest. Trade guidance states that no handheld detector exists for concealed layers and that skim or overboarding can hide older asbestos ([Fibresafe](https://fibresafe.com/blog/how-to-identify-asbestos-plaster-plasterboard/)). Wall scanners locate structure, not material ([US 8,791,708](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8791708)). The searches found no method that uses existing penetrations as a sampling frame, reads layer-resolved edge stratigraphy, or locally anchors through-finish sensors.

## Competitive Landscape & Strategic Edge
Instrument vendors (Thermo Fisher, NIRLAB) sell surface point-identification. Survey firms and register software sell reports, typically documents and 2D plans. Wall-scanner makers sell stud and pipe location. Research on non-invasive detection has pursued absolute material identification through finishes, which is physically weak because density, permittivity and susceptibility are not asbestos-specific.

There are two blind spots. First, buildings are already perforated at exactly the locations electricians and plumbers work, yet no one treats those perforations as boreholes. Second, a non-specific sensor becomes decisive when asked a relative question: "is this the same as the known stack 400 mm away?" The edge here is architectural. It needs no new sensor physics, has a low kit cost, and its output is a cut permit with a depth, not a document.

## Core Concept
**Inverted assumptions.** Three assumptions are reversed:
1. Seeing behind finishes does not need penetration or see-through sensing. The building's own penetrations are read instead.
2. Through-finish sensors are not asked to identify asbestos. They only verify continuity from a ground-truth anchor. This mirrors a known-plaintext attack in security testing, where one decoded sample unlocks the surrounding ciphertext.
3. The model does not map where asbestos was found. It maps where absence has been proven to a stated depth, and denies everything else by default.

**Step 1: Port enumeration and edge scan.** A phone LiDAR or photogrammetry capture locates every faceplate, rose, grille, hatch and sleeve. Each is registered in the as-built model as an opening with a 6-DoF pose. After electrical isolation, the faceplate is removed under presumed-ACM controls (damp-wipe, FFP3/P3 respirator, no abrasion). The edge probe is a side-viewing fibre-optic diffuse-reflectance head that seats against the cut edge. It contains:
- a tungsten-halogen micro-lamp;
- a 0.5–1.0 mm measurement spot;
- a commercial MEMS NIR spectrometer covering at least 1300–1700 nm, preferably 1350–2500 nm;
- a co-registered visible macro camera;
- a miniature encoded linear stage that moves the spot along the wall normal over 0–60 mm.

Scanning is adaptive. A coarse pass at 1 mm pitch with 0.5–2 s integration is followed by 0.25 mm refinement within ±2 mm of each layer boundary found in the visible image. Estimated time is 3–5 minutes per port.

**Step 2: Layer classification with honest negatives.** Spectra are continuum-removed. They are classified on the 1370–1430 nm hydroxyl overtone region (chrysotile near 1385 nm, amphibole bands near 1395–1405 nm) plus Mg–OH combination bands at 2300–2330 nm where available. Known interferents are rejected by library matching: gypsum water bands, portlandite near 1412 nm, talc and kaolinite. Each layer receives one of three states:
- **ACM-CONFIRMED**: a spectral match above threshold.
- **CLEAR-ATTESTED**: no match, and the matrix class has a validated detection limit below the typical asbestos loading for that product class.
- **UNRESOLVED**: all other cases, including dark bituminous layers, vinyl tiles, mastics and textured coatings at 1–5% chrysotile.

Unresolved layers stay presumed-ACM. They trigger a tape-lift of loose material from the already-exposed edge for accredited PLM analysis (ISO 22262-1), again without new cutting.

**Step 3: Anchored fingerprinting.** Around each port, where the hidden stack is now known, at least 12 surface readings are taken of a fingerprint vector **f**:
- (a) volume magnetic susceptibility κ, from a handheld coil meter of the existing geological class with roughly 10⁻⁶ SI sensitivity;
- (b) tap-impulse features (contact duration, spectral centroid, decay rate over 200 Hz–8 kHz), from a fixed-energy spring impactor of 5–20 mJ and the phone microphone;
- optionally (c) wall-scanner permittivity or radar layer delay.

These give an anchor mean μₚ and covariance Σₚ, with instrument repeatability included. The surface between ports is swept on a 100 mm grid. At each node, d(x) = √[(f(x)−μₚ)ᵀ Σₚ⁻¹ (f(x)−μₚ)]. A zone is flood-filled from the port while d(x) stays below threshold τ and no change-point (CUSUM on d along the path) is detected. Susceptibility spikes narrower than the coil diameter are median-filtered as fixings and logged as a fastener map.

Thresholds are asymmetric and fail-closed:
- An ACM anchor propagates wherever the fingerprint is not clearly different (loose τ).
- A clear anchor propagates only under a strict τ (the χ² 95% quantile for the channel count).
- A clear zone also needs either two concordant ports bounding it or a cap of one board width (about 1.2 m) from a single port.
- Clear propagation is allowed only for hazard classes with demonstrated contrast. This means the building's own ACM and non-ACM anchors are separated by more than τ, or a pooled library of (fingerprint, stack) pairs shows separation.
- Layers with no sensor contrast, such as thin textured coatings, are never cleared by fingerprint.

**Step 4: Red-team verification and coverage-guided probing.** As in penetration testing, the model is attacked before it is trusted. Each port is withheld in turn and its stack predicted from the others (leave-one-port-out). With n concordant hold-outs and zero misses, the 95% upper bound on the miss rate is approximately 3/n (rule of three). This bound is stored with every zone. Surface regions whose fingerprint matches no anchor are ranked by area and by trade-access likelihood. The top-ranked region becomes the next requested access point, either a further faceplate or, if none exists, a licensed intrusive sample. This is analogous to coverage-guided fuzzing.

**Step 5: Model encoding and delivery.** Each zone is written to IFC as a surface patch on the host element. A property set carries:
- state, fibre type and depth interval per layer;
- evidence port GUIDs, method and detection-limit class;
- date and miss-rate bound;
- a single derived value, d_safe: the depth to the first non-clear layer minus a 2 mm margin.

A tamper-evident NFC/QR tag inside each faceplate stores that port's stratigraphy offline. It also serves as an AR relocalisation fiducial, giving centimetre-level registration from the nearest port (estimate). The phone overlay shows only three things: green with a depth number, red, or grey (presumed, default-deny).

## Physics & Logical Feasibility
NIR diffuse reflectance detects asbestos hydroxyl overtones on exposed, unprepared surfaces, and cut edges are exposed surfaces. A 0.5 mm spot reduces collected flux, which longer integration compensates. Layers thinner than the spot (paint films) are not resolved and are not claimed.

Susceptibility contrast follows from mineralogy. Amosite and crocidolite are iron-rich amphiboles and paramagnetic. Gypsum is diamagnetic, of order −10⁻⁵ SI. As an order-of-magnitude estimate, board with 25% amosite at 700 kg/m³ gives κ of about 10⁻⁴ SI, well above meter sensitivity. Fired brick or steel mesh behind a lining can swamp this signal, which is why κ is used only differentially and alongside tap response.

Chrysotile contrast is weaker and product-dependent, so chrysotile products rely more heavily on edge spectra and tape-lifts. Fingerprint identity does not strictly prove compositional identity. The asymmetric thresholds, the demonstrated-contrast rule and the hold-out bound exist to contain that residual risk.

## Implementation Readiness & Key Constraints
All components are existing: MEMS NIR modules, borescope optics, encoded micro-stages, handheld susceptibility meters, phone LiDAR, ARKit/ARCore, and IFC property sets.

Roadmap:
1. **Months 0–9:** bench prototype of the edge probe, with spectral libraries built on reference ACM products in licensed laboratories.
2. **Months 9–24:** blinded field validation against accredited PLM results across several building eras, to establish per-matrix detection limits and the fingerprint discriminability matrix.
3. **Months 24–42:** regulator engagement, an open IFC property-set specification, and pilots with housing providers.

Estimated development cost is USD 15–40 million, far below the ceiling.

Key constraints:
- Access requires a competent person and electrical isolation.
- Back-box debris must be treated as potentially contaminated.
- Ports are sparse in some rooms and absent on some surfaces.
- Probe geometry must suit shallow dry-lining boxes and plaster-finished metal boxes.

## Utility & Purpose
Electricians, plumbers, data installers and maintenance workers cut most often at or near existing services. These are the locations this method characterises first and most reliably. A dwelling typically offers dozens of ports (estimate), giving a dense, layer-resolved sample set in a few hours without creating dust. Overboarded and skimmed asbestos board, a recognised gap in surveys, becomes visible because the edge shows every layer. Beneficiaries include social-housing landlords, schools, hospitals, and small contractors who cannot wait days for laboratory results. Immediate uses are pre-work checks for rewiring, retrofit insulation, heat-pump and broadband installation programmes.

## Potential Applications & Impact
The same port-and-anchor workflow can feed several downstream uses:
- refurbishment and demolition audits;
- insurer and lender due-diligence;
- retrofit programme planning at portfolio scale;
- robot or tool interlocks that read d_safe before drilling.

The edge-stratigraphy record also captures non-asbestos information of value to digital twins, including board types, overboarding history, fixing layouts and cavity presence. This improves as-built model fidelity for energy retrofit.

More broadly, the concept offers a general pattern for hidden-condition modelling: use incidental ground-truth openings to locally calibrate cheap non-specific sensors, and publish fail-closed envelopes with an explicit statistical bound. The pattern could extend to lead paint layers, damp-proofing, fire-stopping continuity and insulation presence. A pooled open library of fingerprint–stack pairs would strengthen every later survey.

## Market/Adoption Feasibility (If Applicable)
A full kit is estimated at under USD 15,000 using current module prices: edge probe, susceptibility meter, impactor and phone. That is within reach of survey firms and large contractors, and suitable for rental. The workflow fits existing duty-to-manage regimes as an enhancement to management surveys, without replacing accredited analysis.

Barriers are regulatory acceptance of "clear-attested" states, liability allocation for propagated zones, and the patchy availability of as-built models. The phone-scan capture step reduces the last barrier by generating a minimal geometric model where none exists. Open IFC property sets and offline NFC tags avoid platform lock-in and connectivity dependence.

## Risk & Counterarguments
The gravest failure is a false "clear". Mitigations are the three-state logic, fail-closed propagation, per-zone miss-rate bounds, and expiry of attestations after recorded works. Other risks:
- **Disturbance at access.** Faceplate removal can disturb legacy debris, so controls are mandatory.
- **Misleading edges.** A later patch repair may have been cut around the box. The two-port rule and change-point detection reduce this risk but do not eliminate it.
- **Low-concentration and dark materials.** These remain unresolved without laboratory confirmation.
- **Over-trust.** Users may over-trust green overlays, so the interface must display depth and evidence age.
- **Jurisdiction.** Some jurisdictions mandate accredited laboratory identification, which limits legal reliance on field spectra.

## Open Questions & Future Research Directions
- Which fingerprint channels give reliable in-building contrast for each product class, particularly chrysotile cement versus modern fibre-cement?
- What port density yields acceptable miss-rate bounds for typical dwellings and schools?
- Can edge spectra reach laboratory-comparable sensitivity for textured coatings using longer integration or the 2300 nm bands?
- How should attestations decay after refurbishment?
- Can tape-lift microscopy be automated on a phone?
- Can power tools enforce d_safe through depth stops?
- Can pooled anonymised port data support priors by construction era and region to direct probing?

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis using only existing components. The closest prior art is handheld NIR surface screening ([microPHAZIR AS](https://www.analyticon.eu/en/asbestos.html)), including an incidental breaking-edge reading ([PHAZIR study](https://www.researchgate.net/publication/273885093_Quick_detection_of_asbestos)), and portable NIR-SWIR asbestos imaging ([ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1386142525001994)). Relative to these, four things are new:
1. systematic use of existing service penetrations as a registered borehole set with depth-stepped edge spectra;
2. ground-truth-anchored differential fingerprinting, used solely for continuity testing under asymmetric fail-closed thresholds;
3. leave-one-port-out miss-rate bounds attached to each zone;
4. depth-limited cut envelopes encoded per surface patch.

Three searches surfaced none of these, but the search was limited and is not a clearance opinion.

## References & Prior Art Checks
- Thermo microPHAZIR AS: [Analyticon](https://www.analyticon.eu/en/asbestos.html); [Physitek](https://www.physitek.fr/en/produit/microphazir-asbestos/)
- [In situ spectroscopic identification of the six types of asbestos](https://www.researchgate.net/publication/347977548_In_situ_spectroscopic_identification_of_the_six_types_of_asbestos)
- [Quick detection of asbestos](https://www.researchgate.net/publication/273885093_Quick_detection_of_asbestos)
- [NIR-SWIR hyperspectral scan imaging of ACM](https://www.sciencedirect.com/science/article/pii/S1386142525001994)
- [Fibresafe trade guidance](https://fibresafe.com/blog/how-to-identify-asbestos-plaster-plasterboard/)
- [US 8,791,708 obscured feature detector](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8791708)
- From recall: HSE HSG264; ASTM E2356; ISO 22262-1; ISO 16739-1 (IFC)

**Prior art searched:**
1. "asbestos detection in situ near-infrared probe exposed cut edge existing penetrations socket back box layer stratigraphy BIM hazard map". Used: the six-type in-situ study, the PHAZIR quick-detection paper, the NIR-SWIR imaging study and the Analyticon page.
2. "BIM asbestos register augmented reality mobile hazard map handheld NIR asbestos analyzer microPHAZIR as-built model integration". Used: the Physitek and Analyticon pages. No BIM-integrated asbestos result was returned.
3. "non-destructive detection asbestos insulating board behind plaster magnetic susceptibility OR "tap test" OR acoustic OR radar hidden asbestos through finishes". Used: Fibresafe and US 8,791,708. No through-finish asbestos method was returned.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/port-scan-asbestos-mapping-via-service-penetration-edge-spectra-and-anchored-wall-fingerprints)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-port-scan-asbestos-mapping-via-service-penetration-edge-spectra-and-anchored-wall-fingerprints)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-port-scan-asbestos-mapping-via-service-penetration-edge-spectra-and-anchored-wall-fingerprints)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Port-Scan-Asbestos-Mapping-via-Service-Penetration-Edge-Spectra-and-Anchored-Wall-Fingerprints.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Port-Scan-Asbestos-Mapping-via-Service-Penetration-Edge-Spectra-and-An.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Port-Scan-Asbestos-Mapping-via-Service-Penetration-Edge-Spectra-and-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/1-ZOH0Bt_meCE5O35ilkC7pZPjNYzc7JqhficWKNCJk)
- [View Implementation Guide on Arweave](https://arweave.net/dbFKSUAOuqCX2lMFRcw2gRujeQfsLWNZkR_41kYjP6M)

**Suggested Citation:**
> Unpatentable.org (2026). *Port-Scan Asbestos Mapping via Service Penetration Edge Spectra and Anchored Wall Fingerprints.* Defensive Publication Series.
> https://unpatentable.org/innovation/port-scan-asbestos-mapping-via-service-penetration-edge-spectra-and-anchored-wall-fingerprints

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Building Information Modeling",
  "published": "2026-12-20",
  "arweave_main_tx": "1-ZOH0Bt_meCE5O35ilkC7pZPjNYzc7JqhficWKNCJk",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "dbFKSUAOuqCX2lMFRcw2gRujeQfsLWNZkR_41kYjP6M",
  "value_unlocked": "$26B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
