# Paving New Ground

## Contribution

This chapter uses a Markov-chain model to examine the two-way evolution of urban land use and highway networks. Twin Cities cell-level histories show how existing roads influence subsequent development and how developed land attracts later network investment, providing a probabilistic framework for forecasting coupled urban change.

## Bibliographic Information

- Row ID: `paper-2005-04`
- Year: 2005
- Authors: David M. Levinson; Wei Chen
- Venue: Access to Destinations, Chapter 12, Elsevier, 2005
- Persistent paper URL: https://hdl.handle.net/11299/179929
- Citation: Levinson, David M., and Wei Chen. (2005). Paving New Ground. In David M. Levinson and Kevin J. Krizek (eds.), Access to Destinations, Chapter 12. Elsevier. https://hdl.handle.net/11299/179929

## Archive Status

- Workbench state: `ready_public_package_review`
- Audit upload action: `upload_candidate`
- Rights status: `likely_clear_with_provenance`
- Controlled access status: `none`
- Human subjects status: `no`
- Asset match status: `exact_match`
- Audit timestamp: 2026-05-17 15:47:26

## Public Archive Or Source Pointers

- https://hdl.handle.net/11299/179929
- https://hdl.handle.net/11299/160503
- https://hdl.handle.net/11299/162666
- https://hdl.handle.net/11299/162667
- https://hdl.handle.net/11299/162818
- `metadata/PUBLIC_DEPOSIT_LINKS.csv` records the corresponding UDC/DRUM item URLs and DOIs.

## Local Workbench Contents

- `paper/PavingNewGround.pdf`: local reference copy for audit convenience.
- `data/markov_database_results/original/cell_statistics_original.xls`: original small cell-statistics workbook.
- `data/highway_evolution_workbooks/original/`: original small highway-evolution workbooks from `IfTheyCome`.
- `data/modernized_workbooks/xlsx/`: LibreOffice-converted XLSX copies of the small inspection workbooks.
- `metadata/MODERNIZED_WORKBOOK_SHEET_SUMMARY.csv`: sheet-level metadata for modernized workbook sidecars.
- `metadata/LOCAL_SOURCE_POINTERS.csv` and `metadata/WORKBOOK_SAMPLE_SUMMARY.csv`: local source and workbook review notes.
- `metadata/SHARED_SOURCE_DEPENDENCIES.csv`: records the dependency on the shared source package.

## Shared Source Dependency

The large Markov/GIS and historical Twin Cities source-map payload has been moved to:

`/Users/dlev2617/Documents/Code/Agents/github-packages/_shared_sources/twin-cities-historical-landuse-markov`

That shared source contains:

- `data/markov_gis_public_source_subset/Markov_database`: publication-aligned Markov database subset, excluding 2000 folders and broad unrelated material.
- `data/markov_gis_public_source_subset/Landuse_GIS`: publication-aligned land-use GIS subset, excluding 2000 folders.
- `data/data_curation_twin_cities_source_maps/Twin Cities Land Use Maps/`: source-map preservation copy from `Documents/Projects-Completed/Data Curation`.
- `data/data_curation_twin_cities_source_maps/Twin Cities Network Maps/`: source network-map preservation copy from `Documents/Projects-Completed/Data Curation`.
- `documentation/UMN_Digital_Conservancy_Deposit_Agreement_Historic_Twin_Cities_Maps.pdf`: UMN Digital Conservancy deposit agreement for "Historic Twin Cities Land Use Maps and Street Networks".
- `metadata/PUBLIC_DEPOSIT_LINKS.csv`: public UDC/DRUM repository links for the chapter, deposited 1958/1968/1978 land-use maps, and 1920-1995 highway network.
- `metadata/DATA_CURATION_SOURCE_MAPS_MANIFEST.csv`, `metadata/DATA_CURATION_SOURCE_MAPS_SUMMARY.csv`, and `metadata/MARKOV_GIS_SOURCE_SUBSET_MANIFEST.csv`: shared-source manifests and summaries.

## Exclusions

The package intentionally excludes the broad NSF Career Network Growth and A2D project trees, 2000 GIS folders not needed for the chapter package, drafts, correspondence, presentations, administrative files, and `.DS_Store` system files. The chapter's large data evidence is held once in `_shared_sources/twin-cities-historical-landuse-markov`. Because the principal map/network source materials are already in UDC/DRUM, upload planning should link those deposits rather than duplicate that public repository content on GitHub.

## Upload Notes

The shared Markov/GIS subset is about 1.1 GB. The Data Curation source-map copy is about 1.2 GB and is treated as a local reference mirror of already deposited public UDC/DRUM assets. For upload, link the public deposits in `_shared_sources/twin-cities-historical-landuse-markov/metadata/PUBLIC_DEPOSIT_LINKS.csv` and avoid duplicating the deposited source-map/network archives on GitHub. This data package is shared with `paper-2015-07`.

Generated: 2026-05-17 15:47:26

<!-- package-hardening-status:start -->
## Package Hardening Status

Generated: 2026-05-21 20:04:48 AEST

- Pipeline: `UPLOADED`
- Sidecars added/updated: `PACKAGE_STATUS.md`, `PACKAGE_MANIFEST.csv`, `LICENSE_STATUS.md`.
- Paper reference copies are for local audit convenience and are not public-upload assets without rights review.
- Final GitHub upload should use the manifest include statuses and the license-status note.
<!-- package-hardening-status:end -->
