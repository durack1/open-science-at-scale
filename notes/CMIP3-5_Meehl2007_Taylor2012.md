# CMIP3 and CMIP5 source notes: Meehl et al. (2007) and Taylor et al. (2012)

Conventions
- Page numbers are JOURNAL page numbers (BAMS). Meehl et al. 2007 = pp. 1383-1394 (PDF p.1 = 1383). Taylor et al. 2012 = pp. 485-498 (PDF p.1 = 485).
- Quotes are verbatim from the text extraction, with OCR letter-spacing artefacts removed (e.g. "f r o m" -> "from", "C 0 2" -> "CO2"). Wording is otherwise unchanged. Anything marked [INFERENCE] is mine, not the paper's.
- "Not found" means I read the whole paper and the item is not in it. Do not fill these from memory on a slide attributed to these papers.
- Checked against the PDF page images: Meehl p.1386, Meehl Fig. 1 (p.1387), Taylor Fig. 1 (p.486).

====================================================================
# PAPER 1. Meehl, Covey, Delworth, Latif, McAvaney, Mitchell, Stouffer, Taylor (2007)
"The WCRP CMIP3 multimodel dataset: A New Era in Climate Change Research", BAMS 88, 1383-1394, Sept 2007 (volume and pages as cited in Taylor et al. 2012's reference list). DOI 10.1175/BAMS-88-9-1383. "In final form 19 March 2007" (p.1384).
====================================================================

## A. Purpose, motivation, IPCC relationship

Standfirst (p.1383): "Open access to an unprecedented, comprehensive coordinated set of global coupled climate model experiments for twentieth and twenty-first century climate and other experiments is changing the way researchers and students analyze and learn about climate."

### The pre-history the paper tells (1980s -> CMIP1 -> CMIP2+ -> TAR)
- 1980s closed world (p.1383): "The history of climate change modeling was first characterized in the 1980s by a number of distinct groups developing, running, and analyzing model output from their own models with little opportunity for anyone outside of those groups to have access to the model data. This was partly a consequence of relatively primitive computer networking and data transfer capabilities, along with the daunting task of collecting and storing such large amounts of model data (Meehl 1995)." (runs 1383-1384)
- CMIP1 (p.1384): "Starting in the mid-1990s, a World Climate Research Programme (WCRP) committee [now named the WCRP/Climate Variability and Predictability (CLIVAR) Working Group on Coupled Models (WGCM)] organized the first global coupled climate model intercomparison exercise whereby modeling groups performed control runs and idealized 1% yr-1 CO2 increase experiments (Meehl et al. 1997). A subset of model data was then collected and archived at the Program for Climate Model Diagnosis and Intercomparison (PCMDI) and made available to researchers outside the modeling groups."
- CMIP2/CMIP2+ (p.1384): "Subsequently there were several additional phases of the Coupled Model Intercomparison Project (CMIP), termed CMIP2 and CMIP2+ (Meehl et al. 2000, 2005b; Covey et al. 2003). The latter marked the first time that every field from each model component (atmosphere, ocean, land, and sea ice) from the control and 1% CO2 increase experiments was collected and made available for analysis."
- Why scenario runs were not collected earlier (p.1384): "Limitations in data transfer and storage still restricted the collection of output from the early climate change scenario experiments [e.g., experiments using the IS92a scenario as described in the Intergovernmental Panel on Climate Change (IPCC) Second Assessment Report; Kattenberg et al. 1996]. It was recognized that such an exercise would certainly be useful at some stage to open up the output of state-of-the-art climate change scenario experiments for analysis by the wider community."
- The TAR experience (p.1384): "During the lead-up to the IPCC Third Assessment Report (TAR) in the late 1990s, a set of emission scenarios for twenty-first-century climate was produced and documented in the Special Report on Emission Scenarios ... The climate modeling community was asked to perform experiments with these scenarios for assessment in the TAR. The late date and the large number of scenarios (numbering about 30 at the time) dictated that only two (A2 and B2) could be run by a limited number of groups that had the wherewithal to perform such experiments with the associated considerable computing requirements on such short notice. There was little time to analyze these data, and only a few fields were collected and assessed by the authors of the TAR to illustrate possible future climate changes (Cubasch et al. 2001; Giorgi et al. 2001)."
  - NOTE: passive voice; the paper does not say WHO asked the modelling community.
- IPCC DDC (p.1384): "Subsequently, output from some of these experiments was collected by the IPCC Data Distribution Centre in Hamburg, Germany (http://cera-www.dkrz.de/IPCC_DDC/), and made available to the climate change impacts community. But, this still amounted to only a few models and experiments, and was aimed at a limited segment of the climate science community."

### How CMIP3 came about
- The recognition (p.1384): "As planning for the IPCC Fourth Assessment Report (AR4) commenced in 2003, the climate modeling community, as represented at the international level by WGCM, recognized that this process had to be better organized and carefully coordinated. Not only must there be more lead time for the modeling groups to be able to marshal improved model versions and the requisite computing resources to participate, but there should also be time and capability for the model data to be analyzed by a larger group of researchers. In this way, it was desired that more studies based on these model experiments could be performed by more scientists in time for the AR4, thus providing a better assessment of the state of human knowledge on climate variability and climate change from the models."
- Who initiated, when (section "THE INITIATION OF THE WCRP CMIP3 MULTIMODEL DATASET", p.1384): "In consulting with the IPCC Working Group 1 cochairs, in late 2003 WGCM embarked on a process to coordinate a set of experiments covering many aspects of climate variability and change that could be performed by as many modeling groups as possible with state-of-the-art global coupled climate models [sometimes referred to as atmosphere-ocean general circulation models (AOGCMs)]. The model data were then collected and made available for analysis (Meehl et al. 2004, 2005b)."
  - So, as the paper states it: the INITIATIVE is WGCM's (the modelling community's own body), taken "in consulting with" the IPCC WG1 co-chairs. The paper does NOT say the IPCC requested or commissioned the archive. The co-chairs are not named.
- PCMDI's role (pp.1384-1385): "However, a crucial part of this effort was to archive and actually organize the data so that they were readily available to the international climate science community for analysis. PCMDI agreed to take on this considerable challenge, which was destined to be the third phase of CMIP, or CMIP3. PCMDI's role proved to be crucial in CMIP3, the largest international global coupled climate model experiment and multimodel analysis effort ever attempted."
  - "PCMDI agreed to take on" = the paper frames it as PCMDI accepting a request; who asked is not stated explicitly [INFERENCE: WGCM].
