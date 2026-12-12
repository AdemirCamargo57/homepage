# Content migration and review status

Updated: December 12, 2026.

## Website

Implemented: all seven agreed sections, responsive layouts, publication search and filters, downloadable BibTeX, a weekly PDF teaching catalog, print styles, GitHub Pages deployment workflow, and maintenance instructions. Each page has its own meta description.

The site was first published at <https://ademircamargo57.github.io/myWebPage/>. The base path is now `/homepage`, matching a rename of the GitHub repository to `homepage`; the new address is <https://ademircamargo57.github.io/homepage/> once the repository is renamed and the change is pushed. GitHub Pages does not redirect the old project address. No domain or DNS changes are part of this update.

## Biography

The biography combines the supplied Lattes CV, ORCID biography, and existing website. As instructed, the Lattes dates take precedence: Chemistry 1987; Pure Mathematics 2000; UEG employment beginning in 2003, with Anápolis from 2004. The original curriculum PDF remains local and is excluded from Git and published files. Residential address, birth details, and personal contact information have not been included.

## Publications

The curated snapshot contains **103 journal articles, three preprints, and three conference contributions** (109 records). All 98 numbered journal entries in the supplied CV have been accounted for. Original published titles are retained, including Portuguese titles. Preprints are listed separately from journal articles even when a related final article exists.

The first extraction missed four inline-numbered CV entries; the corrected parser asserts a complete 1–98 sequence. The four recovered entries are the Clinoptilolite study (2015), Computational Quantum Chemistry Applied to Drug Modeling (2005), Validation of Polymorphic Drugs (2005), and Ab Initio and Chemometric Studies of Quinone Compounds (2003). Bibliographic details follow the supplied CV where no matching ORCID record exists; missing DOIs are not invented.

Five name-match records in ORCID are excluded **as confirmed by the author**: Pectin-based Polymer Electrolytes with Ir(III) Complexes; Reply to Stokic and Curt; Stem Cells in the Treatment of Chronic Spinal Cord Injury; On-line Mass Spectrometry Investigation of CO₂ Reduction on Platinum; and H-reflex in Spastic Patients. The H1N1 chalcone study (*Revista Processos Químicos*, 2023) was first excluded as an apparent duplicate, but no other record of it was on the site; it was restored on December 12, 2026. Detailed reconciliation is retained locally in `working/bibliography-reconciliation.json`.

On December 12, 2026, the site was compared with the ORCID record and OpenAlex works for ORCID 0000-0001-9016-222X; the linked Google Scholar profile could not be read automatically. Seven works with the author's name that were absent from the site were added from their Crossref records: five journal articles (*Revista Processos Químicos* 2012, 2013, 2023, and 2026, and the 2024 *Molecules* version of the Part XX benzylidenecyclanone study, previously listed only as a preprint) and two 2015 extended abstracts. The extended abstracts appeared in *Revista Processos Químicos* 9(18), a proceedings-style issue of 83 short contributions, so they are labeled as conference papers. None of the seven appears in the supplied CV export. Crystal-structure deposits, other conference abstracts, the doctoral thesis (2001), and the master's dissertation (1998) found in OpenAlex were not added. A 2026 corrigendum to the cobalt(II)–chitosan article (DOI 10.1016/j.comptc.2026.115982) is not listed separately.

This is a complete reconciliation of the **journal-article list supplied**, not a claim that all lifetime conference presentations, books, chapters, or other outputs have been recovered. The CV's summary mentions additional output categories without full itemized records in this export. Add those if a complete all-output bibliography is desired.

Author lists are displayed in a single `Given Family` style. Records imported from the Lattes CV in uppercase `FAMILY, GIVEN` form use the Crossref author names where Crossref lists the same authors in the same order; otherwise the CV names are reformatted without changing order or spelling, apart from restoring missing final periods on initials and the accent in “João.” Older *Revista Processos Químicos* records keep the CV author lists because their Crossref metadata differs in order and names. BibTeX author fields for these records use `Family, Given` form.

The Journal of Molecular Liquids article on vitamin C photostability (DOI 10.1016/j.molliq.2026.129866) now includes volume 459 and article number 129866, confirmed against its Crossref record. The related conference abstract, “Photostability of Vitamin C: Surface Hopping Dynamics and intramolecular load transfer analysis,” remains undated: its proceedings page could not be retrieved automatically and no other source confirmed the event or year. A doubled `http://https://` prefix in the Multi-Science Journal record (2015) was corrected.

## Teaching Materials — PDF catalog

The teaching section now publishes author-supplied PDFs. All 13 former Markdown and HTML lesson sources and their dedicated lesson layout were removed. Main site pages and unrelated biography, research, contact, publication, and navigation behavior are preserved. The lesson collection, lesson-only JavaScript, and external MathJax loader are no longer used.

The public page remains at `/teaching/`, with the navigation label **Teaching Materials**. Entries are sorted by numeric week in ascending order. Each entry displays its publication date, title, optional page count, and a short description. PDF links explicitly indicate that they open in a new tab and use `target="_blank"` with `rel="noopener noreferrer"`.

### Current catalog

The catalog lists seven PDFs, posted between November 1 and November 11, 2026. Page counts were checked against the files.

| Week | Title | File | Pages |
| --- | --- | --- | --- |
| 1 | Calculus of Variations | `CAP_I_A_EN.pdf` | 18 |
| 2 | Functionals | `CAP_I_B_EN.pdf` | 28 |
| 3 | Lagrange Multipliers | `CAP_I_C_EN.pdf` | 5 |
| 4 | Finite Difference Method | `CAP_I_D_EN.pdf` | 3 |
| 5 | The Verlet Algorithm | `CAP_I_E_EN.pdf` | 7 |
| 6 | Vector Spaces | `CAP_I_F_EN.pdf` | 20 |
| 7 | Natural Transition Orbitals (NTOs) | `CAP_VI_C_EN.pdf` | 18 |

The PDFs are author-supplied and published unedited. The homepage lists the first three entries, each linking to its own entry in the catalog (`/teaching/#material-<week>`). The four images left over from the removed molecular-properties lesson are no longer published; a local copy is kept in `working/removed-lesson-assets/`. The original curriculum PDF remains excluded from Git and the published website.

### Weekly updates

Upload each new PDF to `assets/teaching/` and add one entry to `_data/teaching_materials.yml`. The catalog and homepage teaching links update automatically during the Jekyll build. See the weekly PDF instructions in `README.md`. There is no need to create a lesson page, edit navigation, or convert the PDF to HTML.

Old lesson URLs no longer publish content. The current catalog remains at the existing `/teaching/` address. No replacement PDF is invented for a removed lesson.

## Verification

Build and verification results for this update are recorded locally in `working/validation.json`. Checks cover the main HTML pages, local links and fragments, PDF new-tab attributes, matching source/build PDF bytes, bibliography files, and removal of generated HTML lesson pages. The existing deployment workflow remains unchanged.

When the catalog was first published, its PDF opened in a separate tab while the catalog stayed open, the catalog had no page-level horizontal overflow in a narrow preview, and publication search returned 8 of 102 records for “solvation.” The December 12, 2026 update was checked with a Jekyll build and `tools/validate_site.py`; it was not reviewed in a browser.
