# CMIP7 overview paper (Dunne et al., 2025, GMD): extraction notes

Source read in full: `papers/Dunneetal26GMD.txt` (pdftotext -layout), with Figs. 2 and 3 checked against the PDF (pp. 7 and 16 of the PDF = journal pp. 6677 and 6686).
Page numbers below are journal page numbers. Quotes are verbatim, with line-break hyphenation rejoined. "INFERENCE" marks anything not stated in the paper. "Not found" means I searched the full text and the paper does not say it.

Note: the file name says "Dunneetal26" but the paper is dated 2025 (published 1 October 2025). The talk author (P. J. Durack) is co-author no. 8.

---

## A. Bibliographic facts

- **Title (exact):** "An evolving Coupled Model Intercomparison Project phase 7 (CMIP7) and Fast Track in support of future climate assessment"
- **Running head:** "J. P. Dunne et al.: An evolving CMIP7 and Fast Track in support of future climate assessment"
- **Journal:** Geoscientific Model Development (Geosci. Model Dev.), **18, 6671–6700, 2025**. Paper type: "Model experiment description paper".
- **DOI:** https://doi.org/10.5194/gmd-18-6671-2025
- **Dates (p. 6671):** "Received: 9 December 2024 – Discussion started: 20 December 2024. Revised: 20 June 2025 – Accepted: 2 July 2025 – Published: 1 October 2025"
- **Licence (p. 6671):** "© Author(s) 2025. This work is distributed under the Creative Commons Attribution 4.0 License." Published by Copernicus Publications on behalf of the European Geosciences Union.
- **Correspondence:** John P. Dunne (john.dunne@noaa.gov)
- **Authors (19) and affiliations (p. 6671):**
  1. John P. Dunne — NOAA/OAR/Geophysical Fluid Dynamics Laboratory, Princeton, NJ, USA
  2. Helene T. Hewitt — Met Office Hadley Centre, Exeter, UK
  3. Julie M. Arblaster — School of Earth, Atmosphere and Environment, Monash University, Monash, Australia
  4. Frédéric Bonou — Laboratory of Physics and Applications (LPA), National University of Sciences, Technology, Engineering and Mathematics of Abomey (UNSTIM), Abomey, Benin
  5. Olivier Boucher — Institut Pierre-Simon Laplace, Sorbonne Université/CNRS, Paris, France
  6. Tereza Cavazos — Center for Scientific Research and Higher Education of Ensenada (CICESE), Ensenada, Baja California, Mexico
  7. Beth Dingley — CMIP International Project Office, ECSAT, Harwell Science & Innovation Campus, Didcot, UK
  8. Paul J. Durack — PCMDI, Lawrence Livermore National Laboratory, Livermore, CA, USA
  9. Birgit Hassler — Deutsches Zentrum für Luft- und Raumfahrt (DLR), Institut für Physik der Atmosphäre, Oberpfaffenhofen, Germany
  10. Martin Juckes — Department of Physics, University of Oxford, and UKRI STFC, Oxford, UK
  11. Tomoki Miyakawa — Atmosphere and Ocean Research Institute, the University of Tokyo, Kashiwa, Japan
  12. Matt Mizielinski — Met Office Hadley Centre, Exeter, UK
  13. Vaishali Naik — NOAA/OAR/GFDL, Princeton, NJ, USA
  14. Zebedee Nicholls — Climate Resource, Berlin, Germany; Energy, Climate and Environment Program, IIASA, Laxenburg, Austria; School of Geography, Earth and Atmospheric Sciences, the University of Melbourne, Australia
  15. Eleanor O'Rourke — CMIP International Project Office, ECSAT, Harwell, Didcot, UK
  16. Robert Pincus — Lamont-Doherty Earth Observatory, Columbia University, Palisades, NY, USA
  17. Benjamin M. Sanderson — CICERO, Oslo, Norway
  18. Isla R. Simpson — NSF National Center for Atmospheric Research, Boulder, Colorado, USA
  19. Karl E. Taylor — PCMDI, Lawrence Livermore National Laboratory, Livermore, CA, USA
- INFERENCE: author affiliations span 9 countries (USA, UK, Australia, Benin, France, Mexico, Germany/Austria, Japan, Norway = 10 if Austria counted separately). The paper does not make this count.
- **Author contributions (p. 6693):** "JPD prepared the paper with contributions from all the co-authors."
- **Review (p. 6693):** "This paper was edited by Lele Shu and reviewed by Chris Jones, Fang Zhao, and one anonymous referee."
- The paper never states the authors' roles (no "chair", "co-chair", "director" anywhere in the text). See section E.

---

## B. What CMIP7 is

### Definition of CMIP
- p. 6672: "The Coupled Model Intercomparison Project (CMIP) is an international research activity that develops coordinated experimental protocols within the World Climate Research Programme (WCRP) for global coupled atmosphere–ocean–land–ice climate and Earth system models (ESMs) and facilitates the distribution and interpretation of simulation output."
- Abstract, p. 6671: "The Coupled Model Intercomparison Project (CMIP) coordinates community-based efforts to answer key and timely climate science questions, facilitate delivery of relevant multi-model simulations through shared infrastructure, and support national and international climate assessments."
- Abstract, p. 6671: "Generations of CMIP have evolved through extensive community engagement from punctuated phasing into more continuous support for the design of experimental protocols, infrastructure for data publication and access, and public delivery of climate information."

### Four roles of CMIP (p. 6672)
- "The CMIP protocols and resulting ensemble archive thus serve at least four roles: testing, evaluating, and comparing coupled models; scientific inquiry across a range of idealizations; exploration of plausible futures for climate attribution, downscaling, and impact contributions to climate services; and policy-relevant assessment of mitigation and adaptation options."

### Goals of CMIP7 (p. 6673)
- "The goals of CMIP7 are thus to (1) continue the rich diversity of multi-scale research built in CMIP6, (2) enable episodic and punctuated participation and intercomparison, and (3) facilitate more sustained participation with continuous and responsive support."
- "Changes to the protocol and organization address community concerns by reducing contributor burdens of simulation and data provisioning, facilitating more nimble community-driven MIPs, and better supporting research, assessment, and service."

### Four guiding research questions (Sect. 2, pp. 6674–6676)
1. "Patterns of sea surface change: how will tropical ocean temperature patterns co-evolve with those at higher latitudes?" (2.1, p. 6674)
2. "Changing weather: how will dangerous weather patterns evolve?" (2.2, p. 6674)
3. "Water–carbon–climate nexus: how will Earth respond to human efforts to manage the carbon cycle?" (2.3, p. 6675)
4. "Tipping points: what are the risks of triggering irreversible changes across possible climate trajectories?" (2.4, p. 6675)
- Origin, p. 6674: "Four questions emerged during initial planning for CMIP7 as areas in which a new ensemble of ESM simulations holds promise for substantial progress through the comprehensive community engagement and wide range of modeling approaches only CMIP can deliver. These questions are ... consistent with but narrower than the WCRP 2019–2028 science objectives described above – as a synthesis by the CMIP panel based on a subset of experiments proposed by the broader community".
- p. 6674: underlying themes include "the opportunity to confront the modeled representation of historical trends with the 7 years of further observational record obtained since CMIP6, enhanced capabilities in modeling coupled carbon–chemistry–climate systems, and targeted experimental designs that leverage the multiverse of modeling tools".
- Wording inconsistency inside the paper: Summary (p. 6688) lists them as "(1) patterns of sea surface warming, (2) changing extremes, (3) The water–carbon–climate nexus, and (4) tipping points". Fig. 3's legend calls the fourth "Points of no return/ratcheting".
- WCRP objectives supported (p. 6672): "CMIP supports the WCRP 2019–2028 science objectives of "fundamental understanding of the climate system", "prediction of near-term evolution of the climate system", "long-term response of the climate system", and "bridging climate science and society.""