- Timeline tied to AR4 (p.1386): "Since the schedule would be tight for analyses to be done and submitted for publication in time to be assessed for the AR4, it was decided to hold a workshop in early 2005 where preliminary results from the analyses could be presented."
- (p.1386): "These results were intended to feed directly into the AR4 process. To be assessed as part of the AR4, it was intended that papers should be submitted to peer-reviewed journals by late spring 2004."
  - CAUTION: "late spring 2004" is what is printed (confirmed on the PDF page image). It is almost certainly a typo for 2005, since the workshop was 1-4 March 2005. Do not quote this date without flagging.
- Conclusions framing (p.1392): "An unprecedented international effort to run a coordinated set of twentieth- and twenty-first-century climate simulations, as well as several climate change commitment experiments, was organized by the WCRP/CLIVAR WGCM for assessment in the IPCC AR4. Model data were collected, archived, and made available to the international climate science community by PCMDI."
- IPCC WG1 TSU thanked "for technical support" (p.1393).
- The dataset's working URLs are all under www-pcmdi.llnl.gov/ipcc/ (e.g. .../ipcc/about_ipcc.php), and the Hawaii workshop site is hosted at ipcc-wg1.ucar.edu/meeting/CMSAW/ (p.1386). [INFERENCE: the "IPCC" labelling in the URLs shows how tightly the archive was identified with AR4 at the time; the article title deliberately brands it "WCRP CMIP3".]
- Note the title/name: the paper consistently says "WCRP CMIP3 multimodel dataset", not "IPCC AR4 archive".

### Do the authors call CMIP3 a turning point for open access? YES, explicitly.
- Title: "A New Era in Climate Change Research".
- (p.1392): "This is the first time such a large set of AOGCM climate change simulations has been made openly available for analysis. As such, it represents a new era in climate science research whereby researchers and students can obtain permission to access and analyze the AOGCM data."
- (pp.1392-1393): "Such an open process has allowed hundreds of scientists from around the world, many students, and researchers from developing countries, who had never before had such an opportunity, to analyze the model data and make significant contributions not only to the IPCC AR4, but to human knowledge of the workings of climate variability and climate change."
- Nuance: access is "openly available" but by "permission" ("obtain permission to access"), i.e. registration-gated.

## B. People

Authors and affiliations (p.1384 affiliations block):
| Author | Affiliation as stated |
|---|---|
| Gerald A. Meehl (corresponding) | National Center for Atmospheric Research, Boulder, Colorado |
| Curt Covey | Program for Climate Model Diagnosis and Intercomparison, Livermore, California |
| Thomas Delworth | Geophysical Fluid Dynamics Laboratory, Princeton, New Jersey |
| Mojib Latif | Leibniz-Institut fuer Meereswissenschaften, Kiel, Germany |
| Bryant McAvaney | Bureau of Meteorology, Research Centre, Melbourne, Australia |
| John F. B. Mitchell | Hadley Centre, Exeter, United Kingdom |
| Ronald J. Stouffer | Geophysical Fluid Dynamics Laboratory, Princeton, New Jersey |
| Karl E. Taylor | Program for Climate Model Diagnosis and Intercomparison, Livermore, California |

Governance named in text (p.1386): "The WGCM Climate Simulation Panel (G. Meehl, chair, C. Covey, T. Delworth, M. Latif, B. McAvaney, J. Mitchell, and R. Stouffer) coordinated the collection of the model data, and then undertook organizing the analysis phase in 2004 when sufficient model data had been archived to allow the initiation of analysis projects."
- So the author list = the WGCM Climate Simulation Panel (7) + Karl Taylor (PCMDI). [INFERENCE from comparing the two lists.]
- Acknowledgements (p.1393) refer to WGCM "and their Coupled Model Intercomparison Project (CMIP) and Climate Simulation Panels" (two panels, plural); membership of the CMIP Panel is not listed.

Not found: any named WGCM chair; named IPCC WG1 co-chairs; any named PCMDI staff other than authors Covey and Taylor; any named ESG developer; any named individuals in the acknowledgements (acknowledgements thank only organisations).

## C. Institutions and funders

- WCRP; WCRP/CLIVAR Working Group on Coupled Models (WGCM): organiser of CMIP1 and of the CMIP3 experiments (pp.1384, 1392).
- WGCM Climate Simulation Panel: "coordinated the collection of the model data" and organised the analysis phase (p.1386); will "oversee" the dataset "for at least the next several years" (p.1393).
- PCMDI (Lawrence Livermore National Laboratory): collected, archived, catalogued, served the data (pp.1384-1386, 1392-1393). "This unique and valuable multimodel dataset will be maintained at PCMDI and overseen by the WGCM Climate Simulation Panel for at least the next several years." (p.1393)
- US DOE (p.1393): "The CMIP3 Multi-Model Data Archive at Lawrence Livermore National Laboratory is supported by the Office of Science, U.S. Department of Energy. Portions of this study were supported by the Office of Science (BER), U.S. Department of Energy, Cooperative Agreement No. DE-FC02-97ER62402, and the National Science Foundation. The National Center for Atmospheric Research is sponsored by the National Science Foundation."
- US CLIVAR / CMEP (p.1386): "Meanwhile, to encourage participation of U.S. scientists, the U.S. Climate Variability and Predictability program (CLIVAR) made a significant contribution by coordinating the Coupled Model Evaluation Project (CMEP) that resulted in multiagency funding for 21 analysis projects (www.usclivar.org/CMEP_awards.html)."
- Hawaii workshop (p.1386): "convened and organized by U.S. CLIVAR and WGCM and hosted by the International Pacific Research Center (University of Hawaii) on 1-4 March 2005".
- IPCC WG1 co-chairs (consulted, p.1384); IPCC WG1 TSU ("technical support", p.1393).
- IPCC Data Distribution Centre, Hamburg (DKRZ URL) held some TAR-era output (p.1384).
- CFMIP: slab-ocean 2xCO2 experiment "also as input to the Cloud Forcing Model Intercomparison Project (CFMIP)" (p.1385).
- CRIEPI / Earth Simulator (Fig. 1 caption, p.1387): "some of the ensemble members using the CCSM3 were run on the Earth Simulator in Japan in collaboration with the Central Research Institute of Electric Power Industry (CRIEPI)."
- Acknowledgement sentence in full (p.1393): "We acknowledge the international modeling groups for providing their data for analysis, the Program for Climate Model Diagnosis and Intercomparison (PCMDI) for collecting and archiving the model data, the WCRP/CLIVAR Working Group on Coupled Models (WGCM), and their Coupled Model Intercomparison Project (CMIP) and Climate Simulation Panels for organizing the model data analysis activity, and the IPCC WG1 TSU for technical support."

Not found: Earth System Grid (ESG), ESGF, BADC, NCAR as a data partner, JSC, IGBP/AIMES.

