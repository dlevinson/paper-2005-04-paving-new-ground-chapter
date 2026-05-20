# Source Locations And Hydration Plan

## Local Sources

The likely primary source family is `/Users/dlev2617/Documents/Data/~Nexus_Data/NSF Career Network Growth/Network Growth CDs/Network Growth CDs/Markov_database`. It contains year-specific GIS and result-workbook materials aligned with the chapter's land-use/highway years. The related folders `/Users/dlev2617/Documents/Data/~Nexus_Data/NSF Career Network Growth/Network Growth CDs/Network Growth CDs/Landuse_GIS` and `/Users/dlev2617/Documents/Data/~Nexus_Data/NSF Career Network Growth/Network Growth CDs/Network Growth CDs/Landuse` appear to contain source land-use GIS/map inputs.

The supporting highway-evolution source family is `/Users/dlev2617/Documents/Data/~Nexus_Data/IfTheyCome`. Three small readable workbooks from that folder have been copied into this package for review.

## Files Copied

The paper folder now includes small inspected workbooks and modernized XLSX sidecars for the small workbooks. The publication-aligned `Markov_database` subset and `Landuse_GIS` subset have been moved to `_shared_sources/twin-cities-historical-landuse-markov/data/markov_gis_public_source_subset` so they can be referenced by both `paper-2005-04` and `paper-2015-07` without duplication.

## Files Not Copied

The broad `Landuse` source-map folder is not copied. It contains large PSD/TIF map scans and is not needed for the chapter-level archive now that the GIS/Markov subset is staged. Broad NSF Career Network Growth, A2D, drafts, correspondence, and administrative files are also excluded.

## Curation Completed

The relevant publication years and directly related result/GIS layers have been staged in the shared source package. Small old Excel workbooks remain in this paper folder with modern XLSX sidecars and sheet metadata. Large result workbooks and GIS layers are preserved as originals with checksums rather than converted in bulk.

The remaining issue is upload mechanics, not source discovery: the shared data payload is approximately 2.3 GB and should use Git LFS, a GitHub release asset, or an external archival data deposit if ordinary Git storage is undesirable.

## Exclusions

Do not dump the broad NSF Career Network Growth, A2D, or Access to Destinations project trees into this paper package. Exclude drafts, correspondence, presentations, administrative files, and unrelated source folders.
