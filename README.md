# Formate-Brine Chevron Vent That Catches Embers on a Wet Film and Powers Its Own Renewal

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Disaster-Resistant Construction](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=disaster-resistant-construction)

---

### Why We Invented This Technology
Docket: open problem #12611 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
This retrofit vent stops embers by adhesion instead of by mesh size. Air zigzags through open 9 mm channels between steel blades clad in a thin wick holding non-drying potassium formate brine. Embers cannot follow the turns, so they strike the film, stick and cool against metal. The same brine is the fuel and electrolyte of a small electrocatalytic cell at the last-wetted point of the blades. Its current must cross exposed film, so it shows that the capture surface is present, and it powers a valve that releases fresh brine when needed. Intumescent strips close the channels against flame. The combination of wide channels, ember capture and self-checking appears new; performance remains to be tested.

## Background & Prior Work
Ember vents today are dry. [BrandGuard](https://www.brandguardvents.com/) uses baffles, fine mesh and an intumescent seal; Vulcan uses honeycomb, mesh and intumescent coating. [WO2009140422A1](https://patents.google.com/patent/WO2009140422A1) describes baffles, mesh or fibrous media and the resulting loss of vent area. [US 2008/0220714](https://www.freepatentsonline.com/y2008/0220714.html) covers vent media with a fireproof ember-trapping layer. None I found uses a renewable wet film.

**Incumbent and margin:** against Vulcan's listed vent, this design should keep about 2.4 times the open area after equal dust fouling.

**Basis:** a 14×6 in. foundation vent has about [41 in² net free area](https://readyfireone.com/ember-resistant-vents/honeycomb-vents) (third-party figure). A 0.5 mm deposit on every edge of 1/8 in. mesh (size assumed) leaves (2.2/3.2)² = 47%, or 19 in². This design: 53 in² × (8.2/9.2) = 47 in². 47 ÷ 19 ≈ 2.4. When clean, the gain is only 1.3 times.

## Competitive Landscape & Strategic Edge
Vulcan, BrandGuard and Embers Out compete on certified dry geometry. BrandGuard's 14×6 in. foundation vent is reported at [23.4 in²](https://readyfireone.com/ember-resistant-vents/baffle-vents), under half this design's calculated area. The shared blind spot is treating an ember as something to be sieved. Sieving ties the opening to the smallest dangerous particle, which is also the size that clogs. Air-filter engineers separated these long ago with oil-wetted impingement filters, but ordinary oil is unacceptable beside a fire, and water dries out. A second blind spot is ageing: I know of no listed vent that tells its owner whether its ember barrier still works. This one does.

## Core Concept
**What electrocatalysis does here.** Electrocatalysis cannot itself stop an ember in the milliseconds it takes to cross a vent. Inertial impact and a wet film do that. Electrocatalysis solves the problem that has kept wet films out of vents: proving the film is there and renewing it for years without wiring or battery changes.

**Blade pack.** For a 14×6 in. (356×152 mm) opening, a cassette with a 340×138 mm throat holds 28 vertical blades of 0.3 mm stainless steel at 12 mm pitch.
- Each blade has two 35 mm legs at +35° and −35° to the airflow, then a 20 mm straight tail. Total depth is about 77 mm, which fits within 2×4 framing.
- Each leg shifts sideways 20 mm, more than the pitch, so there is no straight path through.
- The perpendicular gap is 12 cos 35° − 0.6 = 9.2 mm. Net free area is about 53 in² after a 5% allowance for clips.
- A hood carries a 1/4 in. guard mesh of at least 90 in² gross, so the guard does not limit airflow. The sill slopes outward 10°.

**Film.** Both legs are clad on both faces with a 0.15 mm alkali-resistant glass veil (85% porous, pores below 50 µm) bonded with silicate. This gives 0.54 m² of wick holding about 70 mL. The starting brine by weight is 50% potassium formate, 18% potassium lactate, 1% potassium carbonate (pH 9.5–10.5) and 31% water, with a target viscosity of 20–60 mPa·s. Formate attracts atmospheric water. Lactate is included to suppress crystallization, so that very dry air leaves a tacky syrup instead of loose salt.

**Capture.** An ember's response time is τ = v_t/g, where v_t is its settling speed. It hits the wall when Stk = τU/gap is above about 1.
- A 1 mm char ember (200 kg/m³) has τ ≈ 0.15 s, giving Stk ≈ 33 at 2 m/s.
- A 0.3 mm ember has τ ≈ 0.04 s, giving Stk ≈ 2 at 0.5 m/s.

Dry baffles also cause impacts, but embers can bounce or shatter. On a film, rebound depends on St = 2ρRv/9μ and is suppressed below roughly 10. At 40 mPa·s and 2 m/s, St is about 1 for a 1 mm ember and 6 for a 5 mm ember. At 8 m/s a 5 mm ember reaches about 22 and may rebound once, so the second leg provides another wetted impact.

**Why the hot ember wets.** Char stores and conducts heat poorly. Its thermal effusivity is about 170 W·s½/m²K, against about 1,400 for brine. A 700 °C ember touching 25 °C brine therefore gives an interface near 100 °C, below the concentrated brine's boiling point. An insulating steam layer should not form. A 10 mg ember carries about 9 J, which warms 4 cm² of blade by about 20 °C. Larger embers may keep smoldering, but they are held within noncombustible steel.

**Witness cell.** Two blades each carry a 10 cm² cell at the bottom of the second leg, the last place brine reaches.
- The anode is Pd/C (0.3 mg Pd/cm²) in 5 mm fingers under the wick. The cathode is MnO₂/carbon in fingers on top, open to air.
- The fingers are offset sideways by 2 mm, so ions must travel through exposed film. Electrodes are electrically insulated from the blade.
- Anode: HCOO⁻ + 3OH⁻ → CO₃²⁻ + 2H₂O + 2e⁻. Cathode: O₂ + 2H₂O + 4e⁻ → 4OH⁻.
- No membrane is needed because the cathode catalyst is chosen for low formate activity and the flooded wick limits oxygen reaching the anode.

A thin, dry, washed-out or dust-choked film raises resistance or starves the anode, and the current falls. The reading therefore tests the capture surface itself.

**Dosing.** The hood holds a sealed 1.5 L brine cartridge. A latching three-way valve alternately fills and empties a 40 mL chamber into a perforated tube above the blades. Each cycle can release only one chamber, so a stuck valve cannot drain the cartridge.

**Control steps:**
1. Connect the two cells in series to a boost converter for one hour daily, charging a 1 F supercapacitor.
2. Every six hours, load each cell with 330 Ω for 10 s and record the current, corrected for temperature and humidity against the commissioning curve.
3. If current is below 50% of the expected value and relative humidity (RH) is below 75%, release one dose. Wait two hours and retest.
4. When RH falls through 25%, release one precautionary dose, at most once every 72 hours.
5. After three failed doses in 72 hours, or when stored charge nears its reserve limit, use the reserve to flip a magnetically latched red flag visible from the ground.

**Self-rinsing.** On humid nights the brine absorbs water, thins and drains down the wick, carrying fine dust to an outside drip edge. Dosing waits until the air dries, then replaces the lost salt.

**Flame closure.** Conventional 1 mm expandable-graphite strips line both sides of each straight tail. Expansion of at least 10 times fills the remaining 9.4 mm gap.

**Variants.** Soffit cassettes tilt the blade length about 6° for drainage. A lower-cost version omits the cell and valve and is refilled by hand yearly, but loses self-checking.

## Physics & Logical Feasibility
Published passive Pd/C formate cells reached [5.6 mW/cm² at 25 °C](https://pmc.ncbi.nlm.nih.gov/articles/PMC7699197/) with a membrane. This design assumes about one-hundredth of that: 0.05 mW/cm² over 20 cm² gives 1 mW, or 3.6 J per one-hour daily run. Electronics need about 0.5 J/day and each valve cycle about 0.2 J. At 0.4 V per cell, formate use is only about 4 mg/day; washout, not power, sets cartridge life.

Exposed film can lose its free water within about an hour in hot, dry wind. Capture must therefore work at humidity equilibrium, not depend on freshly added water. The critical assumption is that the brine stays tacky at 5–10% RH. The film adds no lasting moisture to the attic; it exchanges water with passing air in both directions.

## Implementation Readiness & Key Constraints
Estimated programme: 24–30 months and about $1.8 million.
1. **Months 0–5, brine gate:** hold coated blades at 8% RH and 45 °C for 72 hours, and at 95% RH for two weeks. Stop or reformulate if the film sheds crystals or loses tack.
2. **Months 3–9:** ember tests at 0.5–10 m/s, comparing dry and wet blades.
3. **Months 6–14:** witness-cell ageing, dust and lint loading, and pressure-drop tests against 1/16 in. mesh.
4. **Months 12–20:** ASTM E2886 ember and flame tests on new, aged, very dry and brine-depleted units.
5. **Months 18–30:** field trials and state listing.

Key dependencies are uniform brine distribution, Pd stability under dust, and compatibility with nearby metals. Formate can attack zinc, so stainless fasteners and an offset drip edge are required.

## Utility & Purpose
Embers entering attics and crawlspaces start fires where firefighters cannot see them. Owners now choose between coarse mesh that admits embers and fine barriers that restrict drying and need cleaning. This vent targets both hazards through one existing opening. It stays open during ordinary weather, needs no house wiring, and shows a clear warning when service is due. Immediate users include owners of older homes with gable, foundation, dormer or open-eave vents, along with housing authorities, schools and insurers' home-hardening programmes. Because the cassette installs from outside, most jobs should need only removal of the old vent, sealing and screws.

## Potential Applications & Impact
The same blade pack could protect crawlspaces, electrical shelters, barns, telecom huts and building air intakes. The wet chevron could also serve as a spark arrestor for biomass equipment, after separate testing at higher temperatures.

The wider enabling idea is a protective liquid that fuels its own inspection. Passive fire protection is usually checked by eye, or not at all. A witness cell placed at the last-wetted point could verify other salt-based films, such as liquid-desiccant contactors or retardant coatings. If the approach succeeds, vent standards could begin to test aged and dust-loaded products, not only new ones. That would reward designs that still work a decade after installation.

## Market/Adoption Feasibility (If Applicable)
Estimated volume parts and assembly cost is $27: steel $9, brine $3, valve and electronics $7, cells $1.50, wick and intumescent $2.50, assembly $4. A retail price near $75 would match one [undated Vulcan listing at $74.99](https://craftbedrooms.com/mhn56vtu/vulcan-fire-resistant-eave-vent), so purchase price is not the main advantage. Greater retained area may reduce the number of vents needed. At an estimated ten doses a year, a cartridge lasts about 3.7 years and holds roughly $3 of brine. The hand-refilled version could cost about $15 to make. Open publication permits local sheet-metal production, although each manufacturer would still need its own listing.

## Risk & Counterarguments
The strongest objection is maintenance: a neglected unit becomes a dry chevron with weaker ember retention. The red flag, external cartridge and brine-depleted E2886 test address this but do not remove it. Foggy coasts may wash out salt faster than estimated. Lint and spider webs may need hosing off. Formate and lactate are organic and could release roughly 0.35 MJ, including some CO and hydrogen, if the whole film decomposed; flame tests must include a full charge. Potassium can also promote char smoldering, so retention, not instant extinction, is the claim. Runoff is biodegradable but needs local environmental review. No installer should claim code compliance before listing.

## Open Questions & Future Research Directions
Which formate-to-lactate ratio stays tacky at 5% RH yet drains at 80%? How does current relate to measured ember retention, and is 50% the right dosing threshold? Can iron-nitrogen-carbon cathodes or lower Pd loading survive ten years of dust? Do wasps and mud daubers avoid the wet blades, as expected, or merely nest in the hood? Tests should also establish retention for flat bark flakes, piles of embers and gusts above 8 m/s. Further work could add a small catch tray that reconcentrates drained brine, develop a ridge-vent shape, and measure seasonal attic moisture beside a conventional vent under the same roof.

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis with a new central mechanism. The closest vent art found is [US 2008/0220714](https://www.freepatentsonline.com/y2008/0220714.html), which traps embers in coated media, and [WO2009140422A1](https://patents.google.com/patent/WO2009140422A1), which uses baffles. The closest cell art is [US20130236809A1](https://patents.google.com/patent/US20130236809A1/en), covering formate-fuelled cells. Chevron mist eliminators and viscous filters are also known. What appears new is a non-drying formate film that serves as ember adhesive, fuel and electrolyte at once, with cell current forced through the exposed capture film to verify it and trigger its renewal. Three searches cannot prove absence; a professional patentability search remains advisable.

## References & Prior Art Checks
- [US 9,822,532](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9822532), gable vent blocking fire and rain.
- [Direct formate fuel cell review](https://ira.lib.polyu.edu.hk/bitstream/10397/61374/1/ME-0992_An_Direct_Formate_Fuel.pdf), including membraneless cells.
- [US20120148931A1](https://patents.google.com/patent/US20120148931), self-pumping membraneless fuel cell.
- Recalled, not searched: ASTM E2886; California Chapter 7A; Manzello et al. (NIST) firebrand studies; viscous impingement filters; chevron mist eliminators; formate liquid desiccants.

Search findings come from result excerpts, not full documents.

**Prior art searched:**
1. "patent ember resistant vent wet or tacky film coated louver baffle captures embers hygroscopic liquid fire retardant attic vent". Used: US 2008/0220714, WO2009140422A1, US 9,822,532, BrandGuard.
2. "ASTM E2886 listed ember flame vent 14x6 gable net free area square inches price Vulcan Vent Brandguard Embers Out". Used: readyfireone.com pages for Vulcan and BrandGuard; craftbedrooms.com price (low-quality source).
3. "direct formate fuel cell membraneless potassium formate deliquescent brine self-powered sensor palladium anode air cathode". Used: PMC7699197, US20130236809A1, US20120148931A1, PolyU review.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/formate-brine-chevron-vent-that-catches-embers-on-a-wet-film-and-powers-its-own-renewal)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-formate-brine-chevron-vent-that-catches-embers-on-a-wet-film-and-powers-its-own-renewal)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-formate-brine-chevron-vent-that-catches-embers-on-a-wet-film-and-powers-its-own-renewal)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Formate-Brine-Chevron-Vent-That-Catches-Embers-on-a-Wet-Film-and-Powers-Its-Own-Renewal.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Formate-Brine-Chevron-Vent-That-Catches-Embers-on-a-Wet-Film-and-Power.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Formate-Brine-Chevron-Vent-That-Catches-Embers-on-a-Wet-Film-and-Pow.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/BnPvwIpdp75n1yQipMErayJZQgd8P037WNKJWorlKrA)
- [View Implementation Guide on Arweave](https://arweave.net/Q7nCwa6y9cULj-KIMEf_SKpTO4pajmqO7kyO1rNHPNE)

**Suggested Citation:**
> Unpatentable.org (2026). *Formate-Brine Chevron Vent That Catches Embers on a Wet Film and Powers Its Own Renewal.* Defensive Publication Series.
> https://unpatentable.org/innovation/formate-brine-chevron-vent-that-catches-embers-on-a-wet-film-and-powers-its-own-renewal

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Disaster-Resistant Construction",
  "published": "2026-12-30",
  "arweave_main_tx": "BnPvwIpdp75n1yQipMErayJZQgd8P037WNKJWorlKrA",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Q7nCwa6y9cULj-KIMEf_SKpTO4pajmqO7kyO1rNHPNE",
  "value_unlocked": "$1.1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