### Structure (Sect. 3, p. 6676; Fig. 2, p. 6677)
- Three classes of simulation, p. 6676: "The CMIP7 protocol responds to these experiences by more clearly distinguishing among simulations intended to (1) systematically characterize model behavior and provide robust control simulations for a wide range of sensitivity studies, (2) establish ranges for future climate change under different emissions trajectories, and (3) target high-priority scientific questions (Sect. 2). To this end, the mandatory DECK is modestly expanded, community-driven and scientifically motivated MIPs are supported more broadly but encouraged to run on self-determined timelines, and assessments are supported by identifying and prioritizing a sub-selection of simulations drawn from the MIPs of particular relevance to informing such reports (Fig. 2)."
- Fig. 2 caption (p. 6677): "Schematic of the evolving CMIP design into an even more continuous approach with a continued DECK, regular updates and extensions of forcings, targeted "Fast Track" experiment sets starting with the "Assessment Fast Track", and CMIP infrastructure, standards, and tools also supporting ongoing science activities through community MIPs."
  - Fig. 2 graphic (checked in PDF): four streams along a "Time" axis: "Forcings", "DECK", "Fast Tracks", "Community MIPs". The Fast Tracks stream shows "Assessment Fast Track" then "Future Fast Track 1", "Future Fast Track 2", "Future Fast Track 3", aligned on the right-hand axis with "IPCC AR7", "GST33", "Crisis X", "GST38" respectively. These labels are not defined or discussed in the text. (INFERENCE: GST = UNFCCC Global Stocktake, 2033 and 2038.)

**DECK (mandatory; "entry card")**
- p. 6676: "CMIP6 introduced a set of mandatory baseline experiments aimed at the Diagnosis, Evaluation and Characterization of Klima (German for "climate"), all of which were performed for CMIP5 and prior iterations of CMIP (Eyring et al., 2016) and serve as the nominal CMIP "entry card" for participation."
- pp. 6676–6677: "The CMIP7 DECK is based on the same experiments (Table 1, short names in italics) but is expanded modestly by adding (a) the historical simulation, (b) a small set of "fixed-SST" experiments to characterize effective radiative forcing, and (c) an expanded protocol to facilitate participation with ESMs that close the carbon budget and are capable of running with interactive CO2 forced by emissions (including positive, zero, and negative scenarios) in addition to prescribed concentrations."
- p. 6677: ERF experiments' priority raised "from being "strongly encouraged" in CMIP6 to mandatory in CMIP7". "These three atmosphere-only experiments with fixed model-specific pre-industrial SST and sea ice concentration (SIC) fields are added to the DECK following protocols developed for CMIP6 by the Radiative Forcing Model Intercomparison Project".
- p. 6677: "The abrupt-4xCO2 experimental protocol is further modified to recommend extending the simulation out to 300 years".
- p. 6677: "One change in CMIP7 is the explicit recommendation that modeling centers provide at least 100 years of pre-industrial control (piControl) and/or esm-piControl from before the corresponding branching points".
- p. 6677: "While any size of ensemble is acceptable to meet the mandatory DECK compliance for submission to the Earth System Grid Federation (ESGF), submission of multiple ensemble members of historical and/or esm-hist simulations is highly encouraged".
- Table 1 (p. 6678) rows, 8 experiment entries: amip (AGCM) 1979–2021; piControl and/or esm-piControl (years 1–400+); abrupt-4xCO2 (300+; "(1000)" also appears in the end-year cell); 1pctCO2 (150 years); historical and/or esm-hist (1850–2021); piClim-Control (AGCM, 30 yr); piClim-anthro (AGCM, 30 yr); piClim-4xCO2 (AGCM, 30 yr).
- Emissions-driven emphasis, p. 6679: "the CMIP7 protocol has been re-designed to encourage participation with models driven by CO2 emissions as well as specified CO2 concentrations."
- Spelling inconsistency in the paper: "Diagnostics, Evaluation and Characterization of Klima" (pp. 6674, 6676) vs "Diagnosis, Evaluation and Characterization of Klima" (Sect. 3.1 heading and text, p. 6676).

**Community MIPs (Sect. 3.3, p. 6680)**
- "CMIP6 supported broad community engagement by soliciting proposals from self-organized MIPs, many of which had long histories. A total of 22 MIPs were eventually endorsed ... and contributed to the CMIP6 request for data. As noted above, this centralized approach required synchronization of the diverse ensemble of MIP activities with forcing provision and data request harmonization on a single timeline."
- "Instead of endorsing entire MIPs as was done in CMIP6, CMIP7 is instead drawing on existing community MIP experiments to assemble compact, targeted ESGF collections of both the mandatory DECK and optional endorsed "fast track" simulations to address specific needs. This change is intended to reduce the burden on modeling centers and community MIPs to deliver experimental designs and simulations on any single timeline."
- "A broad spectrum of modes is available for community MIPs, which may be tightly coupled to CMIP7, for example submitting standardized data to the ESGF, or less tightly constrained by but compatible with projects perhaps reusing standards or protocols or activities which operate completely independently such as nationally and regionally supported research projects outside the auspices of WCRP. In the absence of centralized endorsement and harmonization of individual MIPs, the CMIP panel and CMIP IPO play a community service role. This includes encouraging best practices in effective experimental design and execution through registration and offering guidelines on how best to develop and run MIPs to conform with CMIP practices in Appendix B."

**Assessment Fast Track (AFT)**: see section C.

**Sustained / continuous mode**: see sections D and I.

### How CMIP7 differs from CMIP6 (summary of stated differences)
- Summary, p. 6688: "CMIP7 continues the pattern of evolution and adaptation building from CMIP6, keeping minimal requirements of DECK and flexibility of infrastructure but switching from endorsing a broadly unconstrained suite of MIPs in favor of only a targeted set of experiments."
- Abstract, p. 6671: "Key CMIP7 advances include an expansion of baseline experiments, a focus on CO2-emissions-driven experiments, sustained support for community MIPs, periodic updating of historical forcings and diagnostics requests, and a collection of prioritized experiments, or the "Assessment Fast Track", drawn from community MIPs to support climate research, assessment, and service goals across prediction and projection, characterization, attribution, and process understanding."
- p. 6687: "The process leading to the CMIP7 experimental design differs substantially from past iterations of CMIP." (IPO, task teams; see E.)
- Historical period ends 2021 (CMIP6: 2014). p. 6679: "The end of the historical period for CMIP7 is 2021, driven by increased uncertainty in more recent estimates of the emission of short-lived climate forcers." p. 6686 implies CMIP6 historical ended 2014: "the opportunity to examine model response to historical forcings between 2015–2021 as opposed to the projected forcings used in CMIP6."
- New scenarios (p. 6682): H, M, ML, L, VLHO, VLLO replacing SSP-RCP labels (see H).
- Living documents (p. 6676): "the current (and all previous) versions, and the differences between them, will be made available as living documents through the CMIP website".
- No pre-selection of models (Appendix C, p. 6692): "The final design, however, does not include a pre-selection of models."

