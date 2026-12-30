# P vs NP research archive

This repository collects research papers, companion packages, and an interactive atlas. The original filenames are preserved.

## Explore the collection

- [November 29 research atlas](Nov29_PvsNP_Complete_Atlas/README.txt) describes the 31 source PDFs, searchable workbook, and graph data.
- [Interactive research map](Nov29_PvsNP_Complete_Atlas/Research_Map.html) opens in a browser after cloning. Keep the adjacent `sources` directory in place so the PDF links work.
- [LXXVIII paper](P_vs_NP_LXXVIII_Constructive_Closure.pdf) and [research package](pvsnp%20%282%29.zip) are in the repository root alongside earlier papers and packages.
- The SDS Constraint Engine is available as [version 1](SDS_Constraint_Engine_v1_Complete.zip) and [version 2](SDS_Constraint_Engine_v2_Complete_2026-12-01.zip).

## Download the full archive

The 335 MB file `pvsnp (2).zip` uses Git Large File Storage. With [Git LFS](https://git-lfs.com/) installed, run the following commands to download the collection.

```sh
git lfs install
git clone https://github.com/Ric-Royal/pvsnp.git
cd pvsnp
git lfs pull
```

The [original checksum file](P_vs_NP_LXXVIII_Research_Package.zip.sha256) calls this ZIP `P_vs_NP_LXXVIII_Research_Package.zip`. To verify the file under its local name in PowerShell, run the command below and compare the hash with the checksum file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'pvsnp (2).zip'
```
