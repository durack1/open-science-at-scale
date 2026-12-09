# ESGF history, ESGF-NG, and WCRP-CMIP Zenodo community: research notes

Compiled 2026-11-27. Web sources only.

Verification labels
- VERIFIED-TEXT: I read the document text myself (PDF text extraction, API JSON, or slide image).
- VERIFIED-META: citation metadata confirmed against Crossref or Zenodo API; body text not read.
- VERIFIED-FETCH: page read through a fetch tool that returns a model-written summary with short quotes; quotes are as returned by that tool, not independently re-read.
- SNIPPET: search-result snippet only; page not read.

Access note: wcrp-cmip.org returned HTTP 403 to automated fetching. Nothing in these notes was read from that site; items attributed to it are SNIPPET only. (One retry with a browser-style user agent was made in error; it returned only a challenge stub, which was deleted unread.)

---------------------------------------------------------------------

## 1. Published papers / reports on ESGF history and architecture

### 1a. Classic papers (all exist; citations confirmed against Crossref)

1. Bernholdt, D., Bharathi, S., Brown, D., Chanchio, K., Chen, M., Chervenak, A., et al. (2005). The Earth System Grid: Supporting the Next Generation of Climate Modeling Research. Proceedings of the IEEE, 93(3), 485-495. https://doi.org/10.1109/JPROC.2004.842745 -- journal article. VERIFIED-META.
2. Williams, D. N., Ananthakrishnan, R., Bernholdt, D. E., Bharathi, S., Brown, D., Chen, M., et al. (25 authors) (2009). The Earth System Grid: Enabling Access to Multimodel Climate Simulation Data. Bulletin of the American Meteorological Society, 90(2), 195-206. https://doi.org/10.1175/2008BAMS2459.1 -- journal article. VERIFIED-META.
3. Cinquini, L., Crichton, D., Mattmann, C., Harney, J., Shipman, G., Wang, F., et al. (20 authors) (2014). The Earth System Grid Federation: An open infrastructure for access to distributed geospatial data. Future Generation Computer Systems, 36, 400-417. https://doi.org/10.1016/j.future.2013.07.002 -- journal article. VERIFIED-META.
4. Williams, D. N., Balaji, V., Cinquini, L., Denvil, S., Duffy, D., Evans, B., et al. (10 authors) (2016). A Global Repository for Planet-Sized Experiments and Observations. Bulletin of the American Meteorological Society, 97(5), 803-816. https://doi.org/10.1175/BAMS-D-15-00132.1 -- journal article. VERIFIED-META.
   NOTE: the 2016 BAMS paper's real title is "A Global Repository for Planet-Sized Experiments and Observations". I found no BAMS paper titled "Strategic roadmap for the Earth System Grid Federation"; do not cite it under that title in BAMS.
5. Balaji, V., Taylor, K. E., Juckes, M., Lawrence, B. N., Durack, P. J., Lautenschlager, M., Blanton, C., Cinquini, L., Denvil, S., Elkington, M., Guglielmo, F., Guilyardi, E., Hassell, D., Kharin, S., Kindermann, S., Nikonov, S., Radhakrishnan, A., Stockhause, M., Weigel, T., and Williams, D. (2018). Requirements for a global data infrastructure in support of CMIP6. Geosci. Model Dev., 11, 3659-3680. https://doi.org/10.5194/gmd-11-3659-2018 -- journal article. VERIFIED-META + VERIFIED-FETCH.
   Quote (abstract, via fetch): the WGCM Infrastructure Panel "was formed in 2014 in response to the explosive growth in size and complexity" of CMIPs.
6. Petrie, R., Denvil, S., Ames, S., Levavasseur, G., Fiore, S., Allen, C., et al. (38 authors) (2021). Coordinating an operational data distribution network for CMIP6 data. Geosci. Model Dev., 14, 629-644. https://doi.org/10.5194/gmd-14-629-2021 -- journal article. VERIFIED-META + VERIFIED-FETCH.
   Quotes (via fetch): "It is anticipated that CMIP6 will produce approximately 20 PB of data to be published and distributed via the ESGF."; "compared to 2 PB of data for CMIP5 and 40 TB for CMIP3."; "an increased number of experiments from 11 in CMIP3 to 97 in CMIP5 and now to 312 experiments in CMIP6"; "In 2016 the WIP requested the establishment of the CMIP Data Node Operations Team (CDNOT)"; "a series of five data challenges were undertaken by the members of the CDNOT between January and June 2018".
7. Context: Taylor, Stouffer and Meehl (2012) An Overview of CMIP5 and the Experiment Design, BAMS 93(4), 485-498, https://doi.org/10.1175/BAMS-D-11-00094.1; Eyring et al. (2016) Overview of the CMIP6 experimental design and organization, GMD 9, 1937-1958, https://doi.org/10.5194/gmd-9-1937-2016. VERIFIED-META.

### 1b. Kershaw (CEDA/STFC) authored or co-authored

8. Kershaw, P., Abdulla, G., Ames, S., and Evans, B. (2020). ESGF Future Architecture Report (v1.1). LLNL technical report LLNL-TR-812915. Zenodo https://doi.org/10.5281/zenodo.3928222 (concept DOI; version DOI 10.5281/zenodo.3928223, published 2020-07-02); also OSTI https://doi.org/10.2172/1643759 -- technical report. VERIFIED-META (Zenodo API + Crossref); report number LLNL-TR-812915 is SNIPPET.
   Zenodo description (VERIFIED-TEXT): "This document reports the findings of the Earth System Grid Federation Future Architecture Face-to-Face Meeting held in the UK 5-7 November 2019, attended by technical representatives from the ESGF partner organisations."
   This is the origin document for the redesign ("In 2019, a major redesign of ESGF was initiated" -- CMIP 2026 workshop slides, item 12 below).
9. Kershaw, P., Abdulla, G., Ames, S., Evans, B., Landry, T., Lautenschlager, M., Balaji, V., and Levavasseur, G. (2020). Evolution and Future Architecture for the Earth System Grid Federation. EGU General Assembly 2020, EGU2020-18310. https://doi.org/10.5194/egusphere-egu2020-18310 -- conference abstract. Slides: https://doi.org/10.5281/zenodo.3895832 -- presentation. VERIFIED-META.
10. Kershaw, P. (2021). Earth System Grid Federation Status and Plans - European Perspective. Presented at WGCM-24, December 2021. https://doi.org/10.5281/zenodo.5930437 -- presentation. VERIFIED-META. Also Kershaw, P. (2021) Earth System Grid Federation Future Architecture, Copernicus, Cloud and ESA (ClimateData.ca meeting), https://doi.org/10.5281/zenodo.5930348 -- presentation. VERIFIED-META.
11. Evans, R., Poulter, D., Kershaw, P., Foster, I., Ananthakrishnan, R., Hoffman, F., Radhakrishnan, A., Kinderman, S., Ames, S., and Westwood, D. (2025). ESGF Next Generation and preparations for CMIP7. EGU General Assembly 2025, Vienna, 27 Apr-2 May 2025, EGU25-19453. https://doi.org/10.5194/egusphere-egu25-19453 -- conference abstract. VERIFIED-TEXT (abstract text from Crossref). Kershaw AND Hoffman are both co-authors: the best single citable source for ESGF-NG.
    Quotes: "In operation since 2009, it was the first decentralised climate data repository of its kind, storing and serving many petabytes of data across tens of global and region data centre partners."
    "Over the last five years, the system has been fully rearchitected, introducing a cloud-ready deployment architecture and a new system for distributed search"
    "The new system adopts a centralised model, with two search nodes, one in the US and one in Europe each hosted on public cloud. These two nodes are synchronised together using a new event-driven architecture."
    "In ESGF-NG data is shared between nodes as messages in the form of STAC Item records"