### Timeline with dates
What the paper gives:
- CMIP IPO established 2020 (p. 6687).
- Data request releases: "version 1.0 in November 2024 ... version 1.1 in January 2025, and version 1.2 in April 2025" (p. 6688).
- Forcings workshop: "a recent workshop in October 2024 to explore a "pathway to regular and sustained delivery of climate forcing datasets"" (p. 6689).
- Harmonization: "The Forcings Task Team's harmonization sub-group is working with the ScenarioMIP team on the details of this process, which will be finalized in 2025." (p. 6682)
- Historical forcing ends December 2021 (pp. 6679, 6682); amip 1979–2021; forcing dataset temporal ranges extend to 2022 or 2023 (Table 2, p. 6681).
- Scenarios: 79 years to 2100 (INFERENCE: 2022–2100); extensions "out to 2150–2500" (Table 3, p. 6685); "extensions for each scenario continue to 2500" (p. 6682).
- dcppB-forecast: "forcing from ssp245 (2025–2036)" (Table 3, p. 6684).
- **Not found:** any date for forcing availability/release, simulation start, data submission deadline, ESGF publication cut-off, or any IPCC AR7 literature/data cut-off. "AR7" appears only as a label inside Fig. 2 ("IPCC AR7"). The words "2026", "2027" do not appear in the body text. Do not attribute an AFT timeline to this paper.

---

## C. The CMIP–IPCC relationship

### How the paper describes it
- p. 6672: "CMIP provision of climate responses to idealized and scenario-based projections of forcing has supported numerous national and international assessments (see https://wcrp-cmip.org/cmip-use-in-policy/ for a partial list ...) and played a central role in every Intergovernmental Panel on Climate Change (IPCC) report since its inception (Cubasch et al., 2001; Meehl et al., 2007)."
- The paper does not name AR7 in the text. The AFT is described generically as supporting "assessment"; the title says "in support of future climate assessment". AR7 is in Fig. 2 only.
- Tension between research and assessment, p. 6672: "Designing each CMIP phase as a research activity to balance the needs of evaluation, inquiry, service, and assessment applications is challenged by lack of alignment between the burden of investment falling mostly on the modeling community and the benefit for those credited for analysis in the subsequent scientific literature. Indeed, it has been argued that the assessment and service needs currently satisfied by CMIP might be better met by a more sustained application of ESMs (Schmidt et al., 2023a; Jakob et al., 2023; Stevens, 2024). Unfortunately, the necessary ESM capabilities and associated infrastructure for such a sustained approach are not yet in place either at any individual modeling center or the national or international levels."
- pp. 6672–6673: "As a result, the experimental design for CMIP7 described here includes components that might fruitfully be taken up outside the research community in future phases of CMIP alongside research aspects driven primarily by better process understanding."
- CMIP6 conflation, p. 6676: "This pressure of requests coming from many independent MIPs was exacerbated by modeling center eagerness to produce all simulations early enough to be included in the IPCC's Sixth Assessment – conflating research, assessment, and service timelines."
- Research identity, p. 6689: "While the effort described above for CMIP in its 7th phase continues as a fundamentally research-driven activity, efforts are also underway to build aspects of CMIP into a more sustained mode."
- p. 6688: "While CMIP continues to sit at the heart of internationally coordinated climate and Earth system science within the WCRP, a significant part of the AFT and other aspects of the evolving activities also support the emerging communities focused on Climate Service activities."
- AR6 method change noted in Appendix C, p. 6692: "One of the important departures of the IPCC 6th Assessment from previous versions was a shift towards a synthesis of multiple lines of evidence to inform future climate uncertainty ranges (using a combination of ESM ensembles, observations, and emulators). This was in part due to a subset of models which were found to exhibit historical warming inconsistent with observations (Hausfather et al., 2022)."
- **Not found:** an explicit statement that CMIP is "independent" of IPCC. The closest are the "research activity"/"fundamentally research-driven" lines above and the "conflating" line.

### What the Assessment Fast Track is
- Definition, p. 6680: "The Assessment Fast Track (AFT) is a set of recommended CMIP7 simulations drawn from community MIPs intended to support the direct needs of the climate research community for synthesis and physical science assessment as well as downstream climate service applications."
- pp. 6680–6682: "This focused set of priority (but optional) recommendations for CMIP7 simulations includes near-term prediction and long-term projection experiments that will provide information critical to satisfying the needs of both short- and long-term planning and for the impact, mitigation, and adaptation communities such as ISIMIP and VIACS as well as high-temporal-resolution forcing for regionally tailored information through dynamical and statistical downscaling such as CORDEX."
- Optional, p. 6676: "This section includes a description of the first such optional set, the CMIP7 Assessment Fast Track (AFT) that incorporates extensive community input and seeks to energize research inspired by emergent advances and modeling center priorities. Rather than seeking to impose a single monolithic view from any single organizational perspective or stakeholder demand, each experiment within the AFT is explicitly optional – akin to participation in community MIPs."
- "The first such" set: Fig. 2 shows further "Future Fast Track 1/2/3".
- Who it serves (stated): the climate research community (synthesis, physical science assessment), downstream climate services, ISIMIP, VIACS, CORDEX (p. 6680–6682); "emerging communities focused on Climate Service activities" (p. 6688).
- Four topical areas: prediction and projection, attribution, characterization, process understanding (Fig. 3; Sects. 3.4.2–3.4.5).
- How many experiments: the paper states **no total**. See H for my count from Table 3 and Fig. 3.
- Scenario prioritisation, p. 6682: "The CMIP panel strongly encourages modeling centers to follow a running order of H and VLLO first to span the entire range of radiative forcing among likely futures." and "Downstream modeling communities have expressed particular interest in H and M at the high end and L and VLLO at the low end." and "Once these scenarios and their extensions are finalized, the CMIP panel will survey coupled modeling centers and downstream modeling communities to issue further guidance on prioritization."

### History of earlier phases given in the paper
- p. 6672: "Preceding phases of CMIP (Meehl et al., 1997, 2000, 2007; Taylor et al., 2011; Eyring et al., 2016) have evidenced the evolution of ESMs for improved representation of the Earth system through testing, evaluation, and comparison of models across generational increases in spatial resolution (initially tens of degrees to now around a quarter of a degree), comprehensiveness (...), and granularity (...)".
- Scenario history, p. 6682: "In each previous iteration of CMIP, the set of projection experiments included at least one high emissions scenario – initially the 1 % idealized CO2 increase (Washington and Meehl, 1989), then the Special Report on Emission Scenarios (SRES; Nakicenovic et al., 2000) "business as usual", and then an emissions-intensive scenario as part of the Representative Concentration Pathways (RCPs; van Vuuren et al., 2011) and Shared Socioeconomic Pathways (SSPs; Riahi et al., 2017; Meinshausen et al., 2020)."
- CMIP6 decentralisation, p. 6676: "The CMIP6 experiment design (Eyring et al., 2016) made great strides in decentralizing CMIP scientific leadership through a new process of endorsing MIPs while retaining responsibility for defining a small number of simulations to characterize the baseline behavior of each participating model through the mandatory ... DECK and historical experiments."
- AMIP is mentioned only as a DECK experiment ("Atmospheric Model Intercomparison Project (AMIP) simulations forced by SST and SIC", p. 6679). **Not found:** any AMIP-to-CMIP history narrative, PCMDI's role, or a phase-by-phase table. The paper points to Durack et al. (2025, EGUsphere preprint, "The Coupled Model Intercomparison Project (CMIP): Reviewing project history, evolution, infrastructure and implementation", doi:10.5194/egusphere-2024-3729) for that (cited p. 6672).

