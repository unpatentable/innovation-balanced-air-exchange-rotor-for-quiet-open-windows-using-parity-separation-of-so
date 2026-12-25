# Balanced Air-Exchange Rotor for Quiet Open Windows Using Parity Separation of Sound and Breeze

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Metamaterials](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=metamaterials)

---

### Why We Invented This Technology
An ordinary open window lets in street noise along with fresh air, so people on busy roads choose each night between a stuffy, hot room and broken sleep. Those hit hardest have no air conditioning or mechanical ventilation: renters, shift workers, children, older people and families in dense, hot cities. In the EU alone, road traffic exposed about 90 million people to noise above the reporting threshold in 2022 ([EEA](https://www.eea.europa.eu/en/analysis/publications/sustainability-of-europes-mobility-systems-2025/transport-noise)), and harm begins below that level. The worldwide total is probably several hundred million to a billion, which is our estimate, not a measured count. For most people the harm is moderate but nightly: lost sleep, stale air and overheating, with long-term noise exposure also linked to heart disease. If nothing changes, people keep paying in poor sleep, or in air conditioning costs if they can afford it. Ventilated metamaterial windows already work in the lab, so the unmet need is a cheap, thin insert that fits existing windows, keeps the breeze and blocks the low-frequency rumble of real traffic.

### The Innovation
## Abstract
A closed bedroom with one open window has almost no net airflow: equal volumes enter and leave. Low-frequency noise is the opposite, pushing net volume through the gap in unison. This disclosure exploits that difference. A transparent, cup-vaned rotor fills the window gap like a small horizontal revolving door. Uniform pressure, including traffic rumble, produces equal and opposite torques, so the rotor does not respond. Façade breezes and indoor-outdoor buoyancy act unevenly and turn it, ferrying air both ways in compartments. No open acoustic path ever exists. It needs no power, tuning or electronics. Calculated attenuation is about 16–18 dB at 100–500 Hz, with a conservative installed target of 10–12 dB. All performance figures are estimates requiring testing.

## Background & Prior Work
Plenum windows offset two panes to form a noise-reducing air path, but usually require window replacement. Ventilated metamaterial panels keep holes open and add resonators. One published [window panel](https://www.sciencedirect.com/science/article/abs/pii/S0003682X1930845X) reports 18 dB peak transmission loss with 45% open area, but in a narrow band near 460 Hz. A [membrane metasurface](https://pubs.aip.org/asa/jel/article-pdf/doi/10.1121/10.0020133/18057521/073602_1_10.0020133.pdf) covers lower frequencies at roughly 5 dB broadband.

The closest mechanical ancestor is the revolving door (Van Kannel, 1888, from recall), which limits draughts while people push through. Rotary airlock feeders similarly move solids between pressures. [Wind-driven rotor ventilators](https://patents.google.com/patent/US20140323033A1/en) extract air through an open throat. None of these, as far as I found, uses a pressure-balanced, self-turning compartment rotor to separate bidirectional room ventilation from sound. Here, the air exchange that revolving doors treat as a loss becomes the product.

## Competitive Landscape & Strategic Edge
Competitors include acoustic trickle vents, plenum windows, powered ventilation units, foam-lined inserts and metamaterial panels. Trickle vents are quiet but pass little air. Powered units need electricity and add fan noise. Foam is weak at 100–500 Hz unless thick, and resonators cover limited bands. The shared blind spot is the assumption that ventilation requires a continuously open hole, leaving designers to silence that hole. Inverting this assumption removes the hole entirely. The rotor's attenuation comes from narrow clearances and stiff vanes, so it is broadband and has no resonators to detune. Its strategic edge is simplicity: one moving part, commodity plastic sheet, and no lease-breaking modifications.

## Core Concept
**Governing principle.** Consider the pressure difference across a gap as two parts. The *even* part is uniform over the aperture, drives net volume flow, and describes low-frequency sound because the wavelength (0.69 m at 500 Hz, 3.4 m at 100 Hz) greatly exceeds the gap height. The *odd* part has opposite signs at top and bottom, and drives exchange with zero net flow. A single-opening room ventilates mainly through exchange. The device therefore acts as a common-mode choke for air: it blocks the even part and passes the odd part. The rotor mediates phase transfer much as a phase-transfer catalyst does. Its compartments shuttle cargo between "loud" and "quiet" phases that never touch. Digital preservation supplies the same logic as an air-gapped vault, where content crosses on a carrier but no live connection exists.

**Primary embodiment.** The insert sits under a raised sash, with its axis horizontal and parallel to the sill. Reference dimensions are:

- **Rotor:** diameter 200 mm (range 160–240 mm), length W = 0.7 m, tip radius r_t = 100 mm, hub radius r_h = 15 mm.
- **Vanes:** six, at 60° spacing, of 4 mm twin-wall polycarbonate (about 0.8 kg/m²), curved to roughly 80 mm radius with flutes parallel to the axis.
- **Bulkheads:** seven clear 2 mm discs, including the ends, spaced 117 mm apart.
- **Casing:** fixed 4 mm clear polycarbonate arcs, 75° each, at top and bottom, leaving 105° openings indoors and outdoors.
- **Clearance:** 1.0 mm (range 0.8–1.5 mm) beneath a 15 mm-wide foot on every vane tip. End discs run in recessed labyrinth grooves.
- **Bearings:** two unsealed miniature ball bearings, one axially floating to absorb thermal expansion. Total friction is at most 0.1 mN·m for a rotor of about 1 kg.
- **Fit:** telescoping side panels, compression foam and a sash clamp. Guards on both faces exclude fingers, with coarse insect mesh outside.

Because the 75° arcs exceed the 60° vane pitch, at least one vane always occupies each arc. No rotor angle provides an open path.

**Pressure balance.** Uniform pressure difference Δp on a vane spanning hub to tip creates torque

T = Δp·W·(r_t² − r_h²)/2.

This depends only on the end radii, not on vane curvature. The top and bottom arcs therefore generate equal, opposite torques and cancel. Curvature can be chosen freely to catch wind without upsetting the balance. This is the key non-obvious feature: *static* pressure cancels exactly in the ideal geometry, while *dynamic* pressure from moving air does not. Balance also prevents steady wind pressure from racing the rotor. Any acoustic torque left by manufacturing asymmetry is resisted by rotor inertia.

**Drive.** The cups work like a half-shrouded Savonius rotor, with their concave faces trailing. Vertical components of façade airflow in either direction push harder on concave than convex faces, giving one preferred rotation. The orientation makes bottom vanes travel indoors and top vanes outdoors, matching cool air entering low and warm air leaving high. With an assumed torque coefficient of 0.15, a local 0.5 m/s cross-axis breeze gives about 0.3 mN·m, roughly three times the friction limit. Buoyancy at a 10 K temperature difference adds about 0.16 mN·m, but only 0.08 mN·m at 5 K. Wind is therefore the main driver, and buoyancy alone may not start the rotor on mild nights. For side-opening windows, a vertical-axis version catches horizontal façade wind but gives up buoyancy drive.

**Airflow.** Gross displacement is π(r_t² − r_h²)W = 21.5 L per revolution in each direction. Assuming 50% flushing, useful exchange is about 10.7 L per revolution, or 5.4 L/s each way at 30 rpm. The de Gids–Phaff single-sided ventilation correlation gives about 8.4 L/s for a plain 0.2 × 0.7 m gap at 1 m/s wind and 5 K. The design thus retains about 64% *while turning at 30 rpm*. A small magnet facing an aluminium ring provides eddy-current drag proportional to speed, set to limit normal operation to about 60 rpm. Sliding the magnet adjusts airflow, and a latch parks the rotor.

**Sound attenuation.** Sound must squeeze through the clearances or bend the vanes. The leak area S is about 1.7 × 10⁻³ m² and its effective length ℓ is about 18 mm, giving acoustic mass ρℓ/S ≈ 12.7 kg/m⁴. At 200 Hz the leak path has an impedance magnitude of about 18,000 Pa·s/m³, against roughly 2,750 for the plain gap. Insertion loss is then

IL ≈ 20 log₁₀(18,000/2,750) ≈ 16 dB.

The same calculation gives about 18 dB at 100 Hz and, including vane flexing, about 17 dB at 500 Hz. Widening the clearance to 1.5 mm costs about 2 dB at 200 Hz. The bulkheads are essential: without them, a 0.8 kg/m² vane cantilevered from the hub would resonate near 145 Hz, inside the noise band. Clamped between bulkheads, its estimated first resonance is about 650 Hz.

**Assembly and fixity check.** (1) Thermoform the vanes and bond them into slotted bulkheads. (2) Balance statically with trim screws until the rotor rests at any angle. (3) Fit the casing and verify clearance with a feeler gauge. (4) Spin the rotor and time its slowdown between two marked speeds with the magnet retracted, then print that time on the frame. As with a checksum in digital preservation, users can later repeat the flick test. A shorter time reveals dirt, rubbing or bearing wear.

**Optional embodiments.** Low-friction pile seals or two rotors in series could increase attenuation, but the added friction or flow resistance may stall the device in light wind.

## Physics & Logical Feasibility
No energy is created: wind and buoyancy supply the sub-milliwatt to milliwatt shaft power. Volume balances because each revolution carries equal gross volumes in and out. Tip speed is about 0.3 m/s at 30 rpm, so aerodynamic noise should be low, and vane passage occurs at 3 Hz. Clearance area should remain nearly constant with angle to avoid audible modulation.

Critical assumptions are 50% flushing, the 0.15 torque coefficient, clearance retention, and good perimeter sealing. The parity argument is a long-wavelength approximation that weakens as frequency rises. The device also blocks net cross-ventilation when an interior door is open, so its airflow claim applies to closed, single-sided rooms. In still air it stalls, leaving only leakage ventilation.

## Implementation Readiness & Key Constraints
Estimated readiness is concept stage, using mature components. The following schedule is for a human engineering team:

- **Months 0–6:** build bench rotors; measure friction, starting wind speed and tracer-gas flushing.
- **Months 6–12:** measure insertion loss in 100–500 Hz one-third-octave bands using ISO 10140 methods, against a plain gap.
- **Months 12–24:** run occupied-bedroom trials recording pillow noise, CO₂ and rotor stoppage.
- **Months 24–36:** complete tooling, durability testing and certification.

Go/no-go thresholds are at least 10 dB average insertion loss, at least 60% of plain-gap exchange at 1 m/s wind, and starting below 0.5 m/s local breeze. The hardest constraints are holding a 1 mm clearance across 0.7 m, keeping balance as dust accumulates, and limiting depth. The 200 mm rotor projects about 50 mm on each side of a 100 mm frame, so it is compact rather than panel-thin.

## Utility & Purpose
The insert targets people who must choose between stuffy quiet and noisy fresh air. Once installed, it can remain in place overnight, removing the repeated opening, closing and readjusting described in the brief. If one billion people each recovered 30 seconds daily, that would total about 8.3 million hours per day, using the brief's population estimate. Sleep benefits could matter more but need clinical measurement. Immediate beneficiaries include renters, shift workers, students and families beside busy roads. Schools, hostels and clinics with openable windows could also benefit. Clear polycarbonate preserves most daylight through the occupied gap, while the existing glazing remains unchanged.

## Potential Applications & Impact
The same principle suits any enclosure needing gas exchange without a direct sound path. Examples include generator housings, workshop partitions, animal shelters, meeting pods and equipment cabinets, with vane materials and temperature limits adjusted accordingly. Short rotors could be mounted side by side for wide windows.

The broader contribution is a design rule: separate transport from noise by *spatial symmetry*, rather than by frequency or absorption. This could prompt a class of "mode-selective" ventilation elements and give metamaterial researchers a non-resonant benchmark. It also encourages ventilation standards to distinguish net flow from exchange flow. If field trials succeed, low-cost retrofits could complement traffic-noise reduction, although they should never excuse neglecting noise at its source.

## Market/Adoption Feasibility (If Applicable)
Estimated volume manufacturing cost is $25–45, supporting a possible $70–120 retail price. These are engineering estimates, not quotations. Development through certification might cost $3–6 million, far below the $1 billion ceiling. Extrusion, thermoforming, laser cutting and miniature bearings are mature, so local workshops could produce early versions. A few rotor lengths with telescoping side panels would cover many sash windows, while vertical units would serve sliding windows. Adoption barriers are appearance, depth, window diversity and consumer scepticism about moving parts. Independent test labels showing insertion loss *and* airflow, plus housing-association or airport-noise programmes, would help build trust.

## Risk & Counterarguments
The strongest objection is calm-night stalling: ventilation could fall sharply when wind and temperature differences are small. The product must therefore show rotation clearly and must not replace ventilation required for combustion appliances or by building codes. Dust, insects, ice or frame distortion may cause rubbing, and guards will reduce driving torque. Weak glazing or poor seals may let flanking noise dominate. Rain needs a sloped, drained outer sill. Installation must preserve fire escape, child fall protection and window security, with a tool-free indoor release where egress applies. The insert does not filter pollution. Revolving-door precedent may also prompt obviousness arguments, making precise disclosure important.

## Open Questions & Future Research Directions
Key questions are how completely curved compartments flush, how often real façades provide enough cross-axis airflow, and whether slight leakage modulation is perceptible during sleep. Researchers should map vane number, curvature, arc angle and clearance against insertion loss, starting torque and exchange. Tests should compare balanced and deliberately unbalanced rotors to isolate the parity effect. Further work could explore shallow stacked rotors, dust-shedding coatings, recycled polymers and bulkheads that recover heat between opposing air streams. Oblique incidence above 500 Hz needs numerical modelling because sound pressure then varies across the aperture. Long-term trials should correlate coast-down time with acoustic and ventilation performance.

## Novelty Threshold Justification
**Classification: Medium Novelty, with a new central mechanism relative to the art found.** The closest functional art is the static [ventilated window panel](https://www.sciencedirect.com/science/article/abs/pii/S0003682X1930845X). The closest wind-driven art found is the [rotor ventilator](https://patents.google.com/patent/US20140323033A1/en), and the closest structural ancestor is the revolving door. New here is the combination of torque cancellation under uniform acoustic pressure, curved vanes that preserve this cancellation while harvesting breeze, permanently occupied sealing arcs, and bulkhead spacing that places vane resonance above the target band. Together they convert zero-net room exchange into acoustically closed ventilation. The searches were limited and excerpt-based, so they do not prove absolute novelty.

## References & Prior Art Checks
- [Ventilated metamaterial window panels](https://www.sciencedirect.com/science/article/abs/pii/S0003682X1930845X)
- [Membrane metasurface, JASA Express Letters, 2023](https://pubs.aip.org/asa/jel/article-pdf/doi/10.1121/10.0020133/18057521/073602_1_10.0020133.pdf)
- [Ultra-open ventilated absorbers](https://arxiv.org/pdf/1911.05969)
- [US20140323033A1, rotor ventilator](https://patents.google.com/patent/US20140323033A1/en)
- From recall: Van Kannel revolving door patent, US 387,571 (1888); de Gids and Phaff single-sided ventilation correlation (1982); ISO 10140.

**Prior art searched:** Three searches were run and reviewed as excerpts, not full documents. The tool reported shortening queries 2 and 3, including dropping "rotating/rotor" from query 3.

1. Query: `patent window ventilator sound insulating rotary vane rotor "revolving door" principle compartments transfer air outside to inside block noise wind-driven no power`
   - Top results: [US20140323033A1](https://patents.google.com/patent/US20140323033A1/en), [CN120719899A](https://eureka.patsnap.com/patent/CN120719899A) (ventilated active-noise window), [US2509733A](https://patents.google.com/patent/US2509733). No compartment-rotor match appeared.
2. Query: `rotary airlock vane rotor natural ventilation opening noise reduction balanced air exchange single-sided room acoustic insulation rotating drum ventilator patent`
   - Top results: [US20060201174A1](https://patents.google.com/patent/US20060201174A1/en) (rotating vane blend door), [US4692091A](https://patents.google.com/patent/US4692091A/en) (low-noise fan). No direct match appeared.
3. Query: `ventilated acoustic metamaterial window low frequency 100-500 Hz traffic noise passive airflow ultra-open silencer rotating OR rotor natural ventilation window insert`
   - Top results: the three acoustic papers listed above and a [2020 review](https://www.mdpi.com/2073-4352/10/8/686). All designs described were static.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/balanced-air-exchange-rotor-for-quiet-open-windows-using-parity-separation-of-sound-and-breeze)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-balanced-air-exchange-rotor-for-quiet-open-windows-using-parity-separation-of-sound-and-breeze)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-balanced-air-exchange-rotor-for-quiet-open-windows-using-parity-separation-of-sound-and-breeze)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Balanced-Air-Exchange-Rotor-for-Quiet-Open-Windows-Using-Parity-Separation-of-Sound-and-Breeze.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Balanced-Air-Exchange-Rotor-for-Quiet-Open-Windows-Using-Parity-Separa.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Balanced-Air-Exchange-Rotor-for-Quiet-Open-Windows-Using-Parity-Sepa.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/BAQGo6AXyGqW2BvesuLcDusuTETr3Fzq0ITqRTRIMNQ)
- [View Implementation Guide on Arweave](https://arweave.net/640g73T-JLeRYugF4lyzP96UJEySu4WT1zj9Op2v55U)

**Suggested Citation:**
> Unpatentable.org (2026). *Balanced Air-Exchange Rotor for Quiet Open Windows Using Parity Separation of Sound and Breeze.* Defensive Publication Series.
> https://unpatentable.org/innovation/balanced-air-exchange-rotor-for-quiet-open-windows-using-parity-separation-of-sound-and-breeze

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Metamaterials",
  "published": "2026-12-25",
  "arweave_main_tx": "BAQGo6AXyGqW2BvesuLcDusuTETr3Fzq0ITqRTRIMNQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "640g73T-JLeRYugF4lyzP96UJEySu4WT1zj9Op2v55U",
  "value_unlocked": "$1.1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