## D. Participation

Counts stated in text (p.1386):
- "By early 2005, a total of 16 modeling groups from 11 countries participated with 23 models."
- "Subsequently, another modeling group has contributed data to CMIP3, so that the WCRP CMIP3 multimodel dataset now consists of 17 modeling groups from 12 countries and 24 models."

There is no participation TABLE. The model list appears as row labels in Fig. 1 (p.1387), "Data Availability Summary (as of 19 December 2006)". The figure gives model name and country only; NO institution names. Transcribed from the PDF page image (24 rows):

| # | Model (as labelled) | Country (as labelled) |
|---|---|---|
| 1 | BCC-CM1 | China |
| 2 | BCCR-BCM2.0 | Norway |
| 3 | CCSM3 | USA |
| 4 | CGCM3.1(T47) | Canada |
| 5 | CGCM3.1(T63) | Canada |
| 6 | CNRM-CM3 | France |
| 7 | CSIRO-Mk3.0 | Australia |
| 8 | ECHAM5/MPI-OM | Germany |
| 9 | ECHO-G | Germany/Korea |
| 10 | FGOALS-g1.0 | China |
| 11 | GFDL-CM2.0 | USA |
| 12 | GFDL-CM2.1 | USA |
| 13 | GISS-AOM | USA |
| 14 | GISS-EH | USA |
| 15 | GISS-ER | USA |
| 16 | INGV-SXG | Italy |
| 17 | INM-CM3.0 | Russia |
| 18 | IPSL-CM4 | France |
| 19 | MIROC3.2(hires) | Japan |
| 20 | MIROC3.2(medres) | Japan |
| 21 | MRI-CGCM2.3.2 | Japan |
| 22 | PCM | USA |
| 23 | UKMO-HadCM3 | UK |
| 24 | UKMO-HadGEM1 | UK |