---

## D. Lessons from CMIP6 and the CMIP7 response

| # | CMIP6 lesson / problem (verbatim) | CMIP7 response (verbatim) |
|---|---|---|
| 1 | Burden on modelling centres. p. 6676: "Despite efforts to harmonize requests for experiments and data across MIPs, however, this rapid expansion also led to considerably increased burdens on participating modeling centers." | p. 6673: "Changes to the protocol and organization address community concerns by reducing contributor burdens of simulation and data provisioning". p. 6680: "This change is intended to reduce the burden on modeling centers and community MIPs to deliver experimental designs and simulations on any single timeline." |
| 2 | Monolithic request. p. 6676: "Efforts to present the requirements of the new MIPs in a consolidated form led to a perception of a monolithic request." | p. 6676: "Rather than seeking to impose a single monolithic view from any single organizational perspective or stakeholder demand, each experiment within the AFT is explicitly optional". |
| 3 | Timeline pressure / conflated timelines. p. 6676: "modeling center eagerness to produce all simulations early enough to be included in the IPCC's Sixth Assessment – conflating research, assessment, and service timelines." p. 6680: the centralized approach "required synchronization of the diverse ensemble of MIP activities with forcing provision and data request harmonization on a single timeline." | p. 6676: MIPs "are supported more broadly but encouraged to run on self-determined timelines, and assessments are supported by identifying and prioritizing a sub-selection of simulations drawn from the MIPs". |
| 4 | Survey evidence. p. 6676: "These and other issues were highlighted in feedback from the modeling community, including responses to a CMIP6 community survey (https://zenodo.org/records/11654909 ...)." p. 6673: "The CMIP7 design provided here is informed by both cumulative participant experience obtained during CMIP6 and subsequent surveys and community feedback." | p. 6676: "This motivated an approach in CMIP7 planning of simultaneously less centralized coordination and more targeted recommendations for experiments most likely to support the climate service and process understanding needs for assessment versus the more general application of models in community MIPs." (No survey response numbers or statistics are given in the paper.) |
| 5 | Misaligned incentives. p. 6672: "lack of alignment between the burden of investment falling mostly on the modeling community and the benefit for those credited for analysis in the subsequent scientific literature." | Appendix B item 10, p. 6691: "Acknowledge contributions: where MIP analysts are distinct from the groups contributing results encourage inclusion of data providers as co-authors (especially in early publications). Data citation is a further mechanism of acknowledgment." Data Citation Task Team (p. 6687). |
| 6 | Uneven model documentation. p. 6688: "The widening use of CMIP data has underscored the uneven nature of model documentation. Downstream users in particular report frustration with descriptions diffused across model description and intercomparison journal articles, websites, databases, and technical documents." | p. 6688: "To balance the needs of users with the limited resources at modeling centers for documentation, the CMIP7 Model Documentation Task Team has developed a protocol for Essential Model Documentation (EMD): a high-level description required of all participating models." |
| 7 | Data request process. p. 6688: "The process of collating and reviewing community input into the model output data request has also extensively been revised." | 132 baseline climate variables; five thematic steering groups; 106 authors from 25 countries; harmonized request in three releases (p. 6688; see G). |
| 8 | Models with biases / "hot models". App. C, p. 6692: "a subset of models which were found to exhibit historical warming inconsistent with observations (Hausfather et al., 2022)". p. 6679: "the CMIP6 historical CO2 trend in the CMIP6 esm-hist ensemble was biased by −15 to +20 ppm CO2 by 2014 (Gier et al., 2020)." p. 6674: "Observed SST trends in both the tropical Pacific and the Southern Ocean are at the edge or outside the range of those simulated by CMIP6 models". | No pre-selection; REF for benchmarking; p. 6688: "the CMIP panel anticipates the CMIP7 generation of forcings and models to have improved representation of historical climate changes in addressing some CMIP6 deficiencies." p. 6679: "our hope is that the CMIP7 ensemble will witness a substantial reduction in esm-hist biases". |
| 9 | Ensemble size and limited resources. App. C, p. 6692: "Noting that the number of models contributing to CMIP has grown substantially from CMIP3 to officially over 100 models in CMIP6 and that the computational, energy, and human resources available for CMIP-related activities are limited, the design phase for CMIP7 explored options for subsampling the ensemble by pre-selecting models". | p. 6692: "The final design, however, does not include a pre-selection of models." "it is not desirable to filter potentially useful and unique models until their historical performance and basic metrics of future climate response are known." |
| 10 | Carbon footprint. Only two mentions. p. 6687: "teams focusing on the CMIP carbon footprint, controlled vocabularies, and quality control/assurance". App. B item 2, p. 6691: "Targeted sizing of the experimental design (in terms of both runs and data requirements) helps limit the environmental footprint of performing the MIP simulations." | A carbon-footprint team "being established" (p. 6687). No numbers. |
| 11 | Forcing discontinuities/drift. p. 6680: "multiannual discrepancies in volcanic or solar forcing between piControl and historical and/or esm-hist simulations can lead to drifts". ERF not fully specified by concentrations (p. 6677). 150-yr abrupt-4xCO2 too short for ECS (p. 6677). | Averaged solar/volcanic piControl forcing files provided; ERF experiments made mandatory; abrupt-4xCO2 to 300 yr; ≥100 yr piControl before branch (pp. 6677, 6680). |
| 12 | Infrastructure/funding sustainability. p. 6689: "the lack of structural funding for forcings providers, modeling centers, infrastructure providers, and data users forces ad hoc participation based on national funding with diverse priorities." | IPO created; sustained-mode initiatives; October 2024 forcings workshop (pp. 6687, 6689). No funding solution is claimed. |

**Not found:** quantitative CMIP6 data volume, CMIP6 data-request size, number of survey respondents, or ESGF downtime as lessons.

---

## E. Governance, people and institutions

### Bodies named
- **WCRP** — CMIP "develops coordinated experimental protocols within the World Climate Research Programme (WCRP)" (p. 6672).
- **CMIP panel** (lower-case "panel" throughout) — synthesised the four questions (p. 6674); "strongly encourages" running order and ensembles (pp. 6682, 6687); "will survey coupled modeling centers and downstream modeling communities" (p. 6682); "acknowledges that some additional flexibility in implementation remains necessary" (p. 6679). Membership is not listed.
- **Working Group on Coupled Modelling (WGCM) Infrastructure Panel** — named twice (pp. 6680, 6688). The abbreviation "WIP" is never used. Members/chairs not named.
- **CMIP International Project Office (CMIP IPO)**:
  - p. 6687: "In light of CMIP's widening roles, and in response to the increasing demands of a growing user base, WCRP secured the establishment of a CMIP International Project Office (CMIP IPO) in 2020 through WMO Resolution 67".
  - p. 6687: "The provision of full-time staff supports the development and delivery of CMIP consistent with the level of international investment and use. With the IPO in place, the CMIP process is institutionally organized and increasingly consistent with the professional standards of transparency, inclusiveness, and equity. The IPO also brings the capacity for full documentation of discussions and decisions and the coordination of the various panels and task teams ..., allowing many more scientists (including early career researchers) to engage."
  - Acknowledgements, p. 6693: "The CMIP IPO is hosted by the European Space Agency, with staff provided on contract by HE Space Operations Ltd."
  - Address (affiliation 7, p. 6671): ECSAT, Harwell Science & Innovation Campus, Didcot, UK.
  - p. 6688: "The IPO has also facilitated broader community engagement and consultation."
  - Caution: the paper says the IPO was secured "in 2020 through WMO Resolution 67"; it does not say when it opened or became operational.