12. Mizielinski, M., Anstey, J., Kershaw, P., Pascoe, C., Radhakrishnan, A., Schupfner, M., and Hoffman, F. (2026). Accessing and using CMIP data. Slides, CMIP 2026 Community Workshop (Kyoto), 10 March 2026. https://doi.org/10.5281/zenodo.19697086 -- presentation. VERIFIED-TEXT. Kershaw AND Hoffman co-authors.
    Quotes: "Earth System Grid Federation (ESGF) is an international consortium and a globally distributed data infrastructure ... In 2019, a major redesign of ESGF was initiated."
    "Identity and Access Management - you do NOT need an open ID system, now done via institutional logins including GitHub"
    "STAC catalogue - Metagrid upgraded to support this"; "2 STAC catalogues will be kept in sync"
    Architecture diagram labels: "West Catalogue Globus, US" / "East Catalogue CEDA, UK", "Message Queue", "Publisher", "Tier 1 Data Node", clients "Metagrid", "Intake-ESGF", "esgpull".
    CMIP phase dates on slide: "CMIP5 (2011-2016) - Data retained publicly, but may not be available via next generation ESGF"; "CMIP6 (2018-2025) - Data available, closed to new publications in April 2025"; "CMIP6Plus (2024, ongoing)"; "CMIP7 - Coming soon!"
13. Mizielinski, M., Durack, P. J., Ames, S., Kershaw, P., Dingley, B., and O'Rourke, E. (2025). CMIP6 Publication Closure. Technical note, dated 07 April 2025. https://doi.org/10.5281/zenodo.15546514. VERIFIED-TEXT.
    Quote: "we have decided to close the ESGF CMIP6 project to further publications on Monday 7th April 2025. This will enable the limited ESGF and CMIP resources to be redirected to developing the next-generation infrastructure to support CMIP7 activities."
14. Durack, P. J., Taylor, K. E., Gleckler, P. J., Meehl, G. A., Lawrence, B. N., Covey, C., Stouffer, R. J., Levavasseur, G., Ben-Nasser, A., Denvil, S., Stockhause, M., Gregory, J. M., Juckes, M., Ames, S. K., Antonio, F., Bader, D. C., Dunne, J. P., Ellis, D., Eyring, V., Fiore, S. L., Joussaume, S., Kershaw, P., Lamarque, J.-F., Lautenschlager, M., Lee, J., Mauzey, C. F., Mizielinski, M., Nassisi, P., Nuzzo, A., O'Rourke, E., Painter, J., Potter, G. L., Rodriguez, S., and Williams, D. N. (2025). The Coupled Model Intercomparison Project (CMIP): Reviewing project history, evolution, infrastructure and implementation. EGUsphere [preprint]. https://doi.org/10.5194/egusphere-2024-3729 -- preprint (Kershaw co-author). VERIFIED-META + VERIFIED-FETCH.
    CAUTION: I could not confirm a final GMD DOI for this paper. Crossref returned only the preprint and the EGUsphere page (via fetch) showed no final-paper link. The CMIP Annual Report 2024-2025 cites it as "(Durack et al., 2025 GMD)". Confirm the final citation from the author's own records before using a GMD volume/page.
    Companion code/data: https://doi.org/10.5281/zenodo.20361900 (v1.2.2, 2026-05-24; release note "Update all upstreams WoS/GSch, ESGF numbers 23 May 2026"). VERIFIED-TEXT (Zenodo metadata).
15. Stephens, A., Kershaw, P., Iwi, A., Jones, M., Lawrence, B., Massey, N., Petrie, R., Pryor, M., et al. (2020). Cloud futures for CMIP data - Evaluating object storage models and re-evaluating federation for data distribution. AGU Fall Meeting 2020, IN032-02. https://doi.org/10.5281/zenodo.4670017 -- presentation. VERIFIED-META.
16. Related CEDA STAC work (Kershaw not an author): Stephens, A., Smith, R., Kazi, M., Pepler, S., and Evans, R. (2023). STAC for CEDA - Developing a scalable, standards-based search system. https://doi.org/10.5281/zenodo.10280369 -- conference paper. VERIFIED-META.

### 1c. Hoffman (ORNL) authored or co-authored

