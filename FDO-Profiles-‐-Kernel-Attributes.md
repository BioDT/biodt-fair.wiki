The kernel attributes are mandatory to all BioDT FDOs regardless of their type. They contain fundamental information such as the type of digital object, license, author or the creation date. Other pages will tackle the type-specific attributes for each of the BioDT FDO Profiles. The definition of the FDO Types and Profiles (including the kernel and type-specific attributes) was set as one of the first tasks to tackle in the milestone [_MS26 - Implementation Plan for the FDO Layer by the RIs_](https://tt.eduuni.fi/sites/csc-rdi-fileshare/BioDT/WP5%20-%20Improving%20Quality%20of%20Data%2C%20Workflows%20and%20Models%20through%20FAIR%20Principles/Milestones/MS26%20Implementation%20Plan%20for%20the%20FDO%20Layer).

This page is intended as a place for documentation, and contains the current set of kernel metadata attributes for the BioDT FDO Profiles. However, in the discussions section changes can be suggested. Also, the FDO Profiles will be provided as RO-Crate Profiles in this repository.

For now, the kernel attributes have been kept to a minimum. This is mainly to ease adoption by the different prototype digital twins (pDTs). As more attributes are needed, they can be incorporated in the table below.

## Kernel Attributes Table

| Index | Property | Description | Type  |  Cardinality | Comments |  Example |
|:-:|:---:|:---------------|:---:|:-:|:---|:----:|
| 1 | [profile](https://www.w3.org/ns/dx/prof/Profile) | The FDO profile that a certain metadata description follows. | [URL](https://schema.org/URL) | 1/1 |  | https://hdl.handle.net/21.T11148/d8de0819e144e4096645 |
| 2 | [license](http://schema.org/license) | License for the FDO the metadata description is about.  |  [URL](https://schema.org/URL) | 1/1 | The FDO might have a certain license, however, the metadata file should have a CC0 license.  | http://creativecommons.org/licenses/by/4.0/ |
| 3 | type | The type of digital object (e.g. Dataset, Model, Workflow...) from a controlled vocabulary in BioDT.  |  [Text](https://schema.org/Text) or [URL](https://schema.org/URL) | 1/1 |   | BioDTModel |
| 4 | [pid](http://schema.org/identifier) | An identifier for the FDO. Ideally, a globally unique, persistent and resolvable identifier. |  [Text](https://schema.org/Text) or [URL](https://schema.org/URL) | 1/1 |   | https://doi.org/10.1111/1365-2664.12222 |
| 5 | [dateCreated](http://schema.org/dateCreated) | Date of creation of the FDO.  |  [Date](https://schema.org/Date) | 1/1 |   | 2014-03-04 |
| 6 | [dateModified](http://schema.org/dateModified) | Most recent date where the FDO was modified. |  [Date](https://schema.org/Date) | 1/1 |   | 2014-03-04 |
| 7 | [author](http://schema.org/author) | Author of the FDO. | [Person](http://schema.org/Person) | 1/many | If possible, use an ORCiD, otherwise use full name in natural order. | https://orcid.org/0000-0003-0791-7164 |