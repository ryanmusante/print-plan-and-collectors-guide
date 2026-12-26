# Changelog

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Editions of **Print Plan & Collector’s Guide** carry integer revision numbers paired with ISO `YYYY-MM-DD` publication dates.

## [Unreleased]

No unreleased changes.

## [Revision 9] - 2026-12-25

### Added

- Published the [44-page Revision 9 guide](Print_Plan_and_Collectors_Guide.pdf) (linearized tagged `PDF 1.7` / ISO 14289-1 `PDF/UA-1`, 441,286 bytes, 121 bookmarks, 204 named destinations, 766 internal links and 387 external links across 259 unique `https://` addresses).
- Added [page 12 (`Record ID lookup`)](Print_Plan_and_Collectors_Guide.pdf#page=12) mapping all 67 permanent record IDs (`B01`–`B15`, `C01`–`C17`, `E01`–`E22`, `F01`–`F07`, `L01`–`L04`, `P01`–`P02`) to their catalog and index pages.
- Added `C17` (*Space Hell*, co-written by D.J. Kirkbride and Adam P. Knave, drawn by Felipe Sobreiro and lettered by Frank Cvetkovic; `$9,757` against a `$9,000` goal from `377` backers) to [2026 campaigns](Print_Plan_and_Collectors_Guide.pdf#page=17) and `26` ([Smartpress](https://www.smartpress.com/offering/perfect-bound-book) PUR perfect-bound books and [Trustpilot profile](https://www.trustpilot.com/review/smartpress.com)) to [Print sources 14–26](Print_Plan_and_Collectors_Guide.pdf#page=10).
- Added prepress specifications for spine-parallel long-grain stock ([page 3](Print_Plan_and_Collectors_Guide.pdf#page=3)), KDP barcode (`2.0 × 1.2 in`) and hardcover hinge (`0.40–0.50 in`) keep-out zones plus tagged `<Figure>` vector bleed diagrams ([page 6](Print_Plan_and_Collectors_Guide.pdf#page=6)), and Total Ink Coverage (`at most 240%` uncoated/IngramSpark, `at most 300%` coated digital), `PDF/X-1a:2001` vs. `PDF/UA-1` export profiles, and a tagged `<Figure>` spine-spread diagram ([page 7](Print_Plan_and_Collectors_Guide.pdf#page=7)).
- Added `[high]`, `[medium]` and `[low]` edition-identification confidence grades, a dagger (`†`) legend for access-gated marketplace captures, direct-market (LCS) vs. book-trade release date splits (`B01`, `B08`, `B09`, `E17`, `F05`), and cross-references to [Reading & Collecting: Horror and Rome in Comics (Revision 18)](https://github.com/ryanmusante/reading-collecting-horror-rome-comics).
- Added December 25, 2026 Trustpilot ratings ([page 8](Print_Plan_and_Collectors_Guide.pdf#page=8), capturing Blurb’s drop to `2.3`, PrestoPhoto’s growth to `145` reviews, and Smartpress’s `4.0` live rating vs. `4.8` site badge), `L02` Cover D’s `$4.99` price, `B08`’s companion DRM-free PDF ISBN `9781945820656`, `B11`’s [November 27 creator notice](https://nocturnals.com/?q=node/414) and direct Bud’s Art Books pricing ([`$35.00` signed](https://budsartbooks.com/products/dan-breretons-nocturnals-darkly-signed), [`$75.00` remarque](https://budsartbooks.com/products/dan-breretons-nocturnals-darkly-signed-with-original-drawing)), `E13`’s physical specs (`179` pages, `8 × 10 in`, `$30.00`), `E14`’s `12`- vs. `13`-story solicitation split, `E21`’s Amber Benson foreword, `F03`’s `9780938782605` `$69.95` / 200-copy record, `F04`’s December 8 survey rollout update, and published retail MSRPs across all ISBN-bearing entries.
- Added a [`File details`](README.md#file-details) table, a three-file SHA-256 verification pipeline and `veraPDF` `PDF/UA-1` check in [`README.md`](README.md#verify-the-download), and the [Historical revision ledger](#historical-revision-ledger) below.

### Changed

- Harmonized copyright, SIL OFL 1.1 Noto font disclosures and third-party trademark scope (`© 2026 Ryan Musante`, CC BY 4.0) across the PDF and [`README.md`](README.md#license-and-attribution) while preserving byte-clean [`LICENSE`](LICENSE) text for GitHub SPDX `CC-BY-4.0` detection.
- Updated `B01`’s active signed eBay listing [`237130667791`](https://www.ebay.com/itm/237130667791) from `$189.69` OBO (Dec 2) to `$159.69` OBO + `$13.69` shipping (Dec 25), and synchronized `L01` on [page 13](Print_Plan_and_Collectors_Guide.pdf#page=13) to `$91,186` from `708` backers (`$125.00` retail hardcover MSRP).
- Expanded `E17`’s shared-ISBN warning (`9781912571505`) across all three Blue Fox 2025 formats—[Hardback (`£25.00`)](https://bluefoxbookstore.com/product/the-thing-on-the-doorstep-hardback/), [Paperback (`£15.00`)](https://bluefoxbookstore.com/product/the-thing-on-the-doorstep-graphic-novel-paperback/) and [Digital (`£9.00`)](https://bluefoxbookstore.com/product/the-thing-on-the-doorstep-graphic-novel-digital/)—and credited letterer Rob Jones.
- Upgraded all PDF table headers (`/TH` `/Scope /Column`), link annotations (`/Contents` descriptions and strict inline `<Link>` structure tagging), heading hierarchy (`H1` → `H2`), and WCAG 2.2 AAA text / SC 1.4.11 non-text border contrast (`veraPDF 1.30` `PDF/UA-1` compliant with `0` failed rules).
- Converted all page numbers in [`README.md` (`Find a section`)](README.md#find-a-section) into clickable `#page=N` links.

### Removed

- Removed the unused, unsubsetted `/QuoteSans` (`NotoSans-Regular`, `WinAnsiEncoding`, `35,884` raw / `20,959` compressed bytes) font resource previously attached to all 40 pages and eliminated fallback non-Noto font substitution.
- Removed detached `<ol>` trailing list numbers (`1.`, `2.`, `3.`, `4.`) from the bottom of [page 8](Print_Plan_and_Collectors_Guide.pdf#page=8) so copy-paste and assistive reading streams flow sequentially.
- Removed the Russian-locale `/ru/` path on `B15`’s PriceCharting sale-history link, the `?m=0` query parameter on `B12`’s Blogger source, the stale `"revised December 7, 2026"` credit string in `README.md`, and the superseded `C06` July 31 date-conflict note.

### Fixed

- Corrected `F01` (*Cal McDonald: Plague of Evil & Other Stories*) funding dates from `Sep 23–Oct 16, 2026` to `Sep 23–Oct 15, 2026` across Kickstarter (`$21,193` / `354` backers with late pledges) and BackerTracker (`$20,868` / `349` backers).
- Restored the missing `#page=5` anchor target in the December 15 changelog entry and consolidated duplicate same-date `##` headings under sequential revision identifiers.

## [Revision 8] - 2026-12-17

### Fixed

- Added the [December 17 comparison](README.md#campaign-status-on-december-25-2026) for the two funding totals displayed for `L01` (`$91,186` from `708` backers vs. `$91,106` from `707` on December 16).

## [Revision 7] - 2026-12-16

### Added

- Added a [seven-product price table](README.md#check-the-seven-print-charges) with U.S. rates, proof conditions and printer links, plus a [break-even delivered comparison](README.md#check-the-break-even-price), three catalog page counts for `E03` and SHA-256 verification commands.
- Linked the `P01` freight estimate, `P02` preview and `F07` dispatch schedule, and distinguished `E10` retail paperback and `E17` print variants.

### Changed

- Confirmed December 16 status across all four watchlist projects, dated printer ratings, and replaced the blank grid on [page 5](Print_Plan_and_Collectors_Guide.pdf#page=5) with three hypothetical quotes ordered for row-wise copying.
- Updated `L01` and `L02` from their earlier `$90,975 / 705` and `$12,654 / 199` snapshots, separated original and relaunched campaigns for `E16` and `F03`, and clarified freight estimates vs. carrier parcel scans.
- Clarified [KDP proof markings and author copies](https://kdp.amazon.com/en_US/help/topic/G7BBN68RYX5UMDZF), shipping exclusions, cover templates and damaged Lulu deliveries, and matched four eBay offers (`B03`, `B06`, `B11`, `B12`) to item numbers and ZIP `85032` shipping quotes.

### Fixed

- Distinguished `B12`’s `$170` signed hardcover with COA from the `$975` OBO lettered sketch copy and improved line breaks on measurements and calculations.

## [Revision 6] - 2026-12-15

### Added

- Added the [KDP proof order limit](https://kdp.amazon.com/en_US/help/topic/GVEG4YA9G2T7N6DR), a full-bleed `2,625 × 3,375 px` example, retail paperback ISBN `9798888760338` for `B09`, and conflict flags for `F03` (`978-0-938782-59-9`) and `E17` (`9781912571505`).

### Changed

- Provided 26 spaces for handwritten quotes on [page 5 of the guide](Print_Plan_and_Collectors_Guide.pdf#page=5), separated interior pages from Mixam/Printivity cover sides, and dated review profiles and `L02` evidence.

### Fixed

- Restored `E07`’s archived [shop offer](https://web.archive.org/web/20230329105315/https://bandofbards.com/product/fts/) and [digital release](https://web.archive.org/web/20230112210652/https://globalcomix.com/c/from-the-static/chapters/en/1/), replaced the stale `F05` paperback link, repaired 66 index reference tags and verified automated `PDF/UA-1` checks in veraPDF `1.30`.

## [Revision 5] - 2026-12-12

### Added

- Published the 40-page edition (`d5e54bc`) with 66 records, 236 printed source addresses, 116 bookmarks, 197 named destinations, a second dated Trustpilot/Feefo comparison and the December 8 `P02` 22-page preview update.

### Changed

- Distinguished the 120-page book job from the reference guide, recalculated all seven one-copy print charges, documented conflicting Blurb/Printivity/PrintNinja limits, updated `L02`, `L03`, `C11`, `C12` (`$156,673` / `1,916` backers) and `E21`, and separated `Cinema Purgatorio` reward caps from print runs.

### Fixed

- Restored campaign dates and sources for `B03`–`B05`, separated both `Tales from the Cryptic Closet 4` campaigns and separated FantaCo’s failed 2019–20 `Gore Shriek` campaign from its funded 2020 relaunch.

## [Revision 4] - 2026-12-07

### Added

- Expanded the 20-page source through 23-, 30- and 32-page US Letter layouts (`11 pt` body, `10 pt` references, `9 pt` running headers/footers), added `E22` (*Day of the Dead Girl Special Edition*), grouped 53 printer links into 25 numbered references and added bidirectional record-to-source links.

### Changed

- Replaced the live campaign list with the dated `L01`–`L04` watchlist, moved `E20` and `F07` to *2026 campaigns* and `F05` to *Earlier campaigns* without altering their IDs, and corrected full-bleed US Letter dimensions (`8.75 × 11.25 in` Lulu, `8.625 × 11.25 in` KDP), 60 lb vs. 80 lb spine guidance and multi-currency symbols (`CA$`, `£`, `€`).

## [Revision 3] - 2026-12-06

### Added

- Added [`README.md`](README.md) reader notes and a `CC BY 4.0` [`LICENSE`](LICENSE) (`75173a9`).

## [Revision 2] - 2026-12-03

### Changed

- Audited printer rates and classified the original 65 records in the December 2 snapshot (`31` confirmed, `2` updated, `8` partial, `24` unreachable prior to subsequent recovery).

## [Revision 1] - 2026-12-02

### Added

- Compiled the initial U.S. single-copy print plan and crowdfunded horror-comic edition catalog.

## Historical revision ledger

| Revision & Date | Commit / Artifact | Pages | Bytes | PDF SHA-256 |
| --- | --- | ---: | ---: | --- |
| Revision 9 · `2026-12-25` | `Print_Plan_and_Collectors_Guide.pdf` | 44 | 441,286 | `2800c7c9a7c3763a33c571b127cf969c2bb617609c4ea5f59838455743bfc992` |
| Revision 8 · `2026-12-17` | [`2136524`](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/213652418179338263d59e1011435175ab6ab170) | 40 | 325,905 | `af5172183a3312e986bcce4350b06c52a4a59d73b2e49ad12e02464059199945` |
| Revision 5 · `2026-12-12` | [`d5e54bc`](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/d5e54bc) | 40 | — | Historical 40-page baseline |
| Revision 4 · `2026-12-07` | [`9e86b62`](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/9e86b62c30e849992234709b8c85e22af4286301) | 32 | — | 32-page print edition (66 records) |
| Revision 3 · `2026-12-06` | [`75173a9`](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/75173a9) | 20 | — | Initial public PDF release |

[Unreleased]: https://github.com/ryanmusante/print-plan-and-collectors-guide/compare/main...HEAD
[Revision 9]: https://github.com/ryanmusante/print-plan-and-collectors-guide/compare/213652418179338263d59e1011435175ab6ab170...main
[Revision 8]: https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/213652418179338263d59e1011435175ab6ab170
[Revision 7]: https://github.com/ryanmusante/print-plan-and-collectors-guide/commits/213652418179338263d59e1011435175ab6ab170
[Revision 6]: https://github.com/ryanmusante/print-plan-and-collectors-guide/commits/213652418179338263d59e1011435175ab6ab170
[Revision 5]: https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/d5e54bc
[Revision 4]: https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/9e86b62c30e849992234709b8c85e22af4286301
[Revision 3]: https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/75173a9
[Revision 2]: https://github.com/ryanmusante/print-plan-and-collectors-guide/commits/75173a9
[Revision 1]: https://github.com/ryanmusante/print-plan-and-collectors-guide/commits/75173a9
