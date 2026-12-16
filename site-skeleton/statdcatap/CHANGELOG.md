# **Consolidated Changelog**

This changelog provides an overview of the changes incorporated in StatDCAT-AP 3.0.0. A complete list of the issues closed with this release is accessible on [GitHub](https://github.com/SEMICeu/StatDCAT-AP/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%3A3.0.0).

# **Editorial changes**
- Updated statdcatap prefix
- Added information on working groups
- Added missing prefixes to overview table and used prefixes
- Updated Related work section [#29](https://github.com/SEMICeu/StatDCAT-AP/issues/29)
- Removed outdated parts from StatDCAT-AP 1.0.1 - Objectives and roadmap, DCAT and DCAT-AP from Related Work, part of background
- Removed duplicate section in Scope of application profile
- Updated stakeholders and acknowledgments
- Issue [DCAT-AP#482](https://github.com/SEMICeu/DCAT-AP/issues/482), `High Value datasets` changed to `High-Value datasets` 
- Clarified that StatDCAT-AP 3.0.0 extends DCAT-AP 3.0.1 and updated the corresponding reference
- Updated the SDMx-to-StatDCAT-AP mapping documentation [#33](https://github.com/SEMICeu/StatDCAT-AP/issues/33)
- Updated the Introduction, Background, Terminology, Related Work, and use cases [34](https://github.com/SEMICeu/StatDCAT-AP/issues/34) to reflect the current statistical data publication and harvesting context

  
## **Data model adaptations**
- Updated usage note of `statistical unit of measurement` [#9](https://github.com/SEMICeu/StatDCAT-AP/issues/9)
- Updated definition and usage note of `number of data series` [#11](https://github.com/SEMICeu/StatDCAT-AP/issues/11), added example
- Added usage guidelines on `Dataset Series` [#13](https://github.com/SEMICeu/StatDCAT-AP/issues/13), added `documentation` and `theme`, added `DatasetSeries.inseries` to support nested Dataset Series
- Added usage note on `Dataset.source` about multidimensional datasets, added example [#18](https://github.com/SEMICeu/StatDCAT-AP/issues/18)
- Added Dataset.status [#26](https://github.com/SEMICeu/StatDCAT-AP/issues/26) and controlled vocabulary to be used, also added it to Dataset Series.
- Added Dataflow with properties [#24](https://github.com/SEMICeu/StatDCAT-AP/issues/24)
- Added Dataset.DataStructureDefinition [#21](https://github.com/SEMICeu/StatDCAT-AP/issues/21)
- Added Dataset.measure [#19](https://github.com/SEMICeu/StatDCAT-AP/issues/19)
- Added `Standard.conformsTo` to support indicating the specification a linked schema follows [#25](https://github.com/SEMICeu/StatDCAT-AP/issues/25), added example
- Added guideline on usage of CSV on the Web for statistical CSV datasets [#17](https://github.com/SEMICeu/StatDCAT-AP/issues/17)
- Added support for linking Metadata report to Dataset and Dataflow [#28](https://github.com/SEMICeu/StatDCAT-AP/issues/28), included example
- Added `Dataset.replaces` and `DatasetSeries.replaces` to further support [#26](https://github.com/SEMICeu/StatDCAT-AP/issues/26)
- Added a recommendation to use one Dataset description for both StatDCAT-AP and DCAT-AP HVD metadata when a statistical dataset qualifies as a High-Value Dataset [#22](https://github.com/SEMICeu/StatDCAT-AP/issues/22)
- Updated the usage note for Dataset `quality annotation` (dqv:hasQualityAnnotation) [#32](https://github.com/SEMICeu/StatDCAT-AP/issues/32).