- **Task teams**, p. 6687: "Thus far, seven task teams each involving about a dozen people have contributed to the planning of CMIP7. These include task teams on climate forcings, data access, data citation, data request, model benchmarking, model documentation, and strategic ensemble design as well as smaller working groups on spin-up and harmonization of historical and projection forcing datasets. Thematic diagnostic groups and sustained-mode initiatives are also being established, with teams focusing on the CMIP carbon footprint, controlled vocabularies, and quality control/assurance."
  - Seven task teams and the remit the paper gives:
    1. Climate Forcings — forcing datasets (Table 2); "The Forcings Task Team's harmonization sub-group is working with the ScenarioMIP team" (p. 6682).
    2. Data Access — remit not described.
    3. Data Citation — remit not described (App. B: "Data citation is a further mechanism of acknowledgment").
    4. Data Request — with IPO, WIP and thematic steering groups, consolidated the harmonized AFT data request (p. 6688).
    5. Model Benchmarking — Rapid Evaluation Framework (p. 6688).
    6. Model Documentation — Essential Model Documentation (p. 6688).
    7. Strategic Ensemble Design — remit not described in text (INFERENCE: Appendix C on model sub-selection is its output; the paper does not say so).
  - Smaller working groups: spin-up; harmonization of historical and projection forcing datasets.
  - Being established: thematic diagnostic groups; sustained-mode initiatives; teams on carbon footprint, controlled vocabularies, quality control/assurance.
- **Fresh Eyes on CMIP**, p. 6688: "Another dimension of expanded access and coordinated activity in CMIP7 is the Fresh Eyes on CMIP (...) – an early career researcher activity coordinated through the IPO."
- **Data-request thematic steering groups** (five): "atmosphere, ocean and sea ice, land and land ice, impacts and adaptation, and Earth system" (p. 6688).
- **ScenarioMIP community**: scenarios "re-envisioned for the AFT by the ScenarioMIP community in close coordination with the CMIP panel and WCRP" (p. 6682).
- **WMO**: Resolution 67; "seeks broad community engagement through WCRP and WMO" (p. 6689); WMO Global Annual to Decadal Climate Update (p. 6682).
- Other WCRP/community bodies named as CMIP data consumers: CORDEX, ISIMIP, VIACS, FACTS, Copernicus Climate Data Store, Copernicus Interactive Climate Atlas (p. 6672).

### Named individuals and roles
- The paper assigns **no governance roles** to any individual (no chairs, co-chairs, directors). Do not source role titles (e.g. CMIP Panel chair, IPO director) from this paper.
- Authors: listed in A.
- Task-team contributors thanked (Acknowledgements, p. 6693), verbatim list: "Sasha Ames, Thomas Aubry, Ben Booth, Laurent Bopp, Dong-Hyun Cha, Louise Chini, Elisabeth Dingley, Daniel Ellis, John Fasullo, Stephanie Fiedler, Bernd Funke, Matthew Gidden, Heather Graven, Michael Grose, Tomohiro Hajima, David Hassell, Michaela Hegglin, Rachel Hoesly, Forrest Hoffman, Jarmo Kikstra, Andrew King, Guillaume Levavasseur, Mahesh Kovilakam, Thibaut Lurton, Chloe Mackallah, Claire Macintosh, Ken Mankoff, Margreet van Marle, Malte Meinshausen, Nadine Mengis, Atef Ben Nassar, Swapna Panickal, David Plummer, Keywan Riahi, Bjørn Samset, Roland Séférian, Anja Schmidt, Chris Smith, Doug Smith, Steven Smith, Abigail Snyder, Christian Steger, Tim Stockdale, Martina Stockhause, Abigail Swan, Briony Turner, Detlef van Vuuren, Guido van der Werf, and Tilo Ziehn, as well as the many individuals across the CMIP7 task teams whose details can be found at https://wcrp-cmip.org/cmip7-task-teams/". (49 names. Note "Elisabeth Dingley" is thanked while "Beth Dingley" is an author.)
- Also thanked: "Chris Jones, Mark Zelinka, Cath Senior, Annalisa Cherchi, and three anonymous reviewers".
- David Lawrence: "personal communication, 2024" for LMIP (Table 3, p. 6684).

### Funders (Financial support, p. 6693)
- NOAA (Dunne, Naik).
- CLIMERI research infrastructure and Agence Nationale de la Recherche – France 2030, PEPR TRACCS, grant ANR-22-EXTR-0001 (Boucher).
- Met Office Hadley Centre Climate Programme funded by DSIT (Hewitt).
- NSF NCAR, cooperative agreement no. 1852977 (Simpson).
- CMIP IPO, hosted by ESA, and EU Horizon 2020 grant 101003536 (ESM2025) (Nicholls); ESM2025 (Hassler).
- Australian Research Council Centre of Excellence for the Weather of the 21st Century, CE230100012 (Arblaster).
- US DOE Office of Science, RGMA program area, EESM program, EESSD (Durack, Taylor); LLNL contract; "LLNL IM release: LLNL-JRNL-1109530".

---

## F. Participation and inclusivity

- Number of models, App. C, p. 6692: "the number of models contributing to CMIP has grown substantially from CMIP3 to officially over 100 models in CMIP6". This is the only model count.
- CMIP6: "A total of 22 MIPs were eventually endorsed" (p. 6680).
- Data-request consultation: "representation from 106 authors from 25 countries" (p. 6688).
- Task teams: "seven task teams each involving about a dozen people" (p. 6687).
- Inclusivity statements:
  - p. 6687: "the CMIP process is institutionally organized and increasingly consistent with the professional standards of transparency, inclusiveness, and equity."
  - p. 6687: "allowing many more scientists (including early career researchers) to engage."
  - App. B item 5, p. 6691: "Foster transparent and inclusive collaboration: MIPs co-designed by a wide range of individuals, communities, and institutions contributing ideas, simulations, results, or analysis help move the field forward. ... MIPs are encouraged to consider all aspects of diversity (e.g., geographical, gender, career stage) when building their leadership team in line with WCRP goals".
  - App. B item 8, p. 6691: "explicit prioritization ("tiers") of experiments allows contributors to usefully participate at whatever level of effort best suits them for a spectrum of levels of engagement."
  - App. B intro, p. 6691: practices "that allow broad participation and efficient use of resources".
  - Value of diverse/cheaper models, App. C, p. 6692: configurations of the same trunk model provide "valuable dimensions of diversity including not only the most comprehensive and high-resolution models but also more computationally efficient models which generally participate in targeted community science activities within CMIP."
  - Open consultation, p. 6688: "Key CMIP7 efforts to improve the utility and interpretation of CMIP data have focused on open community consultation processes for revised standards for model documentation, output data request, and benchmarking."
  - Open access value, p. 6672: "The public availability of CMIP ensembles has critically allowed the climate research community to explore ideas without having to design unique experiments and run simulations in-house."
