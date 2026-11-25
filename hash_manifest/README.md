# Checksum manifest of the published archive

md5 and sha256 for every file epstein-data.com serves or holds, computed
2026-11-25 in a single read pass per file.

| manifest | files | content hashed | notes |
|---|---|---|---|
| `served_efta_reocr.part01-06.csv.gz` | 1,389,967 | 295.30 GB | the re-OCR'd PDFs served at `/pdf/<id>.pdf` |
| `houseoversight.csv.gz` | 30,949 | 43.72 GB | House Oversight page images (JPEG) |
| `broken_pdfs_mirror.csv.gz` | 22,207 | 14.61 GB | local mirror for EFTAs RollCall serves as a sentinel |
| `originals_ds12.csv.gz` | 13,094 | 18.23 GB | first-release originals, plus 110,617 symlinks |
| `dojogr_pdfs.csv.gz` | 1,645 | 16.21 GB | DOJ-OGR combined per-document PDFs |

**1,457,842 real files, ~388 GB.** Every per-directory total reconciles with
`du` on the serving host.

## Why this exists

These copies are the **first-release bytes**. Where they differ from the files
currently published at justice.gov, that difference is the record of what was
changed or removed after release. Publishing the hashes puts that record in
public hands rather than leaving it to rest on our storage alone, and it lets
anyone verify a file they downloaded from the site is the file we hold.

## Columns

`name`, `size`, `md5`, `sha256` — and in `originals_ds12`, also `kind`
(`file` or `symlink`) and `link_target`.

## The symlink caveat, which matters if you recompute these

`originals_ds12` is **110,617 symlinks against 13,094 real files**. Every
interior Bates number is a symlink to its parent document's PDF, so a file walk
that follows symlinks hashes the same parent about eight times and reports
~767 GB for an 18 GB directory. `du` does not follow symlinks and
`os.path.getsize` does; when the two disagree by a large factor, that is why.
Symlinks here are recorded as links and are not hashed through. The served
directory has no symlinks.

## Verifying one file

    curl -s https://epstein-data.com/pdf/EFTA00000001.pdf | sha256sum
    zcat served_efta_reocr.part01.csv.gz | grep '^EFTA00000001.pdf,'
