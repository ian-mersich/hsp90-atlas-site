# HSP90 Atlas

Explore reported relationships between human genes and HSP90AA1 (HSP90α), HSP90AB1 (HSP90β), HSP90B1 (GRP94/gp96) and TRAP1, with linked studies, experimental context and interpretation limits.

**[Open the HSP90 Atlas](https://ian-mersich.github.io/hsp90-atlas-site/)** · [Download data](https://ian-mersich.github.io/hsp90-atlas-site/downloads/)

The Atlas separates manually reviewed literature findings, interaction-database records, exploratory correlations and publication-discovery leads. Associations do not by themselves establish direct binding or client chaperoning. Blank isoform views mean no applicable record in the current release, not a negative result or demonstrated isoform specificity.

## Current release

| Measure | Published v6.451 release |
| --- | --- |
| Website | v1.6.451 |
| Gene–isoform pairs | 5,095 |
| Source findings | 4,150 |
| Source-reviewed pairs | 2,794 |
| Discovery leads | 2,301 |
| Network records | 2,313 |
| Candidate client cases | 431 (80 Strong, 195 Moderate, 156 Preliminary) |

The [published manifest](site/data/v6.451/manifest.json) records the counts, source inputs and file hashes. Documentation revision 1 improves the release notes and scope explanation without changing the v6.451 scientific data or citation date. The latest correction excludes four marker-only findings and refines HSP90α–PLIN2 degradation support; see the [release notes](site/data/v6.451/CHANGELOG.md).

This is a research preview with incomplete coverage, particularly for GRP94 and TRAP1. It retains earlier literature-review decisions; a comprehensive experiment-level re-review is in progress. Existing grades do not imply completion of that new review. The affected CPTAC correlations remain withheld. Other HPA protein-profile associations remain exploratory, and the resource does not establish a final ranked reference set.

## Repository and download scope

This repository contains the static website under [`site/`](site/), deployed through GitHub Pages. Core downloads include relationship tables, source findings, client assessments, citations, experimental context and limitations.

Advanced downloads deliberately include detailed curation records: source decisions, database-route checks, candidate reviews and admission triage. Some describe historical analytical inputs or candidates still awaiting primary-source review. The admission-triage table retains 2,640 outside-master candidates; their presence does not make them reviewed relationships or client nominations. Status fields and the [analytical manifest](site/data/v6.451/analytics/manifest.json) explain each table's scope. Retrieved papers, supplements and private project coordination notes are excluded.

The current core bundle is [v6.451 documentation revision 1](site/data/v6.451/hsp90-atlas-v6.451-core-release-docs.1.zip). Its scientific tables are unchanged from the [original archive](site/data/v6.451/hsp90-atlas-v6.451-core-release.zip), which remains available for reproducibility.

## Citation and reuse

Use the [interim citation](site/data/v6.451/CITATION.txt) and consult [LICENSE_STATUS.txt](site/data/v6.451/LICENSE_STATUS.txt) before redistributing data. The final contributor list, DOI-backed citation and code/data licenses are still being prepared. This repository's availability and the documentation revision do not grant additional reuse rights.