- New user communities, p. 6689: "new contexts such as artificial intelligence and machine learning (AI/ML) and new communities including the private sector".
- **Not found:** number of modelling centres or countries (historical or expected for CMIP7); "Global South"; capacity building; regional engagement activities; survey respondent counts; expected number of CMIP7 models. (INFERENCE only: the author list includes Benin and Mexico affiliations, which the talk could note, but the paper makes no claim about this.)

---

## G. Infrastructure

### Infrastructure as a core CMIP function
- p. 6689: "CMIP has evolved over its several phases to provide critical services to the broader scientific community through support for protocols including forcing/input data, output conventions, contributions from modeling centers, and mechanisms for data distribution. This chain of end-to-end solutions necessary for coupled model intercomparison is a facility useful for answering a multitude of questions for which CMIP standards, protocols, infrastructure, and experiments provide context."
- p. 6680: "CMIP7 also supports community-driven model intercomparisons by providing forcing datasets, technical specifications, centralized and distributed infrastructure to access data, and standardized open data access to facilitate model simulation and comparison including ongoing logistical facilitation of novel community MIPs."
- p. 6680: "the CMIP panel, the Working Group on Coupled Modelling (WGCM) Infrastructure Panel, infrastructure providers, and CMIP IPO remain committed to providing support for both existing and novel community MIPs".

### Data request
- p. 6688: "The CMIP7 data request starts from a set of 132 Earth system model baseline climate variables (Juckes et al., 2025) identified as being of high general utility. To enable broad access and scrutiny, scientific steering groups in five thematic areas (atmosphere, ocean and sea ice, land and land ice, impacts and adaptation, and Earth system) were convened with representation from 106 authors from 25 countries. These teams, working with the CMIP IPO, Data Request Task Team, and WGCM Infrastructure Panel, consolidated data requirements from MIPs and public consultation into a single comprehensive or "harmonized" data request for the CMIP7 AFT issued in three major releases, starting with version 1.0 in November 2024 ..., version 1.1 in January 2025, and version 1.2 in April 2025."
- Abstract: "periodic updating of historical forcings and diagnostics requests".
- **Not found:** the word "opportunities" as a data-request concept; total number of variables requested; priority levels; data volume.

### Standards, CMOR, CVs
- CMOR: **not found** (not mentioned). ES-DOC: not mentioned. CF conventions: not mentioned.
- Controlled vocabularies: a team is "being established" (p. 6687); App. B, p. 6691: "Insistence on the latest standards and adoption of the same controlled vocabularies used in previous CMIP phases can reduce the overhead on modeling group participation and facilitate community analysis of MIP results. While the CMIP7 technical specifications are still under development, they will rely heavily on the CMIP6 requirements, which are discussed generally in Balaji et al. (2018) and fully detailed on the CMIP6 website in the Guide to CMIP6 Participation."
- Guidance: "a live version of the protocol can be found on the CMIP7 guidance and documentation web pages (https://wcrp-cmip.github.io/cmip7-guidance/ ...). This guidance will be versioned, with the latest updates available via the following DOI: https://doi.org/10.5281/zenodo.15704712 (Mizielinski, 2025)." (p. 6682). Note: the reference list gives 10.5281/zenodo.15704713 (version DOI) for the same item.

### ESGF
- Data availability, p. 6693: "The model output from the DECK and Assessment Fast Track simulations described in this paper will be distributed through the Earth System Grid Federation (ESGF). As in CMIP6, the model output with associated metadata and documentation will be freely accessible through data portals (https://wcrp-cmip.org/cmip-data-access/ ...)."
- p. 6680: "compact, targeted ESGF collections of both the mandatory DECK and optional endorsed "fast track" simulations".
- REF outputs "published alongside the model output on the ESGF" (p. 6688).
- **Not found:** "next generation" ESGF, ESGF-NG, node architecture, cloud hosting, or any ESGF redesign.

### Forcings / input4MIPs
- "input4MIPs" appears only inside URLs in Table 2's caption and rows (p. 6681): https://input4mips-cvs.readthedocs.io/... and https://github.com/PCMDI/input4MIPs_CVs "for guidance on current versions of forcings". The project is not described in prose.
- p. 6679: "Data used to drive simulations have been referred to within CMIP as "forcings" (Durack et al., 2018)."
- Changes vs CMIP6 (p. 6679): "Key changes with respect to CMIP6 include revisions of solar spectral partitioning and geomagnetic referencing ..., incorporation of a revised volcanic aerosol model ..., satellite ..., ice core ..., and geological ... records of historical activity across both small and large volcanoes between the pre- and post-satellite era ..., comparability of regional emissions of short-lived climate forcers ... to observations ..., and refined land use harmonization".
- Table 2 (p. 6681), ten forcing datasets and temporal ranges: anthropogenic SLCF and CO2 emissions 1750–2023; open biomass burning emissions 1750–2022; land use 850–2023; greenhouse gas historical concentrations 1–2022 ("43 greenhouse gases and ozone-depleting substances"); stratospheric volcanic SO2 emissions and aerosol optical properties 1750–2023; ozone concentrations 1850–2022 ("To be determined"); nitrogen deposition 1850–2022 ("To be determined"); solar 1850–2023; aerosol optical properties/MACv2-SP 1850–2022; AMIP SST and sea ice boundary forcing 1870–2022.
- Regular extension: Fig. 2 caption "regular updates and extensions of forcings"; p. 6689 "ways to support sustained extension of historical forcings, applications of models, and their data provision"; October 2024 workshop on a "pathway to regular and sustained delivery of climate forcing datasets".
- Freshwater forcing not ready, p. 6679: "possible datasets to provide such forcing were not able to be validated for formal recommendations at this time."
- Forcings papers: "GMD special issue on forcings (https://gmd.copernicus.org/articles/special_issue1307.html ...)" (p. 6679).
- Emissions-driven runs: see B; p. 6675: "One of the main advances in CMIP7 is its focus on CO2-emissions-forced models".

### obs4MIPs
- **Not found.** Not mentioned anywhere.

### Rapid Evaluation Framework (REF)
- p. 6688: "To better support automation of diagnostic evaluation, the Model Benchmarking Task Team has been working to incorporate available open-source evaluation and benchmarking packages into the Rapid Evaluation Framework (REF) and into ESGF to support more comprehensive assessment of model performance and simulation for various potential end users and applications. This community-owned evaluation framework, built upon and compatible with existing community evaluation packages, incorporates an application programming interface for executing metrics generation from a suite of community evaluation packages. The REF allows the full integration of the evaluation tools into the CMIP publication workflow and their diagnostic outputs to be published alongside the model output on the ESGF through an easily accessible website".
- p. 6689: "CMIP is working to address the growing pressure from stakeholders involved in adaptation and risk mitigation to provide guidance on appropriate use of individual models and the multi-model ensemble through the Rapid Evaluation Framework".
- App. C, p. 6692: "In the absence of pre-selection, modeling centers might help fill uncertainty space by consulting results from the Rapid Evaluation Framework (REF)".
- The paper does not name the constituent packages (ESMValTool, PMP, ILAMB etc. are not named).

### Documentation
- Essential Model Documentation (EMD), p. 6688: "a high-level description required of all participating models. Building from similar efforts in previous CMIP phases, it contains questions soliciting information and associated references on formulation to allow differences between models to be easily compared and understood."
- Spin-up documentation, p. 6680: "Participants are encouraged to provide detailed descriptions of their spin-up methodology" and Appendix A metrics "for provision to the CMIP IPO for public dissemination" (p. 6689).