17. Hoffman, F. M. (2023). The Next Generation Earth System Grid Federation. Presentation to the DOE Biological and Environmental Research Advisory Committee (BERAC), April 21, 2023. https://science.osti.gov/-/media/ber/berac/pdf/202304/Hoffman_ESGF2_Data_BERAC_202304.pdf -- slides, no DOI. VERIFIED-TEXT (slide images 1-8 read directly).
    Quotes: "New team from Oak Ridge National Laboratory, Argonne National Laboratory, and Lawrence Livermore National Laboratory proposed to modernize the data backplane based on the Globus platform"
    "ESGF2-US proposal was reviewed by panel of 8 scientists in August 2021, and was selected for funding by the US Department of Energy starting in FY2022"
    "In collaboration with international partners, the project is developing and will deploy a new architecture based on the Future Architecture Roadmap"
    Holdings slide ("As of April 11, 2023"): "CMIP5 totals >5 PB (including replicas)"; "CMIP6 totals >25 PB (including replicas)"; "CMIP7 is expected to have more high resolution output & ensembles, totaling ~100 PB". Tiles: CMIP6 13,837,445 total datasets, 25,463.24 TB; 6,874,934 distinct datasets, 14,437.12 TB; 6,962,511 replica datasets, 11,026.13 TB. CMIP5 201,130 total datasets, 5,293.61 TB; 52,163 distinct, 1,525.07 TB. CORDEX 185,894 total datasets, 1,459.51 TB. input4MIPs 11,504 datasets, 19.91 TB. obs4MIPs 210 datasets, 0.2 TB.
    A near-identical NCAR CISL seminar deck dated 2023-04-11 exists (https://www.cisl.ucar.edu/sites/default/files/2023-04/Hoffman_NCAR-CISL-ESGF2-US_20230411%20%283%29.pdf); image-only, not read.
18. Evans et al. 2025 (item 11) and Mizielinski et al. 2026 (item 12): Hoffman co-author.
19. Nia, D., Massoud, E., Sharma, B., Kumar, J., Collier, N., and Hoffman, F. (2025). ESGF-Assistant: A Domain-Specific Large Language Model for Navigating Earth System Data. 2025 IEEE International Conference on Data Mining Workshops (ICDMW), 836-845. https://doi.org/10.1109/icdmw69685.2025.00100 -- proceedings paper. VERIFIED-META.
20. Kendall, W., Glatter, M., Huang, J., Hoffman, F., and Bernholdt, D. (2008). Web enabled collaborative climate visualization in the Earth System Grid. 2008 International Symposium on Collaborative Technologies and Systems, 212-220. https://doi.org/10.1109/cts.2008.4543934 -- proceedings paper (early ESG-era Hoffman link). VERIFIED-META.
21. Hoffman is creator on several REF Zenodo records in the WCRP-CMIP community (records 17, 20, 21, 29, 37 in section 3) and is listed with Kershaw as "Ex-Officio (ESGF)" on the WIP from 2024 (CMIP Annual Reports 2024-2025 and 2025-2026, VERIFIED-TEXT).

I found NO peer-reviewed journal article describing ESGF2 or ESGF-NG architecture as of this search. The citable record is conference abstracts, slides, the 2020 report, and CMIP annual reports.

---------------------------------------------------------------------

## 2. ESGF Next Generation / ESGF2 (2022-2026)

### Sources

- ORNL news release, "Earth System Grid Federation launches effort to upgrade climate projection data system", 5 October 2022 (read via EurekAlert mirror https://www.eurekalert.org/news-releases/967003; ornl.gov copy returned 404 on one URL form) -- press release. VERIFIED-FETCH.
  Quotes: "led by the Department of Energy's Oak Ridge National Laboratory"; "in collaboration with Argonne and Lawrence Livermore national laboratories"; "more than 10 petabytes (and counting)"; "network of large computer nodes hosted in the United States and 17 other countries"; "entirely new, modernized and cyber-secure system for distributing model output data".
- Hoffman BERAC slides 2023 (item 17) -- slides. VERIFIED-TEXT.
- Liming, L. (2024). Globus Participates in Three-Year Program to Modernize the Earth Systems Grid Federation. Globus blog, 12 February 2024. https://globus.org/blog/globus-participates-in-three-year-program-to-modernize-the-earth-systems-grid-federation -- blog. VERIFIED-FETCH.
  Quotes: "Currently the US DOE ESGF nodes manage more than 7 petabytes of climate data."; search index "more than 50 million entries"; "Globus Search is a cloud-hosted search engine operated by the Globus team." (replacing local Solr indices); Globus Auth replaces OpenID; "Globus also synchronizes data between the three US DOE ESGF data nodes." Also (paraphrase returned by fetch): 26M+ datasets, ~50 PB including replicas federation-wide.
- ESGF10: 10th ESGF Hybrid Conference, 23-26 April 2024, Bethesda North Marriott, hosted by ORNL -- SNIPPET (wcrp-cmip.org event page). CMIP Annual Report 2023-2024 (https://doi.org/10.5281/zenodo.12772973) describes "The 10th Earth System Grid Federation (ESGF) meeting" as creating "a roadmap for ESGF development activities, aimed at developing the next generation ESGF (ESGF-NG)" -- VERIFIED-TEXT (partial lines). The 9th conference (ORNL + Toulouse, 18-20 January 2023) is SNIPPET. I found no published OSTI/Zenodo conference report for the 2023, 2024 or 2025 ESGF conferences (OSTI reports exist only for the 5th-8th, 2015-2018).
- Evans et al. EGU25-19453 (item 11) -- conference abstract. VERIFIED-TEXT.
- Kumar, J. (ORNL), ESGF2-US presentation to ESIP Discovery Cluster, 21 August 2025, https://wikiworks-esip-images.s3.amazonaws.com/main/d/d0/Kumar_ESGF2-US_ESIPDiscoveryCluster_20250821.pdf -- slides. SNIPPET: two cloud catalogues, East on Elasticsearch and West on Globus Search, STAC records, Solr to be retired.
- Smith, P. D. (2025). ESGF Node Survey: Projects, storage and future plans (v1.0). CMIP-IPO, April 2025. https://doi.org/10.5281/zenodo.15295911 -- report (slides). VERIFIED-TEXT. See section 4.
- Dingley, B., O'Rourke, E., Turner, B., Smith, P., et al. (2025). CMIP Annual Report 2024-2025. https://doi.org/10.5281/zenodo.17192115 -- report. VERIFIED-TEXT.
  Quotes: "Since 2020, the ESGF community has been re-engineering the infrastructure that delivers projects such as CMIP. This "Next Generation" infrastructure (ESGF-NG) will replace all existing CMIP services"
  "The ESGF-NG architecture is expected to be operational from September 2025. As part of the move to NG, there will a change to node hierarchy, with an east and west node mirroring all holdings for CMIP, input4MIPs, obs4MIPs and CORDEX data, at around 75-80 PB. Regional nodes will continue to publish, replicate and provide data access via online methods such as Globus and Kerchunk, but will not replicate the entire data stack."
  "the ESGF CMIP6 project was closed in April 2025"; first CMIP7 data then "expected towards the end of 2025"; CDNOT focus "the change from ESGF 1.0 to 1.5 and following that the change from 1.5 to NG (Next Generation) completion expected by September 2025".
- Dingley, B., O'Rourke, E., Turner, B., Smith, P., et al. (2026). CMIP Annual Report 2025-2026 (covers July 2025-June 2026). https://doi.org/10.5281/zenodo.21820236 -- report. VERIFIED-TEXT. KEY SOURCE.
  Quotes: "The ESGF-Next Generation system launched on 4 June 2026. This new system introduces a cloud ready deployment architecture with a new system for distributed search."
  "ready for the first CMIP7 data expected in June 2026"
  CDNOT: "focusing on the transition from ESGF 1.5 to ESGF NG, which has been considerably delayed. The final Beta launch of NG commenced in June 2026. The transition to NG has required all nodes to update their publication software and install the QA/QC compliance tools"
  "a citation service has been constructed through collaboration between CEDA and ORNL under the supervision of the WIP"
  "In Spring 2026 another ESGF Node Survey was organised by CMIP IPO ... 18 nodes replied to the survey, with 11 nodes planning to host CMIP7 data."
  NOTE the internal tension: "launched on 4 June 2026" versus "final Beta launch of NG commenced in June 2026".
- ESGF "Federated ESGF Frontend Sites" page, https://esgf.github.io/nodes.html, read 2026-11-27 -- project web page. VERIFIED-TEXT.
  Quotes: "ESGF maitains three categories of Metagrid frontend sites: Federated STAC search sites, legacy Solr and ESGF-1.5 (US-Globus index)." [sic]
  "As of 19 November 2026 all CoG Nodes have been retired."
  "These sites serve the following STAC-enabled data collections: CMIP7, CMIP6Plus, CORDEX-CMIP6, CMIP6 (migration from legacy indexes in progress)"
  STAC sites: CEDA "(STAC catalog search only)", NERSC "(West Metagrid also has ESGF-1.5 data)". ORNL "(ESGF-1.5 only; STAC access coming soon)". Legacy-Solr: DKRZ, NCI, with "Solr is deprecated and these site may no longer provide search results".
  So as of late November 2026 the legacy Solr index is deprecated but NOT fully switched off, and CMIP6 migration into STAC is still in progress.
- Live ESGF East STAC catalogue API, https://api.stac.esgf.ceda.ac.uk, queried 2026-11-27 -- live service (not a publication). VERIFIED-TEXT (JSON).
  Collections: CMIP6, CMIP6Plus, CMIP7, CORDEX-CMIP6, obs4REF. Item counts (numberMatched): CMIP7 142,321; CMIP6 2,216,457; CMIP6Plus 41,014; CORDEX-CMIP6 32,324.
  Earliest "created" timestamp among CMIP7 items currently in the catalogue: 2026-08-06T17:22:59Z (CCCma CanESM5-1 piControl tas, version label v20190429 -- possibly a test/demonstration record); next earliest 2026-08-10 (UKNCSP UKCM2-0-LL piControl). Most recent: 2026-11-27 (UKCM2-0-LL historical).
  CAVEAT: this is the earliest record surviving in the index today, not a documented "first publication" date; earlier records may have been removed or re-indexed. I found no published statement of the date the first CMIP7 data went live.
- LLNL node: SNIPPET only (wcrp-cmip.org/esgf-information): LLNL ESGF node shut down as of 29 July 2025 (earlier plan 31 May 2025), data migrating to ORNL and ANL; interim period with European nodes (DKRZ, IPSL, CEDA) on the legacy Solr index and US nodes on a separate Globus index. Not verified by reading. The pcmdi.llnl.gov ESGF page (document version 07 October 2024, VERIFIED-FETCH) only says "We are currently experiencing an outage on the LLNL-ESGF node."
- CMIP news 12 February 2025 announcing ESGF infrastructure changes: existence VERIFIED-TEXT via the Zenodo description of record 15546514 ("On February 12 2025 an annoucement was issued on the CMIP News Pages regarding upcoming changes to ESGF infrastructure"); content SNIPPET.
- Evans, R. (CEDA). ESGF Next Generation. FOSS4G 2026 talk, 3 September 2026. https://talks.osgeo.org/foss4g-2026/talk/BDZP9T/ -- conference talk listing. VERIFIED-FETCH.
- esgf-ansible deprecation: "ESGF will officially deprecate the esgf-ansible installation playbooks on 1 November 2023"; "Staring 1 May 2024, patching to existing installations will no longer be provided." (https://esgf.github.io/, VERIFIED-FETCH).
- Carbon Brief guest post, 22 May 2026, "How CMIP7 will shape the next wave of climate science": "CMIP expects the first datasets to be available by this summer"; "more than 30 climate-modelling centres expected to contribute" -- media. VERIFIED-FETCH.

### Timeline of ESGF milestones

| Date | Milestone | Source | Status |
|---|---|---|---|
| 2005 | Earth System Grid paper (Proc. IEEE) | Bernholdt et al. 2005 | VERIFIED-META |
| 2009 | ESGF "in operation since 2009"; Williams et al. BAMS | EGU25-19453; Williams 2009 | VERIFIED-TEXT / META |
| 2014 | WGCM Infrastructure Panel (WIP) formed | Balaji et al. 2018 | VERIFIED-FETCH |
| 2016 | WIP requests creation of CDNOT | Petrie et al. 2021 | VERIFIED-FETCH |
| Jan-Jun 2018 | Five CDNOT data challenges before CMIP6 | Petrie et al. 2021 | VERIFIED-FETCH |
| 5-7 Nov 2019 | ESGF Future Architecture face-to-face meeting (UK); redesign initiated | Kershaw et al. 2020 (Zenodo 3928222) | VERIFIED-TEXT |
| Jul 2020 | ESGF Future Architecture Report v1.1 | Zenodo 3928222 / OSTI 1643759 | VERIFIED-META |
| Aug 2021 | ESGF2-US proposal reviewed | Hoffman BERAC slides 2023 | VERIFIED-TEXT |
| FY2022 (the slide gives only the fiscal year; US FY2022 began 1 Oct 2021 -- my gloss) | DOE funding for ESGF2-US starts (ORNL lead, with ANL and LLNL) | Hoffman BERAC slides 2023 | VERIFIED-TEXT |
| 5 Oct 2022 | ORNL public announcement of the upgrade effort | ORNL release via EurekAlert | VERIFIED-FETCH |
| 18-20 Jan 2023 | 9th ESGF conference (ORNL + Toulouse) | search snippet | SNIPPET |
| 1 Nov 2023 / 1 May 2024 | esgf-ansible deprecated / patching ends | esgf.github.io | VERIFIED-FETCH |
| 12 Feb 2024 | Globus describes move of US nodes to Globus Search/Auth/Transfer | Globus blog | VERIFIED-FETCH |
| 23-26 Apr 2024 | ESGF10 (Bethesda), roadmap for ESGF-NG | wcrp-cmip.org event; Annual Report 2023-24 | SNIPPET / partial VERIFIED-TEXT |
| 12 Feb 2025 | CMIP news announcing ESGF infrastructure changes | Zenodo 15546514 description | VERIFIED-TEXT (existence) |
| 7 Apr 2025 | ESGF CMIP6 project closed to new publication | Mizielinski et al. 2025 (Zenodo 15546514) | VERIFIED-TEXT |
| Mar-Apr 2025 | First ESGF Node Survey | Smith 2025 (Zenodo 15295911) | VERIFIED-TEXT |
| 29 Jul 2025 | LLNL ESGF node shut down; data to ORNL/ANL | wcrp-cmip.org | SNIPPET |
| Sep 2025 (planned, missed) | ESGF-NG expected operational | Annual Report 2024-25 | VERIFIED-TEXT |
| 4 Jun 2026 | ESGF-NG launched ("final Beta launch") | Annual Report 2025-26 | VERIFIED-TEXT |
| Jun 2026 (expected) | First CMIP7 data expected | Annual Report 2025-26 | VERIFIED-TEXT |
| 6-10 Aug 2026 | Earliest CMIP7 records now present in ESGF East STAC catalogue | live API query 2026-11-27 | VERIFIED-TEXT, not a publication |
| 19 Nov 2026 | "all CoG Nodes have been retired"; Solr deprecated, DKRZ and NCI Solr sites still listed | esgf.github.io/nodes.html | VERIFIED-TEXT |

Not found: an explicit dated statement that the legacy Solr index was switched off; an ESGF2 award amount or end date; a European (IS-ENES / CEDA / DKRZ / IPSL) published ESGF-NG report beyond the Kershaw items above.

---------------------------------------------------------------------

## 3. WCRP-CMIP Zenodo community

Source: https://zenodo.org/api/records?communities=wcrp-cmip&sort=newest, queried 2026-11-27. 102 records total (unauthenticated API caps page size at 25; all 5 pages retrieved). All rows VERIFIED-META from the API. Numbers in the first column are rank in newest-first order.

Other CMIP7 papers found via Crossref (not in the Zenodo community), all VERIFIED-META:
- Dunne, J. P., Hewitt, H. T., Arblaster, J., Bonou, F., Boucher, O., Cavazos, T., et al. (2025). An evolving Coupled Model Intercomparison Project phase 7 (CMIP7) and Fast Track in support of future climate assessment. Geosci. Model Dev., 18, 6671-6700. https://doi.org/10.5194/gmd-18-6671-2025.
- Mackallah, C., Juckes, M., Anstey, J., Dingley, B., Pascoe, C., Rigoudy, G., Moine, M.-P., Lovato, T., et al. (2026). CMIP7 Data Request: co-created guidance for the production of CMIP7 data [v1.2.2.5]. Geosci. Model Dev., 19, 8053-8079. https://doi.org/10.5194/gmd-19-8053-2026.
- Dingley, B., Anstey, J., Abalos, M., et al. (2026). CMIP7 Data Request: atmosphere priorities and opportunities. GMD 19, 2945-2984. https://doi.org/10.5194/gmd-19-2945-2026.
- McPartland, M., Lovato, T., Koven, C., et al. (2026). CMIP7 data request: Earth system priorities and opportunities. GMD 19, 2849-2880. https://doi.org/10.5194/gmd-19-2849-2026.
- Li, Y., Tang, G., O'Rourke, E., et al. (2026). CMIP7 data request: land and land ice priorities and opportunities. GMD 19, 3129-3155. https://doi.org/10.5194/gmd-19-3129-2026.
- Fox-Kemper, B., DeRepentigny, P., Treguier, A. M., et al. (2026). CMIP7 data request: ocean and sea ice priorities and opportunities. GMD 19, 6043-6078. https://doi.org/10.5194/gmd-19-6043-2026.
- Ruane, A., Pascoe, C., Teichmann, C., et al. (2025). CMIP7 data request: impacts and adaptation priorities and opportunities. GMD 18, 9497-9540. https://doi.org/10.5194/gmd-18-9497-2025.
- Baseline Climate Variables for Earth System Modelling (2025). Geosci. Model Dev., 18. https://doi.org/10.5194/gmd-18-2639-2025 (title, journal and DOI VERIFIED-META; author list and page range not checked -- look these up before citing).
- Hewitt, H., Flato, G., O'Rourke, E., Dunne, J., et al. (2025). Towards provision of regularly updated climate data from the Coupled Model Intercomparison Project. PLOS Climate 4(10), e0000708. https://doi.org/10.1371/journal.pclm.0000708.


### A. CMIP7 Data Request (software, content, consultation, variables) (18 records)

| # | Title | Creators (first 4) | Pub. date | DOI | Type |
|---|---|---|---|---|---|
| 1 | CMIP-Data-Request/CMIP7_DReq_Content: Data request content for v1.2.2.6 [v1.2.2.6] | James Anstey; Beth Dingley; Dan Ellis | 2026-11-19 | 10.5281/zenodo.24364723 | Software |
| 3 | CMIP-Data-Request/CMIP7_DReq_Software: v1.6 CMIP7 data request software [v1.6] | James Anstey; CMIP IPO; rigoudyg; Dan Ellis et al. (8 total) | 2026-11-04 | 10.5281/zenodo.23940576 | Software |
| 43 | CMIP7 Data Request v1.2 launch [v1.2] | CMIP Data Request Task Team | 2025-07-14 | 10.5281/zenodo.15880427 | Presentation |
| 44 | Community engagement during Impacts and Adaptation CMIP7 Data Request process | Ruane, Alex; Dingley, Beth; Turner, Briony | 2025-07-08 | 10.5281/zenodo.15834319 | Figure |
| 45 | Earth System Model outputs in the broader context of information flow and analysis for climate impacts and adaptation applications | Ruane, Alex; Kozlowski, Natalie | 2025-07-08 | 10.5281/zenodo.15834301 | Figure |
| 46 | Schematic diagram illustrating the Land and Land Ice Theme Opportunities in CMIP7 Assessment Fast Track Data Request | Li, Yue; Tang, Gang; Nowicki, Sophie; Smith, Robin et al. (6 total) | 2025-06-17 | 10.5281/zenodo.15683699 | Figure |
| 47 | Atmospheric processes included in the CMIP7 Assessment Fast Track Data Request | Dingley, Beth; Anstey, James; CMIP Data Request Atmosphere author team members | 2025-06-17 | 10.5281/zenodo.15681840 | Figure |
| 57 | WCRP Baseline Variables - MIP Prioritisation raw data [v1.4] | Juckes, Martin | 2025-01-20 | 10.5281/zenodo.14701274 | Dataset |
| 65 | CF Standard Names for the CMIP7 Data Request | Pamment, Alison | 2024-09-04 | 10.5281/zenodo.13682885 | Presentation |
| 66 | CMIP7 Data Request: Public Consultation Guidance supporting information [v3] | Turner, Briony; Dingley, Beth; O'Rourke, Eleanor; Juckes, Martin et al. (6 total) | 2024-08-05 | 10.5281/zenodo.13224743 | Working paper |
| 86 | Invitation to participate in a WCRP Data Request exercise on variable prioritisation | Turner, Briony | 2024-02-29 | 10.5281/zenodo.10728091 | Other |
| 90 | CMIP drop in session reports: Variables | Dingley, B; O'Rourke, E; Turner,  B.; Juckes, M. et al. (20 total) | 2023-08-21 | 10.5281/zenodo.8228368 | Report |
| 91 | Baseline variables for climate model intercomparison and evaluation - Community survey summary report | O'Rourke, E.; Turner, B.; Dingley, B. | 2023-08-15 | 10.5281/zenodo.8248691 | Report |
| 95 | WCRP baseline variable syntax | Juckes, Martin; Dingley, Beth | 2023-06-16 | 10.5281/zenodo.8047925 | Figure |
| 96 | CMIP6 variable counts per model | Dingley, Beth; Juckes, Martin | 2023-06-16 | 10.5281/zenodo.8047908 | Figure |
| 97 | CMIP6 Data Request infographic | Dingley, Beth; Juckes, Martin | 2023-06-16 | 10.5281/zenodo.8047848 | Diagram |
| 99 | Priority variables for evaluation and exploitation of WCRP climate simulations | O'Rourke, Eleanor; Turner, Briony | 2022 | 10.59555/TUOC4428 | Report |
| 100 | CMIP Variables drop in session (June 2023) presentation | Turner, Briony; Juckes, Martin; Mackallah, Chloe | 2023-06-15 | 10.5281/zenodo.8042187 | Presentation |

### B. CMIP7 forcings / input4MIPs (7 records)

| # | Title | Creators (first 4) | Pub. date | DOI | Type |
|---|---|---|---|---|---|
| 41 | CMIP7 Forcings drop-in session (9th September 2025) | Durack, Paul James; Naik, Vaishali; Nicholls, Zebedee | 2025-09-11 | 10.5281/zenodo.17100873 | Presentation |
| 60 | CMIP forcing datasets update timeline [v4-2024-11] | Durack, Paul; Vaishali Naik; Aubry, Thomas; Chini, Louise et al. (18 total) | 2024-11-01 | 10.5281/zenodo.14021693 | Presentation |
| 80 | CMIP Forcings Task Team (UK CMIP7 Workshop) | Hegglin, Michaela | 2024-06-10 | 10.5281/zenodo.11549148 | Presentation |
| 81 | Forcings in CMIP7 | Durack, Paul James; Naik, Vaishali | 2024-06-04 | 10.5281/zenodo.11475994 | Presentation |
| 82 | CMIP7 Forcings Update (for ESM2025 General Assembly) | Naik, Vaishali; Durack, Paul James | 2024-06-04 | 10.5281/zenodo.11475879 | Presentation |
| 94 | CMIP drop in session reports: Forcings | O'Rourke, Eleanor; Dingley, Beth; Durack, Paul; Vaishali Naik et al. (19 total) | 2023-06-16 | 10.5281/zenodo.8046147 | Report |
| 101 | CMIP Forcings drop in session (June 2023) presentation | O'Rourke, Eleanor; Dingley, Beth; Durack, Paul J.; Naik, Vaishali | 2023-06-15 | 10.5281/zenodo.8042163 | Presentation |

### C. CMIP7 timelines / Assessment Fast Track / townhall updates / scenarios (9 records)

| # | Title | Creators (first 4) | Pub. date | DOI | Type |
|---|---|---|---|---|---|
| 22 | CMIP7 Assessment Fast Track experiments | CMIP Panel | 2026-04-29 | 10.5281/zenodo.19879647 | Figure |
| 28 | A CMIP7 Update: Forcings, Data Request, the REF, and more! | WCRP-CMIP International Project Office | 2026-01-08 | 10.5281/zenodo.18185014 | Presentation |
| 51 | EGU25 CMIP Townhall: An update on CMIP7: forcings, data request, the REF and the Fresh Eyes on CMIP | Dingley, Beth; Hassler, Birgit; Nicholls, Zebedee; Brown, Florence et al. (11 total) | 2025-05-01 | 10.5281/zenodo.15315130 | Presentation |
| 73 | CMIP AR7 Fast Track modelling centres survey: spin up metrics, ocean regridding, BECCS and Rapid Evaluation Tool | O'Rourke, Eleanor | 2024-07-12 | 10.5281/zenodo.12731068 | Report |
| 76 | Co-creating the future CMIP (AOGS24 Townhall) | Dingley, Beth; Miyakawa, Tomoki; Hoffman, Forrest; Rao, Yuhan et al. (6 total) | 2024-06-27 | 10.5281/zenodo.12557928 | Presentation |
| 84 | EGU24 Townhall: The CMIP AR7 Fast Track | Dingley, Beth; O'Rourke, Eleanor; Hassler, Birgit; Aubry, Thomas et al. (6 total) | 2024-04-17 | 10.5281/zenodo.10986663 | Presentation |
| 85 | CMIP AR7 Fast Track consultation results | O'Rourke, Eleanor | 2024-04-08 | 10.5281/zenodo.10939924 | Presentation |
| 89 | Co-creating the future CMIP (AGU23 Townhall) | John, Dunne; Paul, Durack; Isla, Simpson; Vaishali, Naik et al. (9 total) | 2023-12-19 | 10.5281/zenodo.10407107 | Presentation |
| 92 | ScenarioMIP workshop: Pathway to next generation scenarios for CMIP7 | van Vuuren, D.; Tebaldi, C.; O'Neill, B.C; ScenarioMIP SSC et al. (5 total) | 2023-07-26 | 10.5281/zenodo.8186116 | Report |

### D. ESGF / infrastructure / WIP specifications (15 records)

| # | Title | Creators (first 4) | Pub. date | DOI | Type |
|---|---|---|---|---|---|
| 4 | CMIP7 Global Attributes, DRS, Filenames, Directory Structure, and CVs | Taylor, Karl E.; Troussellier, Laurent; Ames, Sasha; Hassell, David et al. (14 total) | 2026-11-02 | 10.5281/zenodo.23890594 | Technical note |
| 5 | CMIP7 Citation Service drop-in | Pascoe, Charlotte; Westwood, Daniel | 2026-09-18 | 10.5281/zenodo.22824626 | Presentation |
| 8 | WCRP ESMO Infrastructure Panel (WIP) Terms of Reference | WCRP ESMO Infrastructure Panel (WIP); WCRP Coupled Model Intercomparison Project (CMIP); WCRP Earth System Modelling and Observations (ESMO) | 2026-09-10 | 10.5281/zenodo.22685852 | Other |
| 10 | CMIP7 Model Output Specifications: File Contents and Format, Data Structure, and Metadata [v1.0] | Taylor, Karl E.; LEVAVASSEUR, Guillaume; Moine, Marie-Pierre; Schupfner, Martin et al. (12 total) | 2026-08-18 | 10.5281/zenodo.21820821 | Technical note |
| 12 | CMIP7 Guidance on Grids [v3.0] | Taylor, Karl E.; WCRP ESMO Infrastructure Panel | 2026-06-03 | 10.5281/zenodo.20526030 | Technical note |
| 24 | Accessing and using CMIP data | Mizielinski, Matthew; Anstey, James; Kershaw, Philip; Pascoe, Charlotte et al. (7 total) | 2026-03-10 | 10.5281/zenodo.19697086 | Presentation |
| 30 | Essential Model Documentation (EMD) [1.0] | Hassell, David; Taylor, Karl E.; LEVAVASSEUR, Guillaume; Pascoe, Charlotte et al. (13 total) | 2025-12-08 | 10.5281/zenodo.17853724 | Report |
| 42 | CMIP6 Controlled Vocabularies (CVs) [6.2.60.0] | Durack, Paul J.; Taylor, Karl E.; Mizielinski, Matthew; Doutriaux, Charles et al. (6 total) | 2025-09-05 | 10.5281/zenodo.17058938 | Software |
| 48 | CMIP6 Model Output Metadata Requirements, Data Reference Syntax (DRS) and Controlled Vocabularies (CVs) [6.2.8] | Taylor, Karl E.; Juckes, Martin; Balaji, Venkatramani; Cinquini, Luca et al. (13 total) | 2025-06-09 | 10.5281/zenodo.15670624 | Working paper |
| 49 | CMIP6 Publication Closure | Mizielinski, Matthew; Durack, Paul James; Ames, Sasha; Kershaw, Philip et al. (6 total) | 2025-05-29 | 10.5281/zenodo.15546514 | Technical note |
| 52 | ESGF Node Survey: Projects, storage and future plans [1.0] | Smith, Paul Darwyn | 2025-04-28 | 10.5281/zenodo.15295911 | Report |
| 55 | CMIP7 experiment name guidance [v1.0] | Taylor, Karl E.; WGCM Infrastructure Panel | 2025-02-26 | 10.5281/zenodo.14929769 | Technical note |
| 63 | CMIP6Plus Whitepaper | Mizielinski, Matthew S.; Durack, Paul J.; Taylor, Karl E.; Dunne, John et al. (8 total) | 2024-09-17 | 10.5281/zenodo.13768495 | Report |
| 64 | Recommendations for a sustainable data citation service for CMIP | Stockhause, Martina; Ames, Sasha; Dingley, Beth; Lawrence, Bryan et al. (8 total) | 2024-09-11 | 10.5281/zenodo.13748704 | Report |
| 77 | Making the most of CMIP data: access, analysis, and tools | Dingley, Beth; Li, Yiwen; Rao, Yuhan; Tekesa, Nebiyu Waliyi et al. (10 total) | 2024-06-27 | 10.5281/zenodo.12558016 | Presentation |

### E. CMIP-IPO annual reports, community surveys, participation numbers (8 records)

| # | Title | Creators (first 4) | Pub. date | DOI | Type |
|---|---|---|---|---|---|
| 9 | CMIP Annual Report 2025-2026 | Dingley, Beth; O'Rourke, Eleanor; Turner, Briony; Smith, Paul et al. (7 total) | 2026-09-03 | 10.5281/zenodo.21820236 | Report |
| 13 | CMIP Annual Report 2024-2025 | Dingley, Beth; O'Rourke, Eleanor; Turner, Briony; Smith, Paul et al. (7 total) | 2025-09-24 | 10.5281/zenodo.17192115 | Report |
| 58 | CMIP Annual Report 2023-2024 | Dingley, Beth; O'Rourke, Eleanor; Turner, Briony; Ellis, Daniel et al. (7 total) | 2024-12-16 | 10.5281/zenodo.12772973 | Report |
| 93 | CMIP Annual Report 2022-2023 | Dingley, B; O'Rourke, E; Turner, B; CMIP Panel Members et al. (6 total) | 2023-07-18 | 10.5281/zenodo.8101810 | Report |
| 25 | CMIP 2026 in numbers | Dingley, Beth | 2026-04-14 | 10.5281/zenodo.19570390 | Figure |
| 50 | CMIP6 Community Survey: Model Benchmarking and Evaluation Results | Jiwoo, Lee | 2024-01-29 | 10.5281/zenodo.15478482 | Report |
| 53 | Model evaluation and benchmarking: Community survey summary report | Wang, Huiqi; Pearson, Brodie; Hou, Alicia; Lanfer Marquez, André et al. (5 total) | 2025-04-14 | 10.5281/zenodo.15212597 | Report |
| 79 | CMIP6 Community Survey Results | O'Rourke, Eleanor | 2024-04-14 | 10.5281/zenodo.11654909 | Presentation |

### F. CMIP history (legacy CMIP3/CMIP5 documents, CMOR guides, review paper code) (10 records)

| # | Title | Creators (first 4) | Pub. date | DOI | Type |
|---|---|---|---|---|---|
| 14 | Durack et al. 2025: The Coupled Model Intercomparison Project (CMIP): Reviewing project history, evolution, infrastructure and implementation [1.2.2] | Durack, Paul J.; Taylor, Karl E.; Gleckler, Peter J.; Meehl, Gerald A. et al. (35 total) | 2026-05-24 | 10.5281/zenodo.20361900 | Software |
| 59 | CMIP5 Experiment Design [1.4] | Taylor, Karl E.; Stouffer, Ronald J.; Meehl, Gerald A. | 2011-01-22 | 10.5281/zenodo.14195417 | Working paper |
| 67 | PCMDI/cmip5-cmor-tables: 5.0 [5.0] | Doutriaux, Charles | 2013-07-16 | 10.5281/zenodo.12792192 | Software |
| 68 | CMIP5 Model Standard Output | Taylor, Karl E.; CMIP Community | 2013-07-15 | 10.5281/zenodo.12791448 | Working paper |
| 69 | CMIP5 Data Reference Syntax (DRS) and Controlled Vocabularies (CVs) | Taylor, Karl E.; Balaji, V.; Hankin, Steve; Juckes, Martin et al. (6 total) | 2012-06-13 | 10.5281/zenodo.12764404 | Working paper |
| 70 | CMIP5 Model Output Metadata Requirements | Taylor, Karl E.; Doutriaux, Charles | 2010-01-07 | 10.5281/zenodo.12764612 | Working paper |
| 71 | CMIP3 Model Standard Output | Taylor, Karl E.; Gleckler, Peter J.; Stouffer, Ronald J.; Meehl, Gerald A. et al. (12 total) | 2009-03-30 | 10.5281/zenodo.12765216 | Working paper |
| 72 | CMIP3 Model Output Metadata Requirements | Taylor, Karl E.; CMIP Community | 2005-09-15 | 10.5281/zenodo.12764981 | Working paper |
| 74 | CMOR v2.0 Users Guide (Climate Model Output Rewriter; CMOR2) | Doutriaux, Charles; Taylor, Karl E. | 2011-01-10 | 10.5281/zenodo.12690366 | Software documentation |
| 75 | CMOR v1.0 Users Guide (Climate Model Output Rewriter; CMOR1) | Taylor, Karl E.; Doutriaux, Charles; Peterschmitt, Jean-Yves | 2006-07-14 | 10.5281/zenodo.12690071 | Software documentation |

### G. Rapid Evaluation Framework / model benchmarking (24 records)

| # | Title | Creators (first 4) | Pub. date | DOI | Type |
|---|---|---|---|---|---|
| 2 | Rapid Evaluation Framework [v0.20.5] | Lewis, Jared; Andela, Bouwe; Collier, Nathan; Lee, Jiwoo et al. (11 total) | 2026-11-12 | 10.5281/zenodo.24150257 | Software |
| 7 | Rapid Evaluation Framework for the CMIP7 Assessment Fast Track | Swaminathan, Ranjini; Turner, Briony | 2026-09-16 | 10.5281/zenodo.22713130 | Presentation |
| 16 | CMIP7 Assessment Fast Track Diagnostics list for the Rapid Evaluation Framework | CMIP Model Benchmarking Task Team | 2026-05-14 | 10.5281/zenodo.20175394 | Dataset |
| 17 | Gross Primary Production (GPP) example of REF interactive dashboard plots | Hoffman, Forrest | 2026-05-13 | 10.5281/zenodo.20162791 | Figure |
| 18 | Northern Annular Mode (NAM) example of REF interactive dashboard plots | Lee, Jiwoo | 2026-05-13 | 10.5281/zenodo.20162570 | Figure |
| 19 | AMOC example of REF interactive dashboard plots. | Beadling, Rebecca; Swaminathan, Ranjini | 2026-05-06 | 10.5281/zenodo.20055565 | Figure |
| 20 | REF technical workflow | Lewis, Jared; Hoffman, Forrest; REF Delivery Team; Dingley, Beth | 2026-05-06 | 10.5281/zenodo.20054631 | Figure |
| 21 | Rapid Evaluation Framework Overview | Hoffman, Forrest; Hassler, Birgit; Model Benchmarking Task Team; Dingley, Beth | 2026-05-06 | 10.5281/zenodo.20053946 | Figure |
| 23 | CMIP7-ready Rapid Evaluation Framework - launch and demonstration | Birgit, Hassler; Swaminathan, Ranjini; Jared, Lewis; Monica, Morrison et al. (5 total) | 2026-03-09 | 10.5281/zenodo.19696889 | Presentation |
| 26 | Climate - Rapid Evaluation Framework CMIP7 Quality Checklist [v1] | Hassler, Birgit; Lewis, Jared; Lee, Jiwoo; Andela, Bouwe et al. (8 total) | 2026-04-14 | 10.5281/zenodo.18915234 | Report |
| 29 | Rapid Evaluation Framework development timeline | Turner, Briony; Hassler, Birgit; Hoffman, Forrest; Swaminathan, Ranjini | 2025-12-11 | 10.5281/zenodo.17903571 | Figure |
| 31 | Portrait plot generated by the PCMDI Metrics Package, for seasonal climatology of multiple CMIP5 and CMIP6 variables | Lee, Jiwoo | 2025-11-23 | 10.5281/zenodo.17689565 | Figure |
| 32 | Climate - Rapid Evaluation Framework Uncertainty Checklist [1.0] | Dóra, Hegedűs; Swaminathan, Ranjini; Woolliams, Emma | 2025-11-21 | 10.5281/zenodo.17312883 | Other |
| 33 | Examples of metrics and diagnostics for different evaluation and benchmarking approaches | Hassler, Birgit | 2025-11-21 | 10.5281/zenodo.17671935 | Figure |
| 34 | Pattern correlation plot generated by ESMValTool for selected CMIP5 and CMIP6 atmospheric variables | Hassler, Birgit; Bock, Lisa | 2025-11-20 | 10.5281/zenodo.17534823 | Figure |
| 35 | Definition of the terms model verification, process validation, evaluation and benchmarking for use in the climate model context | Hassler, Birgit; Dingley, Beth; Model Benchmarking Task Team | 2025-11-19 | 10.5281/zenodo.17649933 | Figure |
| 36 | Different community open-source evaluation and benchmarking tools with their respective characteristics | Swaminathan, Ranjini; Dingley, Beth; Model Benchmarking Task Team | 2025-11-17 | 10.5281/zenodo.17629992 | Figure |
| 37 | Performance scores from a comparison of selected CMIP5 and CMIP6 land models across a variety of variables using the International Land Model Benchmarking (ILAMB) package | Hoffman, Forrest M.; Collier, Nathan; Xu, Min; Koven, Charles D. et al. (10 total) | 2025-11-13 | 10.5281/zenodo.17596526 | Figure |
| 38 | PCMDI Metrics Package mean climate portrait plot intercomparing CMIP5 and CMIP6 models [v3] | Lee, Jiwoo | 2025-11-04 | 10.5281/zenodo.17527543 | Workflow |
| 39 | CMIP7 Rapid Evaluation Framework v1 launch - presentation from ESM2025 Final General Assembly | Hassler, Birgit; Swaminathan, Ranjini; Lewis, Jared; CMIP7 Model Benchmarking Task Team et al. (5 total) | 2025-10-21 | 10.5281/zenodo.17408548 | Presentation |
| 40 | CMIP Rapid Evaluation Framework - presentation at ESM2025 Final General Assembly | Swaminathan, Ranjini; CMIP7 Model Benchmarking Task Team; REF Delivery Team | 2025-10-21 | 10.5281/zenodo.17407883 | Presentation |
| 54 | Optimizing the computational Performance of the Earth System Model Evaluation Tool with Dask | Andela, Bouwe | 2025-03-21 | 10.5281/zenodo.15088006 | Poster |
| 61 | Different approaches that are most commonly used for the evaluation and benchmarking of climate models. | Lembo, Valerio; Hassler, Birgit; Dingley, Beth; Model Benchmarking Task Team | 2024-10-15 | 10.5281/zenodo.13934006 | Figure |
| 102 | Best Practice for Using the CMIP Rapid Evaluation Framework Output | Morrison, Monica Ainhorn; Daba, Demiso; Abrha, Haftu; Chung, Christine et al. (9 total) | 2026-03-07 | 10.5281/zenodo.18775782 | Other |

### H. Governance, outreach and other (11 records)

| # | Title | Creators (first 4) | Pub. date | DOI | Type |
|---|---|---|---|---|---|
| 6 | CMIP Panel Terms of Reference | WCRP Coupled Model Intercomparison Project (CMIP); WCRP Earth System Modelling and Observations (ESMO) | 2026-09-18 | 10.5281/zenodo.22832658 | Other |
| 27 | Fresh Eyes on CMIP: Terms of Reference | WCRP-CMIP International Project Office | 2026-04-08 | 10.5281/zenodo.19471683 | Other |
| 62 | Fresh Eyes on CMIP proposal | Dingley, Beth | 2024-09-30 | 10.5281/zenodo.13860674 | Proposal |
| 88 | MIP Best Practice Guidance | CMIP Panel | 2024-01-26 | 10.5281/zenodo.10572155 | Technical note |
| 15 | The climate modelling-observation interface | Hegedűs, Dóra; Turner, Briony; Ferdini, Sofia; Macintosh, Claire | 2026-05-15 | 10.5281/zenodo.20200956 | Diagram |
| 56 | Conceptual Framework: The climate modelling-observation interface | Hegedűs, Dóra; Turner, Briony; Ferdini, Sofia; Macintosh, Claire | 2025-02-18 | 10.5281/zenodo.14886579 | Diagram |
| 98 | WCRP Modelling Multiverse | Dingley, Beth; O'Rourke, Eleanor; Hewitt, Helene; Dunne, John | 2023-06-16 | 10.5281/zenodo.8047805 | Figure |
| 11 | Advancing health with next-gen climate intelligence: projections, AI, and Earth observation | Turner, Briony; Campbell, Amy; Hewitt, Helene; O'Rourke, Eleanor et al. (15 total) | 2026-06-26 | 10.5281/zenodo.20938280 | Presentation |
| 78 | Information for Society: from CMIP to decision makers: Report from EGU24 Townhall | Dingley, Beth; Goldenson, Naomi; Lake, Iréne; Nilsson, Lindha et al. (5 total) | 2024-06-27 | 10.5281/zenodo.12557868 | Report |
| 83 | EGU24 Townhall - Information for Society: from CMIP to decision makers | Dingley, Beth; O'Rourke, Eleanor; Lake, Iréne; Nilsson, Lindha et al. (5 total) | 2024-04-17 | 10.5281/zenodo.10986761 | Presentation |
| 87 | CMIP and CORDEX Analysis and Evaluation Tools - Report from WCRP Open Science Conference 2023 | Nasser, Amira; Reboita, Michelle; Lake, Iréne; Nilsson, Lindha | 2024-02-16 | 10.5281/zenodo.10619796 | Report |

Notes on the list
- Publication dates are as recorded in Zenodo; legacy documents (CMIP3/CMIP5/CMOR) carry their original dates (2005-2013) although uploaded in 2024.
- Record 99 has a non-Zenodo DOI (10.59555/TUOC4428) and year-only date.
- Record 58 description says "Annual Report 2022-2023" but the title and coverage are 2023-2024 (typo in the Zenodo description).
- The CMIP 2026 workshop slides cite an earlier version of the Global Attributes document as zenodo.org/records/17250297; the current community record is 10.5281/zenodo.23890594 (2026-11-02, file name indicates v1.2).

---------------------------------------------------------------------

## 4. Citable numbers on ESGF scale and usage

| Number | Value | Source | Date of figure | Status |
|---|---|---|---|---|
| CMIP3 / CMIP5 / CMIP6 volumes | "40 TB for CMIP3", "2 PB of data for CMIP5", "approximately 20 PB" anticipated for CMIP6 | Petrie et al. 2021, GMD | 2021 | VERIFIED-FETCH |
| Experiments per phase | "11 in CMIP3 to 97 in CMIP5 and now to 312 experiments in CMIP6" | Petrie et al. 2021 | 2021 | VERIFIED-FETCH |
| CMIP6 holdings incl. replicas | 13,837,445 datasets, 25,463.24 TB; distinct 6,874,934 datasets, 14,437.12 TB | Hoffman BERAC slides | 11 Apr 2023 | VERIFIED-TEXT |
| CMIP5 holdings incl. replicas | 201,130 datasets, 5,293.61 TB; distinct 52,163, 1,525.07 TB | Hoffman BERAC slides | 11 Apr 2023 | VERIFIED-TEXT |
| CMIP7 expectation | "totaling ~100 PB" | Hoffman BERAC slides | Apr 2023 | VERIFIED-TEXT |
| CMIP7 AFT expectation | "CMIP 7 AFT ~ 6 to 10 Pb" | ESGF Node Survey (Zenodo 15295911) | Apr 2025 | VERIFIED-TEXT |
| East/west mirrored holdings | "around 75-80 PB" (CMIP, input4MIPs, obs4MIPs, CORDEX) | CMIP Annual Report 2024-25 | 2025 | VERIFIED-TEXT |
| CMIP6 on ESGF | "more than 14.8 million datasets are available for a total of almost 28 PB of data, out of which about 7.6 million are distinct datasets and the remainder replicas" | Lavoie et al. 2026 (preprint text) | dashboard accessed 15 Nov 2025 | VERIFIED-TEXT |
| CMIP6 downloads | "statistics up to the 13th of January 2025 covering 236 732 332 logged downloads and roughly 41 000 TB of data downloaded"; statistics "starting from January 2018"; from "only 19 nodes (including old nodes that are no longer operating)" | Lavoie et al. 2026 (preprint text) | Jan 2018-13 Jan 2025 | VERIFIED-TEXT |
| Downloads by country | "China is responsible for the largest amount of downloads at 69 million downloads, followed by the USA with 40 million, and Japan with 8.6 million" | Lavoie et al. 2026 (preprint text) | to Jan 2025 | VERIFIED-TEXT |
| Erroneous-metadata downloads | "782 830 files (~ 1000 TB) downloaded by users" | Lavoie et al. 2026 (preprint text) | to Jan 2025 | VERIFIED-TEXT |
| C3S CMIP6 users | "more than 10,000 unique active users of CMIP6 data logged with the previous system" | Lavoie et al. 2026 (preprint text) | 2025 | VERIFIED-TEXT |
| Node count (surveyed) | "A survey was conducted of 53 nodes"; active "YES = 28, NO = 5"; "CMIP6 = 28" nodes hosting; "11 nodes host over 1 PB of CMIP5 and CMIP6 data"; "Single server = 23" | ESGF Node Survey (Zenodo 15295911) | Mar-Apr 2025 | VERIFIED-TEXT |
| Node count 2026 | "18 nodes replied to the survey, with 11 nodes planning to host CMIP7 data" | CMIP Annual Report 2025-26 | Apr 2026 | VERIFIED-TEXT |
| Countries hosting nodes | "hosted in the United States and 17 other countries" | ORNL release (EurekAlert) | Oct 2022 | VERIFIED-FETCH |
| Users | "tens of thousands of researchers" (ORNL release, Oct 2022); "40,000 users ... from 2,700 sites on six continents", "data from 23 countries", "More than 5 petabytes of data have been downloaded" (LLNL project page, undated, clearly older figures) | ORNL release; https://computing.llnl.gov/projects/esgf | 2022; undated | VERIFIED-FETCH |
| US DOE nodes | "more than 7 petabytes of climate data"; index "more than 50 million entries" | Globus blog | Feb 2024 | VERIFIED-FETCH |
| ESGF East STAC catalogue items | CMIP7 142,321; CMIP6 2,216,457 (migration in progress); CMIP6Plus 41,014; CORDEX-CMIP6 32,324 | live API api.stac.esgf.ceda.ac.uk | 27 Nov 2026 | VERIFIED-TEXT (live service, changes daily) |
| CMIP community | "63 countries" with CMIP Activity members; "30 countries" have contributed modelling or data infrastructure | CMIP Annual Report 2025-26 | Jun 2026 | VERIFIED-TEXT |
| CMIP travel carbon | "the total carbon emissions from CMIP travel were 1,765,080 kgCO2e" (Jul 2025-Jun 2026; Kyoto workshop "accounted for 99%") | CMIP Annual Report 2025-26 | 2026 | VERIFIED-TEXT |
| CMIP6 community survey | "A total of 318 responses were submitted" | Zenodo 11654909 description | 2024 | VERIFIED-TEXT |
| CMIP6 experiment carbon | IS-ENES3 institutions "produced almost 1700 t of CO2 equivalent when running their CMIP experiments" (Acosta et al. 2024, as cited by Lavoie et al.) | Lavoie et al. 2026 (preprint text) | 2020 | VERIFIED-TEXT (secondary citation; Acosta et al. not checked) |

Citation for the usage paper: Lavoie, J., Carreric, A., Duffey, A., Chellini, G., and Ziegler, E. (2026). CMIP6 data usage: lessons learned from more than 200 million downloads. Geosci. Model Dev., 19, 8977-8994. https://doi.org/10.5194/gmd-19-8977-2026 (published 23 Sep 2026; VERIFIED-META). Preprint: https://doi.org/10.5194/egusphere-2026-1246 (posted 17 Mar 2026). The quotes above are from the PREPRINT text; the preprint says "more than 16 TB of distinct datasets", which the review discussion indicates was corrected to PB (VERIFIED-FETCH), so check wording and numbers against the final GMD version before quoting.

Related: Nuzzo, A., Antonio, F., Mirto, M., Nassisi, P., Fiore, S., and Aloisio, G. (2023). Tracking and reporting peta-scale data exploitation within the Earth System Grid Federation through the ESGF Data Statistics service. EGU23-6831. https://doi.org/10.5194/egusphere-egu23-6831 -- conference abstract. VERIFIED-META. Live dashboard: https://esgf-ui.cmcc.it/esgf-dashboard-ui/ (not opened).

Not found: a current, dated count of registered ESGF users (ESGF-NG no longer requires ESGF OpenID accounts, and the Lavoie preprint notes user data is "easier to gather for C3S, which requires an account, which is not the case for ESGF"); per-phase download totals for CMIP3 and CMIP5; a single authoritative current count of ESGF nodes and countries.

---------------------------------------------------------------------

## 5. Could not find / unresolved

1. Final GMD citation for Durack et al. 2025 (only the preprint DOI confirmed).
2. A BAMS 2016 paper titled "Strategic roadmap for the Earth System Grid Federation" (not found; the Williams et al. 2016 BAMS title is "A Global Repository for Planet-Sized Experiments and Observations").
3. Any peer-reviewed ESGF2 / ESGF-NG architecture paper.
4. ESGF conference reports for 2023-2025.
5. ESGF2 funding amount, duration, or formal end date (Globus calls its part a "three-year program"; an ORNL snippet mentions six to seven years -- SNIPPET, unverified).
6. Exact LLNL node shutdown date from a readable source (29 July 2025 is SNIPPET only).
7. Dated statement of legacy Solr switch-off, and of the first CMIP7 dataset publication.
8. Anything read directly from wcrp-cmip.org (blocks automated access).
9. IS-ENES project deliverables on the European ESGF effort were not searched in depth.
