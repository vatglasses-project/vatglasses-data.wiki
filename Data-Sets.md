VATGlasses is formed of lots of individual data sets. Each data set covers one (and occasionally multiple) countries, usually within the remit of a single vACC. Occasionally, a country is split into multiple datasets (e.g. if it's very big or split across several divisions), but in most cases this should be avoided.

Every data set is contained within a separate file and the file structure is identical throughout. Some VATGlasses pages display multiple data sets at once and some data sets are displayed on multiple VATGlasses pages.

All VATGlasses FIRs are **open-source** and welcome community contributions - please feel free to pull request a change if you notice an issue!

## Managed by Local Staff
These data sets each have a nominated vACC staff member, who is responsible for maintaining the set within this repository. The nominated staff member also has access to our test repository, so will be able to review any changes you propose.

Please be aware that they are likely to receive periodic bulk updates when local sector files change, so some pull requests may be rejected by local staff.

A full list of locally managed data sets can be found [here](https://github.com/lennycolton/vatglasses-data/blob/main/Owners.xlsx). **N.B.** Some of the listed data sets may still be under development and not yet ready for release.

## Managed by the VATGlasses Team

These data sets rely entirely on community support to remain current. VATGlasses is maintained by only one person, so naturally some data may become outdated. If you notice an issue - please do pull request in the necessary changes!

If you are a member of local staff and would like to take ownership over your data set, please open an issue.

A full list of VATGlasses-managed data sets can be found [here](https://github.com/lennycolton/vatglasses-data/blob/main/Owners.xlsx). 

## Special Data Sets

`nodata.json` contains basic data (FIR boundaries, airport definitions without ownership, and blanket CTR position definitions) for all FIRs which are not part of a VATGlasses data set.

`fss.json` contains position definitions for large FSS positions which cover sectors across many VATGlasses data sets.