### Data citation and licensing
- Data Citation Task Team named (p. 6687); App. B item 10 (p. 6691).
- **Not found:** any statement on CMIP7 data licence (e.g. CC BY 4.0 for data). Only "freely accessible" (p. 6693) and "standardized open data access" (p. 6680).

### Reuse by other communities / sustaining between phases
- p. 6672: "CMIP increasingly also provides the source of climate information for other large community research activities including the WCRP COordinated Regional Downscaling EXperiment (CORDEX ...), Inter-Sectoral Impact Model Intercomparison Project (ISIMIP ...), sea level projections via FACTS ..., the Copernicus Climate Data Store ..., and the Copernicus Interactive Climate Atlas".
- p. 6680: community MIPs may be "less tightly constrained by but compatible with projects perhaps reusing standards or protocols".
- App. B, p. 6691: "a MIP may want to take advantage of the data standards and infrastructure that support the most recent phase of CMIP."
- Sustainability: p. 6689 quotes in section I.
- **Not found:** reuse by reanalysis communities; "modularity" as a design principle; an explicit sentence that infrastructure "must be sustained between phases" (the nearest is the p. 6689 structural-funding passage and Fig. 2 caption).

---

## H. Numbers

Stated in the paper:
- 4 fundamental research questions; 4 topical areas (Fig. 3).
- DECK: Table 1 has 8 experiment rows (amip; piControl/esm-piControl; abrupt-4xCO2; 1pctCO2; historical/esm-hist; piClim-Control; piClim-anthro; piClim-4xCO2). The text says the DECK adds "the historical simulation" and "three atmosphere-only experiments" (pp. 6677). The paper does not state "8" as a total. INFERENCE: CMIP6 DECK = 4 experiments (+ historical as separate requirement), so CMIP7 DECK = 4 + 1 + 3 = 8 (counting conc/emissions variants once).
- AFT: **no total given.** My counts:
  - Fig. 3 lists 36 named experiments plus "Highest priority scenario extensions": DCPP 1; ScenarioMIP 6; AerChemMIP 11; GeoMIP 1; PMIP 1; DAMIP 3; LMIP 1; C4MIP 5; CFMIP 4; RFMIP 3.
  - Table 3, treating -AQ/-Aer alternatives as one and piClim-X as five, gives 33 plus extensions (AerChemMIP 8; C4MIP 5; CFMIP 4; DAMIP 3; DCPP 1; GeoMIP 1; LMIP 1; PMIP 1; RFMIP 3; ScenarioMIP 6). The difference from Fig. 3 is that Fig. 3 lists -Aer and -AQ variants separately (3 extra).
  - Do not put an AFT experiment total on a slide as "from Dunne et al." without wording such as "about 35, by my count of Table 3/Fig. 3".
- MIPs contributing AFT experiments: 10 (AerChemMIP, C4MIP, CFMIP, DAMIP, DCPP, GeoMIP, LMIP, PMIP, RFMIP, ScenarioMIP) — counted from Table 3/Fig. 3; not stated as a number. Other MIPs named in text: HighResMIP2, ISIMIP, VIACS, CORDEX.
- CMIP6: "22 MIPs were eventually endorsed" (p. 6680); "officially over 100 models in CMIP6" (p. 6692).
- Number of CMIP7 community MIPs: **not found.**
- Data request: "132 Earth system model baseline climate variables"; "five thematic areas"; "106 authors from 25 countries"; three releases v1.0 (Nov 2024), v1.1 (Jan 2025), v1.2 (Apr 2025) (p. 6688). Total variable count: not found.
- Task teams: seven, "about a dozen people" each (p. 6687).
- Scenarios: six — H, M, ML, L, VLHO, VLLO (p. 6682); 79 years each to 2100; extensions to 2150–2500, "Minimum 50 to maximum 400 coupled per extension" (Table 3, p. 6685).
- Historical: 1850–2021 (172 years); amip 1979–2021; "7 years of further observational record obtained since CMIP6" (p. 6674).
- abrupt-4xCO2: 300 years recommended (was 150); piControl ≥ 100 years before branching; piClim experiments 30 years.
- Forcing: 10 datasets in Table 2; "43 greenhouse gases and ozone-depleting substances".
- Resolution history: "initially tens of degrees to now around a quarter of a degree" (p. 6672).
- CMIP IPO: 2020.
- Data volume: **not found** (no PB/TB figure anywhere).
- Paper itself: 19 authors; 30 pages.

---

## I. Looking ahead

- **Sustained mode**, p. 6689: "While the effort described above for CMIP in its 7th phase continues as a fundamentally research-driven activity, efforts are also underway to build aspects of CMIP into a more sustained mode. With the ever-increasing urgency of robust and actionable information for climate change assessment, adaptation and mitigation, and predictions on seasonal to decadal timescales, the climate community in general (e.g., Schmidt et al., 2023a; Jakob et al., 2023; Stevens, 2024) and CMIP specifically (Hewitt et al., 2025) has been pursuing ways to support sustained extension of historical forcings, applications of models, and their data provision."
- **Challenges of transition**, p. 6689: "CMIP has also identified challenges in the transition of the research mode of funding, human and computational resources, cultures, and reward systems along the path to sustained activity and seeks broad community engagement through WCRP and WMO to continue pressing forward on next-generation solutions."
- **Sustainability risk / funding**, p. 6689: "Given this established and ongoing importance of CMIP, it is important to recognize the ongoing challenges to sustainability of the CMIP process. While CMIP has benefited handsomely from the creation of the dedicated IPO, the lack of structural funding for forcings providers, modeling centers, infrastructure providers, and data users forces ad hoc participation based on national funding with diverse priorities. While this mode of funding has proven exceedingly successful in keeping research quality at the forefront, its highly episodic nature has proven challenging in transitioning to more continuous or sustained modes of information provision."
  - Note: this is a diagnosis, not an explicit "call to funders". The paper contains no direct appeal to funders.
- **AI/ML**, p. 6689: "As the applications of CMIP data continue to widen into new contexts such as artificial intelligence and machine learning (AI/ML) and new communities including the private sector, the question of assuring "fitness for purpose" and the limitations of appropriate use of model contributions grow in importance."
- **AI/ML emulators**, p. 6689: "As climate emulators based on AI/ML techniques mature and compete with classical physical–dynamical Earth system models to run large ensembles or downscale information to a more local scale, they may enable the construction of more structured ensembles from selected models such that a priori model pre-selection and subsampling (Appendix C) become more viable in future phases of CMIP."
- **Multiverse of models / hybridization**, p. 6689 (closing paragraph): "Moving forward, CMIP is evolving to support the ever-increasing diversity of climate and Earth system questions that require a multiverse of models across resolution and comprehensiveness (Fig. 1). As this diversity in model structure and applications expands, CMIP strives to offer a platform that enables intercomparison and hybridization of these approaches to support the international coupled modeling community to understand our present and future climate and their changes and impacts on the Earth system."
- p. 6673: "rapid development of alternative modeling approaches ranging from highly resolved dynamical models to statistical emulators (Beusch et al., 2020; Mathison et al., 2024)".
- **km-scale**, p. 6674: "While other pressing questions may be better addressed with different classes of models (e.g., cloud processes in global kilometer-scale models, Merlis et al., 2024), most experiments in the Assessment Fast Track (Sect. 3.4.5) address one or more of these questions." High resolution, p. 6688: "The inclusion in HighResMIP2 (Roberts et al., 2025) of models capable of representing tropical cyclones, mesoscale weather systems, and eddying ocean interactions brings exciting new potential for characterization of extremes".
- **Future Fast Tracks**: Fig. 2 only ("Future Fast Track 1/2/3" against GST33, Crisis X, GST38). Text: "the first such optional set" (p. 6676).
- **Handing parts off**, pp. 6672–6673: CMIP7 "includes components that might fruitfully be taken up outside the research community in future phases of CMIP".
- **Emissions-driven science**, p. 6688: "Particularly exciting among the CMIP7 opportunities is the ability to leverage growing model comprehensiveness and maturity of CO2-emissions-forced ESMs to explore proposed carbon and climate mitigation solutions and the Earth system consequences of stabilization and overshoot".
- **Not found:** cloud computing (all four hits for "cloud" are atmospheric clouds); digital twins; explicit funding call; CMIP8.

