This page contains the current description of the kernel metadata attributes for the BioDT FDO Profiles. These attributes are shared among all BioDT FDOs, 

Other pages will tackle the type-specific attributes for each of the BioDT FDO Profiles.


## Kernel Attributes Table

| Index | Property | Description | Type  |  Cardinality | Comments |  Example |
|:---:|:---:|---|---|---|---|---|
| 1 | [profile](https://www.w3.org/ns/dx/prof/Profile) | The FDO profile that a certain metadata description follows. | [URL](https://schema.org/URL) | 1/1 |  | https://hdl.handle.net/21.T11148/d8de0819e144e4096645 |
| 2 | [license](http://schema.org/license) | License for the FDO the metadata description is about.  |  [URL](https://schema.org/URL) | 1/1 | The FDO might have a certain license, however, the metadata file should have a CC0 license.  | http://creativecommons.org/licenses/by/4.0/ |
| 3 | type | The type of digital object (e.g. Dataset, Model, Workflow...) from a controlled vocabulary in BioDT.  |  [Text](https://schema.org/Text) or [URL](https://schema.org/URL) | 1/1 |   | BioDTModel |
| 4 | [pid](http://schema.org/identifier) | An identifier for the FDO. Ideally, a globally unique, persistent and resolvable identifier. |  [Text](https://schema.org/Text) or [URL](https://schema.org/URL) | 1/1 |   | https://doi.org/10.1111/1365-2664.12222 |
| 5 | [dateCreated](http://schema.org/dateCreated) | Date of creation of the FDO.  |  [Date](https://schema.org/Date) | 1/1 |   | 2014-03-04 |
| 6 | [dateModified](http://schema.org/dateModified) | Most recent date where the FDO was modified. |  [Date](https://schema.org/Date) | 1/1 |   | 2014-03-04 |
| 7 | [author](http://schema.org/author) | Author of the FDO. | [Person](http://schema.org/Person) | 1/many | If possible, use an ORCiD, otherwise use full name in natural order. | https://orcid.org/0000-0003-0791-7164 |