Models per country (my tally from Fig. 1 labels; consistent with the text's "24 models", "12 countries"):
USA 7; Japan 3; Canada 2; China 2; France 2; UK 2; Germany 1 (+1 shared Germany/Korea); Korea 0 sole (+1 shared, ECHO-G); Australia 1; Italy 1; Norway 1; Russia 1.
12 countries = Australia, Canada, China, France, Germany, Italy, Japan, Korea, Norway, Russia, UK, USA.

Developing / newer participants visible in Fig. 1: China (2 models: BCC-CM1, FGOALS-g1.0), Russia (INM-CM3.0), Korea (joint ECHO-G). Not present: India, Brazil. The paper itself does NOT classify any modelling group as developing-country; its "developing countries" statements (pp.1392-1393) are about data USERS/analysts, not modelling groups.
The paper does not say which group was the late 17th group or which country was the 12th.

Experiment columns in Fig. 1: PIcntrl, PDcntrl, 20C3M, Commit, SRESA2, SRESA1B, SRESB1, 1%to2x, 1%to4x, Slab cntl, 2xCO2, AMIP (12 columns).

Analyst participation: "nearly 300 scientists had registered" by late 2004; "125 scientists from all over the world" presented at Hawaii (p.1386).

## E. Collaboration and trust

- Voluntary, best-effort contribution by modelling groups (p.1386): "The modeling groups proceeded to complete as many of the experiments as they could manage during 2004." and "Considerable resources (human and computing) were devoted to this project."
- Flexibility in the ask (p.1385): "single realizations were acceptable, but modeling groups were encouraged to run multimember ensembles"; forcings "as modeling groups deemed appropriate".
- Inclusiveness as design goal (p.1384): experiments "that could be performed by as many modeling groups as possible".
- Shared burden on the modelling groups: they were "asked to copy their model data onto the disks in netCDF format and then mail the disks to PCMDI" (p.1385); "modeling groups were asked to calculate and submit 10 indexes of extreme weather and climate events ... In all, nine of the modeling groups completed those calculations." (p.1391)
- Unfunded analysis (p.1386): "This was judged to be a considerable success, given the tight time frame and the fact that most scientists performed these analyses without additional funding or resources over and above what they already had in place (the exception being the CMEP investigators)."
- Access model: registration / permission. "By late 2004 nearly 300 scientists had registered to have access to the multimodel dataset" (p.1386); "researchers and students can obtain permission to access and analyze the AOGCM data" (p.1392); "For instructions regarding how to obtain access the multimodel dataset, see www-pcmdi.llnl.gov/ipcc/about_ipcc.php." (p.1393)
- Registered subprojects: the paper never describes the subproject mechanism in words. The only trace is the publications URL "www-pcmdi.llnl.gov/ipcc/subproject_publications.php" (pp.1386, 1392) and the phrase "initiation of analysis projects" (p.1386). The change from registered subprojects to open access is NOT described in this paper.
- Recruitment of analysts (p.1386): "Several announcements were made first by e-mail, and then in generally read publications that would reach the climate science community (e.g., Meehl et al. 2004)." (Meehl et al. 2004 = Eos, "Soliciting participation in climate model analyses leading to IPCC Fourth Assessment Report".)
- Credit to modelling groups: acknowledgement only ("We acknowledge the international modeling groups for providing their data for analysis", p.1393). No citation/credit policy, no terms of use text. Not found: terms of use wording.
- Reciprocal bargain explicitly stated: not found (the reciprocity is implicit only).

## F. Infrastructure and standards

- Format: netCDF (p.1385). Not found: CF conventions, CMOR, Data Reference Syntax, DOIs, quality control procedures, ESG, FTP/OPeNDAP, model documentation.
- Standard output request (p.1385): "An extensive list of fields was requested to be supplied to PCMDI by the modeling groups." Full list at www-pcmdi.llnl.gov/ipcc/standard_output.html. High-priority and low-priority fields; categories listed on pp.1385-1386 (monthly 2D/3D atmosphere, land, ocean, sea ice; daily 2D/3D atmosphere; 3-hourly 2D atmosphere; extremes indices). Also "some 6-hourly data generated to drive regional models" (p.1386).
- Shipping by hard disk (p.1385): "The volume of model data was so large that, in the international context, conventional online data transfer mechanisms became impractical. Therefore, modeling groups were sent hard disks and asked to copy their model data onto the disks in netCDF format and then mail the disks to PCMDI where the model data were downloaded and cataloged."
- Central archive at PCMDI (single repository). Name used in acknowledgements: "CMIP3 Multi-Model Data Archive at Lawrence Livermore National Laboratory" (p.1393).
- Volume: "PCMDI collected and archived more than 30 TB of model data by that time [early 2005]" (p.1386).
- Not found: download statistics, total registered users at time of writing (only "nearly 300" by late 2004 and "hundreds of scientists").

## G. Numbers

| Item | Value | Page |
|---|---|---|
| WGCM begins coordination, consulting IPCC WG1 co-chairs | late 2003 | 1384 |
| AR4 planning commenced | 2003 | 1384 |
| Experiments in the list | 12 numbered experiments | 1385 |
| Modelling groups ran experiments | "during 2004" | 1386 |
| Participation by early 2005 | 16 groups, 11 countries, 23 models | 1386 |
| Participation at time of writing | 17 groups, 12 countries, 24 models | 1386 |
| Data volume by early 2005 | "more than 30 TB" | 1386 |
| Registered scientists by late 2004 | "nearly 300" | 1386 |
| US CLIVAR CMEP funded analysis projects | 21 | 1386 |
| Hawaii workshop | 1-4 March 2005, IPRC, Univ. of Hawaii; 125 scientists presented | 1386 |
| Paper submission target for AR4 | "late spring 2004" as printed (probable typo for 2005) | 1386 |
| Papers submitted for AR4 assessment | "nearly 200" | 1386 |
| Papers in peer-reviewed literature at writing | "over 200" | 1386 |
| Fig. 1 snapshot date | 19 December 2006 | 1387 |
| TAR SRES scenarios | "about 30"; only A2 and B2 run | 1384 |
| Groups completing extremes indices | 9 | 1391 |
| Article in final form | 19 March 2007 | 1384 |

## H. Lessons and looking ahead

- What worked: lead time + coordination + a real archive (p.1384, quotes in A); open process widened the analyst base (pp.1392-1393); "nearly 200 papers" in time "judged to be a considerable success" (p.1386).
- Strains acknowledged: "considerable challenge" for PCMDI (p.1385); "Considerable resources (human and computing)" (p.1386); "tight time frame"; analysts mostly unfunded (p.1386); online transfer "impractical" so disks were mailed (p.1385); groups completed only "as many of the experiments as they could manage" (p.1386).
- Looking ahead (p.1393): maintained at PCMDI, overseen by WGCM Climate Simulation Panel "for at least the next several years"; "It will serve as a resource for climate science that promises to change the way students, developing country scientists, and experienced climate scientists perform analyses and learn about the climate system."
- Not found: explicit recommendations for the next phase; explicit discussion of infrastructure fragility or long-term funding.

## I. Quotable lines (verbatim; OCR spacing normalised)

1. "Open access to an unprecedented, comprehensive coordinated set of global coupled climate model experiments ... is changing the way researchers and students analyze and learn about climate." (p.1383, standfirst; ellipsis mine)
2. "The history of climate change modeling was first characterized in the 1980s by a number of distinct groups developing, running, and analyzing model output from their own models with little opportunity for anyone outside of those groups to have access to the model data." (p.1383)
3. "In consulting with the IPCC Working Group 1 cochairs, in late 2003 WGCM embarked on a process to coordinate a set of experiments covering many aspects of climate variability and change that could be performed by as many modeling groups as possible" (p.1384; sentence continues)
4. "PCMDI's role proved to be crucial in CMIP3, the largest international global coupled climate model experiment and multimodel analysis effort ever attempted." (p.1385)
5. "Therefore, modeling groups were sent hard disks and asked to copy their model data onto the disks in netCDF format and then mail the disks to PCMDI where the model data were downloaded and cataloged." (p.1385)
6. "This is the first time such a large set of AOGCM climate change simulations has been made openly available for analysis." (p.1392)
7. "Such an open process has allowed hundreds of scientists from around the world, many students, and researchers from developing countries, who had never before had such an opportunity, to analyze the model data and make significant contributions not only to the IPCC AR4, but to human knowledge of the workings of climate variability and climate change." (pp.1392-1393)
8. "This was judged to be a considerable success, given the tight time frame and the fact that most scientists performed these analyses without additional funding or resources over and above what they already had in place" (p.1386; sentence continues with a parenthesis about CMEP)

## J. Figures / tables worth showing

- Fig. 1 (p.1387): (a) Data Availability Summary as of 19 Dec 2006: 24 models (with country) x 12 experiments, coloured by data type; (b) number of ensemble members per model/experiment. Best single "who took part" graphic for CMIP3; shows the country spread and the unevenness (gaps) of best-effort contribution. Dense; would need cropping to the row labels.
- Fig. 2 (p.1388): multimodel mean global surface warming for 20C, B1, A1B, A2 and commitment runs, with number of models per phase. The iconic AR4 figure; shows the IPCC payoff. Caption notes model counts differ by period.
- Figs 3-8 (pp.1389-1393): science examples (Antarctic sea ice EOFs, tropospheric amplification, El Nino amplitude, Atlantic MOC, extremes, probabilistic warming). Useful only as "what the community did with open data" collage.
- No tables in the paper.

====================================================================
# PAPER 2. Taylor, Stouffer, Meehl (2012)
"An Overview of CMIP5 and the Experiment Design", BAMS, pp. 485-498, April 2012 (volume/issue 93(4) is from my general knowledge, not printed in the extracted text). DOI 10.1175/BAMS-D-11-00094.1. "In final form 28 September 2011" (p.485).
====================================================================
Written while CMIP5 was "now underway" (standfirst, p.485), so it is forward-looking: most infrastructure statements are in the future tense, and there are no final participation numbers.

## A. Purpose, motivation, IPCC relationship

Standfirst (p.485): "The fifth phase of the Climate Model Intercomparison Project (CMIP5), now underway, promises to produce a freely available state-of-the-art multimodel dataset designed to advance our knowledge of climate variability and climate change."
(Note: the standfirst prints "Climate Model Intercomparison Project"; the body text uses "Coupled Model Intercomparison Project".)

- Origin (p.485): "At a September 2008 meeting involving 20 climate modeling groups from around the world, the World Climate Research Programme's (WCRP) Working Group on Coupled Modelling (WGCM), with input from the International Geosphere-Biosphere Programme's (IGBP) Analysis, Integration and Modeling of the Earth System (AIMES) project, agreed to promote a new set of coordinated climate model experiments. These experiments comprise the fifth phase of the Coupled Model Intercomparison Project (CMIP5). The WGCM's endorsement of CMIP5 followed a planning stage involving extensive community input (Meehl and Hibbard 2007; Hibbard et al. 2007) that led to a consensus proposal to perform a suite of climate simulations that focus on major gaps in understanding of past and future climate changes."
- Three scientific aims (p.485): "CMIP5 will notably provide a multimodel context for 1) assessing the mechanisms responsible for model differences in poorly understood feedbacks associated with the carbon cycle and with clouds; 2) examining climate "predictability" and exploring the predictive capabilities of forecast systems on decadal time scales; and, more generally, 3) determining why similarly forced models produce a range of responses."
- AR4 -> AR5 link (p.485): "It is expected that some of the scientific questions that arose during preparation of the Intergovernmental Panel on Climate Change (IPCC) Fourth Assessment Report (AR4) will through CMIP5 be addressed in time for evaluation in the Fifth Assessment Report (AR5, scheduled for publication in late 2013)."
- Societal relevance (p.485): "The four CMIP5 scenario runs ... can be used as the basis for exploring climate change impacts and policy issues of considerable interest and relevance to society."
- Retrospective on CMIP3 as the openness turning point (pp.485-486): "CMIP5 builds on the successes of earlier phases of CMIP (see Meehl et al. 2000, 2005). In phase 3 (ca. 2004-present), for example, climate model output was for the first time released almost immediately upon completion of the runs so that scientists outside the modeling groups could provide a more timely and comprehensive analysis of the results. This unprecedented openness ushered in a "new era" in climate change research (Meehl et al. 2007). The CMIP3 multimodel dataset provided the basis for hundreds of peer-reviewed papers and played a prominent role in the IPCC's AR4 assessment of climate variability and climate change."
- CMIP4 (p.486): "During phase 4 of CMIP (Meehl et al. 2007), additional simulations were performed that could be used to separate anthropogenic and natural influences on twentieth-century climate."
- THE key governance statement on CMIP vs IPCC (p.486): "The ongoing CMIP activities are organized by the WGCM, which represents the modeling groups. As part of the planning process, the WGCM received substantial input from potential users of the model output, some of whom are outside the traditional climate research community (e.g., scientists studying climate change impacts and policy makers). The experiments comprising CMIP5 were proposed, discussed, and prioritized by climate modelers working closely with other climate scientists and the biogeochemistry community. Figure 1 shows the international organizations that have a formal interest in CMIP. The WCRP, through the WGCM, coordinates CMIP. The climate research based on CMIP is performed by a broad climate research community, and results of that research can inform major assessment activities, such as the ongoing IPCC process."
  - As stated: CMIP is coordinated by WCRP via WGCM; the IPCC is a downstream consumer ("can inform"), not the organiser. Fig. 1 caption: "The relationship of CMIP5 to organizations established to coordinate climate research activities internationally and to the IPCC, the modeling centers, and the climate research community."
- Beyond AR5 (p.486): "CMIP5 provides a framework for coordinated climate change experimentation that over the next several years (and well beyond the scheduled publication date of the IPCC AR5) promises to yield new insights about the climate system".
- IPCC inputs to planning: footnote 1 (p.486) lists "an IPCC Expert Meeting on New Scenarios (Noordwijkerhout, the Netherlands, in September 2007)" among contributing meetings. IPCC TGICA request for hourly fields was rejected (p.491): "The IPCC's Task Group on Data and Scenario Support for Impact and Climate Analysis (TGICA), for example, suggested that a few fields be sampled hourly (see IPCC TGICA 2007). This request was in the end rejected, partly because the modelers have little confidence in the ability to represent behavior accurately at hourly time scales and partly for practical reasons (i.e., the data volume would be overwhelming)."
- Serving all three WGs (pp.491, 493): "For earlier CMIP phases, the model output was primarily meant for use by researchers studying the physical climate system and for assessment, subsequently, by Working Group 1 (WG1) of the IPCC. To serve scientists working in areas more typically associated with WG2 and WG3 of the IPCC (i.e., impacts, adaptation, and mitigation), a subset of the CMIP model output was transferred to the IPCC Data Distribution Centre, where it was jointly hosted by the British Atmospheric Data Centre (BADC) and Deutsches Klimarechenzentrum (DKRZ). For CMIP5, PCMDI has again been given responsibility for the model output archive. To serve all three IPCC working groups, PCMDI has been working with BADC, DKRZ and other climate data centers to establish a unified data archive. This alliance of major data centers promises to reduce past delays in making model output available to scientists outside the WG1 climate research community."
- Summary (p.496): "Most modeling groups worldwide are participating in CMIP5, and their simulations are expected not only to be useful to research scientists in a variety of climate-related disciplines but also of relevance to national and international assessments of climate science (e.g., the IPCC AR5)."
- Success criterion (pp.496-497): "CMIP5 will ultimately be judged on the research it enables. If scientists can successfully obtain CMIP5 model output from the archive and use it to address fundamental scientific questions concerning climate and climate change, and if results of that research are published and inform key scientific assessments (e.g., the IPCC AR5), then CMIP5 should be considered a success."
- Scenarios: RCPs (Moss et al. 2010) replace SRES; "For CMIP5, four RCPs have been formulated" (pp.488-489).

## B. People

Authors (p.485):
| Author | Affiliation as stated |
|---|---|
| Karl E. Taylor (corresponding; "PCMDI, Lawrence Livermore National Laboratory, P.O. Box 808, L-103, Livermore, CA 94550") | Lawrence Livermore National Laboratory, Livermore, California |
| Ronald J. Stouffer | NOAA/Geophysical Fluid Dynamics Laboratory, Princeton, New Jersey |
| Gerald A. Meehl | National Center for Atmospheric Research, Boulder, Colorado |

Acknowledgements (p.497), verbatim: "There are many individuals who have contributed in substantive ways to the CMIP5 experiment design. Pierre Friedlingstein, Olivier Boucher, Mark Webb, Jonathan Gregory, and Myles Allen have made particularly important suggestions and comments that have substantially altered and improved the design of the suite of long-term experiments. Additional helpful suggestions have been provided by Sandrine Bony, Pascale Braconnot, Peter Cox, Veronika Eyring, Greg Flato, Nathan Gillett, Marco Giorgetta, Bala Govindasamy, Wilco Hazeleger, Gabi Hegerl, Chris Jones, Gareth Jones, Masihide Kimoto, Ben Kirtman, Corinne LeQuéré, David Lobell, Jason Lowe, Mike MacCracken, John Mitchell, James Murphy, Tim Palmer, Ben Santer, Cath Senior, Detlef Stammer, Bjorn Stevens, Tim Stockdale, Dáithí Stone, Peter Stott, and Keith Williams. We likely have omitted here several other contributors to CMIP5, and to them we apologize."
- Names are as printed ("Masihide Kimoto", "Corinne LeQuéré"); no affiliations or roles are given for any of them. 5 "particularly important" + 29 "additional" = 34 named individuals.
- All are thanked for the EXPERIMENT DESIGN; nobody is thanked for infrastructure/data.

People identifiable only via citations (not roles stated in text): Williams et al. 2011 (ESGF software framework); Guilyardi et al. 2011 (METAFOR documentation); Meehl and Hibbard 2007 / Hibbard et al. 2007 (planning strategy); Griffies et al. 2009 (ocean output request); Moss et al. 2010 (RCPs); Lamarque et al. 2010 (emissions); Bony et al. 2011 (CFMIP); Braconnot et al. 2011 (PMIP); Jones, Giorgi, Asrar 2011 (CORDEX); Kravitz et al. 2011 (GeoMIP); Gates 1992 (AMIP).

Not found: CMIP Panel membership or chair; WGCM chairs; any named PCMDI staff other than Taylor; any named ESG/ESGF developer in the text (only the "Williams et al. 2011" citation).

## C. Institutions and funders

Organising / coordinating bodies:
- WCRP WGCM ("Working Group on Coupled Modelling"): endorsed CMIP5 Sept 2008; "organized by the WGCM, which represents the modeling groups" (pp.485-486).
- IGBP AIMES: "with input from" (p.485); joint WGCM-AIMES meeting Sept 2006 (fn 1, p.486).
- WGSIP: "The near-term experiments have been formally organized through a new collaboration between the WGCM and the Working Group on Seasonal to Interannual Prediction (WGSIP)." (p.489). Also cites "CMIP-WGCM-WGSIP Decadal Climate Prediction Panel 2011" (p.495).
- Fig. 1 (p.486) boxes, read from the PDF image: United Nations; ICSU (International Council for Science); UNESCO; WMO; UNEP; IOC (Intergovernmental Oceanographic Commission); IPCC; WCRP; WGCM (labelled "Working Group on Coupled Modeling"); "climate research community"; "Climate modelers"; "PCMDI-managed CMIP simulation data archive". [My reading of the arrows: UN -> UNESCO, WMO, UNEP; UNESCO -> IOC; ICSU, IOC and WMO -> WCRP; WMO and UNEP -> IPCC; WCRP -> WGCM; WGCM <-> climate modelers and the archive; climate modelers -> archive (heavy arrow); archive -> climate research community (heavy arrow); climate research community -> IPCC and -> WGCM. Verify arrows against the figure before redrawing.]
- Planning meetings (fn 1, p.486): "Notable contributions came from an Aspen Global Change Institute workshop (July 2006), a joint WGCM-AIMES meeting (September 2006), a Snowmass Energy Modeling Forum (July 2007), an IPCC Expert Meeting on New Scenarios (Noordwijkerhout, the Netherlands, in September 2007), an International Detection and Attribution Group (IDAG) meeting (Boulder, Colorado, in January 2008), WGCM meetings (Hamburg, Germany, in September 2007; Paris, France, in September 2008), a Working Group on Numerical Experimentation (WGNE) meeting (Montreal, Quebec, Canada, in November 2008), and individuals who have commented on various versions of Taylor et al. (2009)."
- Contributing MIPs/communities: CFMIP, PMIP, C4MIP (approach), AC&C; "Integrated Assessment Modeling Consortium working with the AC&C community has provided the concentrations, emissions, and time-evolving land use changes" (p.489); CLIVAR WGOMD (Griffies et al. 2009 ocean output, p.490 and refs); "ad hoc groups of interested individuals pooled their expertise and eventually reached a consensus on the most important variables to archive" (p.490).
- Spin-offs: CORDEX, GeoMIP (pp.486-487).

Host / infrastructure:
- PCMDI: CMIP3 "central repository managed by" PCMDI (p.491); "For CMIP5, PCMDI has again been given responsibility for the model output archive." (p.493). Who gave the responsibility is not stated.
- ESG / ESGF / GO-ESSP (p.491): "The international effort to create this "federated archive" was initiated under the Earth System Grid (ESG) project (http://esg-pcmdi.llnl.gov) led by PCMDI and is being advanced through the Earth System Grid Federation (ESGF; http://esgf.org/wiki/ESGF_Overview; Williams et al. 2011), established under the Global Organization for Earth System Science Portals (GO-ESSP; http://go-essp.gfdl.noaa.gov/)."
- Partners named: BADC and DKRZ "and other climate data centers" (p.493). Not found: NCAR, NCI, WDCC, ORNL, NASA/JPL, IPSL, or any other ESGF node named.
- METAFOR (p.491): "The Common Metadata for Climate Modelling Digital Repositories (METAFOR) project (see http://metaforclimate.eu/; Guilyardi et al. 2011) has taken the lead in creating a conceptual framework for organizing additional detailed information about the models and their simulations, and has created a questionnaire that the modeling groups are filling out to input the information into a searchable database."
- IPCC DDC hosted jointly by BADC and DKRZ (p.493).

Funders (p.497): "Work by K. E. Taylor is supported by the Regional and Global Climate Modeling Program of the U.S. Department of Energy (DOE) Office of Science and was performed under the auspices of the U.S. DOE by Lawrence Livermore National Laboratory under Contract DE-AC52-07NA27344."
- Not found: funders of ESG/ESGF, of METAFOR (EU not stated), or of the modelling groups. Not found: JSC, CLIVAR as an organiser (CLIVAR appears only via CLIVAR Exchanges citations and WGOMD).

## D. Participation

No table of models or groups. Only aggregate statements:
- "a September 2008 meeting involving 20 climate modeling groups from around the world" (p.485)
- "More than 20 modeling groups are performing CMIP5 simulations using more than 50 models." (p.486)
- "for CMIP5 only 2 out of more than 30 models will have a resolution this coarse" (ocean, p.490) [a count of coupled/ocean models, not the total]
- "Most modeling groups worldwide are participating in CMIP5" (p.496)
- Widening participation via time-slice option (p.487): "In comparison with previous CMIP phases, the time-slice option allows a wider range of modeling groups to participate in CMIP5 (e.g., in weather forecast centers)."
Not found: list of groups, institutions, countries, country count, any mention of developing-country modelling groups.
(Table 1, pp.492-493, is a list of EXPERIMENTS, not models.)

## E. Collaboration and trust

- Consensus process: "a planning stage involving extensive community input ... that led to a consensus proposal" (p.485); core/tier division "based in part on consensus prioritization" (p.487); "attempt to address major priorities of several different communities and incorporates some of the ideas and suggestions of many individuals and from a number of workshops and meetings" (p.486).
- Resource realism (p.486): "The CMIP5 simulations were planned knowing that resource limitations would have to be carefully considered. Clearly, not all possible experiments of interest could be included."
- Not exclusive (p.486): "CMIP5 is not meant to be comprehensive or exclusive. Rather, various groups and interested parties are developing additional experiments that build on or augment the CMIP5 experiments."
- The bargain with modelling groups, core vs tiers (pp.487-488): "Although a group may choose to perform only the long-term core or only the near-term core of experiments, in each case the complete set of core simulations is expected to be completed. The intent is to generate a sufficiently large set of runs to enable a systematic model intercomparison within each type of experiment and thereby produce a credible multimodel dataset for analysis." and "the modeling groups will perform the core integrations first, followed by a selection of the tier 1 and tier 2 integrations, depending on their interests and available resources."
- Modelling groups' data-preparation burden (CMIP3 retrospective, p.491): "In CMIP3, modeling centers restructured and rewrote their model output in a standard way and then shipped it to a central repository managed by the Program for Climate Model Diagnosis and Intercomparison (PCMDI)." Plus the METAFOR questionnaire "that the modeling groups are filling out" (p.491).
- Terms of use and registration (p.493): "To obtain output from the CMIP5 archive, users must first register, indicating how the data will be used and agreeing to specific "terms of use" (see http://cmip-pcmdi.llnl.gov/cmip5/terms.html). Some of the modeling groups will release their data for "unrestricted" use, whereas others will limit use to "noncommercial research and educational" purposes. A user who is planning to engage in some commercial activity using the data will be given access only to model output that is meant for unrestricted use. Through the registration mechanism, it will be possible to inform users of errors found in model output and of data that have been retracted or updated."
  - So licensing is set per modelling group (two classes), and registration doubles as an errata channel.
- The reciprocal obligation on users, stated explicitly (p.497): "In addition, if these scientists discover aspects of a simulation that are surprising, puzzling, or simply at odds with observations, then they are under obligation to report this information back to the responsible modeling group. In this way, those whose research benefits from CMIP5 can assist scientists at the modeling centers who are working to devise and implement model improvements necessary for the further advancement of climate science."
- Openness: "freely accessible through data portals (or gateways)" (p.491); "The CMIP5 model output is freely available to all researchers" (p.496).
- Immediate release in CMIP3 (pp.485-486, quoted in A).
- Not found: the words "subproject" or any description of the CMIP3 registered-subproject system or of its removal; registration counts; how credit/citation to modelling groups is handled (other than the terms-of-use URL); DOIs.

## F. Infrastructure and standards

- Standardised output: CMIP3 centres "restructured and rewrote their model output in a standard way"; "For CMIP5, the output will again be formatted in a common way" (p.491). "A key to CMIP5's usefulness is that all model output conforms to community standards and is placed in an archive that appears to users as a single unified database. This makes analysis of the multimodel ensemble nearly as easy as analysis of a single model." (p.496)
- Central -> federated (p.491): "The enormous volume of model output expected from CMIP5 has required a rethinking of the traditional strategy for sharing data across the research community." ... "to reduce shipment of huge data volumes, the data will be archived in data nodes distributed at modeling centers and data centers near where the model output is produced. The nodes will be linked together and the model output will be freely accessible through data portals (or gateways) integrated in a way that retains much of the convenience of a single repository."
- Access path (p.493): "Once registered, a user can access CMIP5 model output through the PCMDI data portal (http://pcmdi3.llnl.gov/esgcet/home.htm) or through any of the other ESG federated gateways." Search facets: "model, variable, experiment, frequency (e.g., monthly, daily, 3 hourly), and modeling realm (e.g., atmosphere, ocean, sea ice)". Experiment "labels" (Table 1) "will be displayed by the ESG search engine and will appear in the CMIP5 data archive".
- Server-side processing promised (p.494): "there soon will be enhanced capabilities to do some "server side" calculations, which, for example, will make it possible to extract data from a limited region or to compute means (zonal, temporal, etc.), thereby substantially reducing the data volume before downloading it."
- Requested output (pp.490-491): "Through a multiyear process during which input on which variables should be saved was solicited from various potential users, a final list of "requested" output was compiled (consistent with practical constraints on data storage and transfer)." Variable counts: "atmosphere (60), ocean (77), land surface and carbon cycle (58), ocean biogeochemistry (74), sea ice (38), land ice and snow (14), and clouds (100)"; "monthly means (390) ... annual means (57), daily means (53), or sampled every 3 or 6 h (23 and 6, respectively)"; "annual cycle climatologies (22)". COSP satellite-simulator output requested (p.490).
- Documentation (p.491): "One of the limitations of CMIP3 was that documentation of the models and details of the experiment conditions (e.g., which greenhouse gases were included in which models) were difficult to obtain. For CMIP5 there is an increased emphasis on providing better documentation. Compared to CMIP3, the model output files themselves include more complete descriptions of the experiment conditions (e.g., a list of "forcings" and a record of which "parent" simulation provided the initial conditions)." Plus METAFOR questionnaire.
- Errata/versioning: via registration, users informed "of errors found in model output and of data that have been retracted or updated" (p.493).
- Volumes (p.491): "The total amount of CMIP3 model data archived was about 36 TB." CMIP5: "an estimate of total data volume exceeding 3 PB (1 PB = 10^6 GB), nearly 100 times the volume of CMIP3 data."
- NOT FOUND by name anywhere in the paper: netCDF, CF conventions, CMOR, Data Reference Syntax (DRS), DOIs, quality control (QC) procedures, replication, hard disks/FTP/GridFTP, download statistics, number of registered users. (Only the generic "community standards", "formatted in a common way", and official experiment "labels".)

## G. Numbers

| Item | Value | Page |
|---|---|---|
| Planning meetings | July 2006 (Aspen) to Nov 2008 (WGNE Montreal) | 486 fn 1 |
| WGCM endorsement meeting | September 2008 (Paris, per fn 1), "20 climate modeling groups" | 485, 486 |
| Experiment design document | Taylor et al. 2009, PCMDI Rep., 33 pp. | 487, 498 |
| AR5 | "scheduled for publication in late 2013" | 485 |
| CMIP3 period | "ca. 2004-present" | 485 |
| CMIP5 participation (in progress) | "More than 20 modeling groups", "more than 50 models" | 486 |
| RCPs | 4 (RCP2.6, 4.5, 6, 8.5); core = RCP4.5 and RCP8.5 | 488-489 |
| Experiments in Table 1 | 35 rows by my count (28 on p.492 + 7 on p.493); footnote c adds two more (esmFixClim2, esmFdbk2); decadal rows are families of start dates | 492-493 |
| CMIP3 output per group | "on average 1,750 yr" from first ensemble member; "nearly 2,800 yr on average" incl. all members; range "500-8,400 yr with a median of 2,200 yr" | 491 |
| CMIP3 volume | "about 36 TB" | 491 |
| CMIP5 core minimum | "~2,300 yr" | 491 |
| CMIP5 volume estimate | "exceeding 3 PB", "nearly 100 times" CMIP3 | 491 |
| Resolution | atmosphere 0.5-4 deg, ocean 0.2-2 deg; "roughly half" of CMIP5 atmospheres finer than 1.3 deg vs "only one" in CMIP3 | 490 |
| Requested variables by realm | 60/77/58/74/38/14/100 (sum 421, my arithmetic) | 491 |
| CMIP3 papers | "hundreds of peer-reviewed papers" | 486 |
| Article in final form | 28 September 2011 | 485 |
Not found: data submission deadlines, AR5 paper cut-off dates, users, downloads.

## H. Lessons and looking ahead

- CMIP3 lessons the paper names: immediate release worked ("unprecedented openness", p.486); documentation was a weakness (p.491); a single central repository does not scale to PB (p.491); delays in reaching WG2/WG3 communities ("promises to reduce past delays", p.493).
- Strains: resource limits on what can be asked of groups (p.486); requested output "far from exhaustive", TGICA hourly request rejected because "the data volume would be overwhelming" (p.491); complexity for users, "what initially may seem like a baffling collection of model output" (p.494); decadal prediction is "exploratory" (p.490).
- Infrastructure caveat is implicit only: almost everything about ESG/ESGF is in future tense ("will be archived", "will be linked", "there soon will be"). The paper does NOT discuss ESGF fragility, outages, or funding. Not found.
- User cautions (pp.494-496): unforced variability, climate drift/bias correction, climate noise and downscaling ("more detail does not automatically imply better information", p.496), interpretation of the multimodel ensemble.
- Looking ahead: CMIP5 as a framework "well beyond" AR5 (p.486); success "judged on the research it enables" (p.496); users owe feedback to modelling groups (p.497).

## I. Quotable lines (verbatim)

1. "In phase 3 (ca. 2004-present), for example, climate model output was for the first time released almost immediately upon completion of the runs so that scientists outside the modeling groups could provide a more timely and comprehensive analysis of the results." (pp.485-486)
2. "This unprecedented openness ushered in a "new era" in climate change research (Meehl et al. 2007)." (p.486)
3. "The WCRP, through the WGCM, coordinates CMIP. The climate research based on CMIP is performed by a broad climate research community, and results of that research can inform major assessment activities, such as the ongoing IPCC process." (p.486)
4. "The ongoing CMIP activities are organized by the WGCM, which represents the modeling groups." (p.486)
5. "The enormous volume of model output expected from CMIP5 has required a rethinking of the traditional strategy for sharing data across the research community." (p.491)
6. "A key to CMIP5's usefulness is that all model output conforms to community standards and is placed in an archive that appears to users as a single unified database. This makes analysis of the multimodel ensemble nearly as easy as analysis of a single model." (p.496)
7. "CMIP5 will ultimately be judged on the research it enables." (p.496)
8. "In this way, those whose research benefits from CMIP5 can assist scientists at the modeling centers who are working to devise and implement model improvements necessary for the further advancement of climate science." (p.497)
Spare: "CMIP5 is not meant to be comprehensive or exclusive." (p.486); "One of the limitations of CMIP3 was that documentation of the models and details of the experiment conditions ... were difficult to obtain." (p.491)

## J. Figures / tables worth showing

- Fig. 1 (p.486): organisation chart linking UN/ICSU/UNESCO/WMO/UNEP/IOC -> WCRP -> WGCM, the IPCC, climate modelers, the "PCMDI-managed CMIP simulation data archive" and the climate research community. THE figure for the "CMIP is WCRP research, IPCC is a consumer" point, and it places the archive (infrastructure) and the community in one diagram, i.e. the talk's two foundations.
- Fig. 2 (p.488): CMIP5 long-term experiments, core / tier 1 / tier 2 concentric "bullseye". Shows the negotiated core-plus-optional bargain with modelling groups.
- Fig. 3 (p.488): decadal prediction experiments, same layout. Lower priority.
- Table 1 (pp.492-493): experiments with official CMIP5 labels, model type, purpose. Illustrates standardised vocabulary (labels as search terms); too dense for a slide except as a texture image.

====================================================================
# CROSS-PAPER FLAGS (surprising, contradictory, uncertain)
====================================================================
1. CMIP3 volume: Meehl 2007 says "more than 30 TB" by early 2005 (p.1386); Taylor 2012 says total "about 36 TB" (p.491). Consistent, but different snapshots; cite the one you mean.
2. "late spring 2004" paper deadline (Meehl p.1386) is internally inconsistent with a March 2005 workshop; almost certainly a typo for 2005. Confirmed as printed.
3. Initiative vs request: neither paper says the IPCC requested the CMIP3 archive. Meehl 2007 says WGCM acted "In consulting with the IPCC Working Group 1 cochairs"; PCMDI "agreed to take on" the archive. If the talk says "the IPCC asked", that needs another source.
4. Neither paper describes the CMIP3 "registered subproject" system or the move to open access. Meehl 2007 says only "registered" and "obtain permission"; the word "subproject" appears only inside a URL. Needs another source.
5. Neither paper mentions CMOR, CF, or DOIs by name; Taylor 2012 also never says "netCDF" or "DRS". Meehl 2007 says only "netCDF format". Standards claims for slides need other sources (e.g. Taylor et al. 2009 design doc, Williams et al. 2011).
6. Taylor 2012 gives no model/group/country list and no final counts (only "more than 20 ... groups", "more than 50 models", "20" groups at the Sept 2008 meeting). CMIP5 country statistics need another source.
7. ESGF partners named in Taylor 2012 are only PCMDI, BADC, DKRZ "and other climate data centers". NCAR/NCI etc. are not named.
8. CMIP phase accounting: Taylor 2012 refers to "phase 4 of CMIP (Meehl et al. 2007)" for detection/attribution runs, citing the CMIP3 paper, which itself never uses the term CMIP4.
9. Name variants: Meehl 2007 expands WGCM as "Working Group on Coupled Models"; Taylor 2012 text says "Coupled Modelling"; Taylor Fig. 1 says "Coupled Modeling". Taylor's standfirst says "Climate Model Intercomparison Project", body says "Coupled Model Intercomparison Project". Meehl 2007 calls WGCM "WCRP/CLIVAR"; Taylor 2012 attributes it to WCRP only.
10. Meehl 2007's "developing countries" claims concern data users, not modelling groups, and are unquantified ("hundreds of scientists ... many students, and researchers from developing countries").
11. Model list for CMIP3 comes from Fig. 1 row labels (read from a page image, dated 19 Dec 2006), which give country but no institution. Institution names for a slide need another source (e.g. AR4 WG1 Table 8.1). ECHO-G is labelled "Germany/Korea", which is how 12 countries are reached.
12. Fig. 1 arrows in Taylor 2012 were read from an image; verify before redrawing.