---

## J. Quotable lines (verbatim, short)

1. "The Coupled Model Intercomparison Project (CMIP) coordinates community-based efforts to answer key and timely climate science questions, facilitate delivery of relevant multi-model simulations through shared infrastructure, and support national and international climate assessments." (Abstract, p. 6671)
2. "The public availability of CMIP ensembles has critically allowed the climate research community to explore ideas without having to design unique experiments and run simulations in-house." (p. 6672)
3. CMIP has "played a central role in every Intergovernmental Panel on Climate Change (IPCC) report since its inception". (p. 6672; sentence fragment)
4. "The goals of CMIP7 are thus to (1) continue the rich diversity of multi-scale research built in CMIP6, (2) enable episodic and punctuated participation and intercomparison, and (3) facilitate more sustained participation with continuous and responsive support." (p. 6673)
5. "Changes to the protocol and organization address community concerns by reducing contributor burdens of simulation and data provisioning, facilitating more nimble community-driven MIPs, and better supporting research, assessment, and service." (p. 6673)
6. "Efforts to present the requirements of the new MIPs in a consolidated form led to a perception of a monolithic request." (p. 6676)
7. "This change is intended to reduce the burden on modeling centers and community MIPs to deliver experimental designs and simulations on any single timeline." (p. 6680)
8. "With the IPO in place, the CMIP process is institutionally organized and increasingly consistent with the professional standards of transparency, inclusiveness, and equity." (p. 6687)
9. "This chain of end-to-end solutions necessary for coupled model intercomparison is a facility useful for answering a multitude of questions for which CMIP standards, protocols, infrastructure, and experiments provide context." (p. 6689)
10. "While CMIP has benefited handsomely from the creation of the dedicated IPO, the lack of structural funding for forcings providers, modeling centers, infrastructure providers, and data users forces ad hoc participation based on national funding with diverse priorities." (p. 6689)
11. "While the effort described above for CMIP in its 7th phase continues as a fundamentally research-driven activity, efforts are also underway to build aspects of CMIP into a more sustained mode." (p. 6689)
12. "CMIP strives to offer a platform that enables intercomparison and hybridization of these approaches to support the international coupled modeling community to understand our present and future climate" (p. 6689; fragment of the closing sentence)

Reserve: "MIPs co-designed by a wide range of individuals, communities, and institutions contributing ideas, simulations, results, or analysis help move the field forward." (App. B, p. 6691)

---

## K. Figures and tables worth showing

Licence: CC BY 4.0 ("© Author(s) 2025. This work is distributed under the Creative Commons Attribution 4.0 License.", p. 6671). Reuse with attribution: Dunne et al. (2025), GMD, 18, 6671–6700, doi:10.5194/gmd-18-6671-2025.

- **Fig. 2, p. 6677 (PDF p. 7)** — Schematic of the evolving CMIP design: four streams (Forcings, DECK, Fast Tracks, Community MIPs) along a time axis, with "Assessment Fast Track" tied to "IPCC AR7" and three "Future Fast Track" sets tied to "GST33", "Crisis X", "GST38". Best single figure for "where to from here": it shows continuous forcings and DECK, community MIPs on their own timelines, and fast tracks as the assessment-facing subset. Caveat: right-axis labels are not explained in the paper.
- **Fig. 3, p. 6686 (PDF p. 16)** — Map of AFT experiments by contributing MIP, grouped into Prediction & Projection / Attribution / Characterisation / Process Understanding, with icons for the four science questions. Shows that the AFT is assembled from 10 community MIPs (community foundation). Dense; better as a backup slide. Caveat: scenario names in the figure ("scen7-hc", "scen7-vlloc") differ from Table 3 ("scen7-h", "scen7-vllo").
- **Fig. 1, p. 6673** — "Earth system modeling as part of the multiverse of modeling approaches across resolution, comprehensiveness, and simulation time." Useful for the future slide (ESMs alongside km-scale and emulators). Not viewed in the PDF by me; caption only.
- **Table 1, p. 6678** — DECK experiments (8 rows). Useful as a compact "entry card" list. Landscape table; needs redrawing for a slide.
- **Table 2, p. 6681** — Ten forcing datasets with temporal ranges and input4MIPs documentation links. Good infrastructure evidence (forcings as curated, versioned products).
- **Table 3, pp. 6683–6685** — Full AFT experiment list. Too dense for a slide.
- **Appendix B, p. 6691** — Ten-point "General guidance on setting up a MIP" (hypothesis, design, leverage past experience, prototype, transparent and inclusive collaboration, coordinate/register, document, prioritize/tiers, support contributors and users, acknowledge contributions). Good material for a "community practice codified" slide.
- No figure or table of the history of CMIP phases exists in this paper.

---

## Surprises, inconsistencies and uncertainties

1. AR7 is never named in the text; only in Fig. 2. The paper gives no AFT/AR7 timeline dates at all.
2. No AFT experiment total is stated. Counts differ between Fig. 3 (36 + extensions) and Table 3 (33 + extensions by my grouping).
3. Not mentioned at all: obs4MIPs, CMOR, ES-DOC, CF, next-generation ESGF, data licence, data volumes, Global South, capacity building, number of centres/countries, "WIP" abbreviation, "opportunities" in the data request, named chairs/roles.
4. Internal inconsistencies: Summary cites non-existent sections "(3.7.1) ... (3.7.4)" (should be 3.4.2–3.4.5) and says "changing extremes" for question 2; "Diagnostics" vs "Diagnosis" for DECK; "scen7-mlc" (p. 6687) vs "scen7-ml" (Table 3) and "scen7-hc" etc. in Fig. 3; land-hist "1850 to 2022" but 172 years (Table 3); Zenodo DOI 15704712 (text) vs 15704713 (reference list); "Elisabeth Dingley" thanked while Beth Dingley is an author; Fig. 3 legend "Points of no return/ratcheting" vs "tipping points".
5. Table 1 cells for abrupt-4xCO2 end year read "300+ (1000)" in the text extraction; I did not verify the "(1000)" placement against the PDF.
6. IPO: "in 2020 through WMO Resolution 67" is when establishment was secured; the paper does not give an operational start date. Host ESA; staff contracted via HE Space Operations Ltd; located at ECSAT, Harwell.
7. The carbon-footprint theme is thin: one team "being established" and one line in Appendix B.
8. The sustained-mode companion paper is cited as Hewitt et al. (2025); I did not extract its full reference (two-column reference text is interleaved). Durack et al. (2025) EGUsphere preprint egusphere-2024-3729 is the cited source for CMIP history and infrastructure.
