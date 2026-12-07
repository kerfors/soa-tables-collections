# soa-tables-collections

Semantic data created in a transparent way from clinical trial design documents, organised as collections of
studies. Not the complete content, but aspects of it. For protocols the centre is the Activities consolidated from the
Schedule of Activities (SoA) tables; the aspects are the parts related to them, such as eligibility, objectives and
endpoints, and the laboratory appendix.

Three layers per document, each traceable to a page of the file of record:

| Layer | Question | Producer | Folder |
|---|---|---|---|
| Activities | What does the SoA schedule? | [soa-tables](https://github.com/kerfors/soa-tables): AI extraction, mechanical checks, review, programmatic consolidation | `soa-tables/` |
| Evidence | Where is it printed? | [doc-transcript](https://github.com/kerfors/doc-transcript): layout rules only, sections, lists, tables, page anchors | `doc-transcript/` |
| Aspects | What does the document say about the Activities? | AI reading per aspect, linked to Activity IRIs, aligned with the evidence by program, reviewed by exception; PROV on every statement | `aspects/` (planned) |

**Browse:** [kerfors.github.io/soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) — the root
index links each collection index, and from there each protocol's review page, extraction log, consolidated view and
RDF.

## Origin

The inputs (SoA pages, extraction JSON, correction sidecars, extraction logs) were copied from
[soa2usdm-collections](https://github.com/kerfors/soa2usdm-collections) at `cdecda08`; everything derived was
regenerated with soa-tables. soa2usdm-collections is frozen and keeps the soa2usdm outputs.

## Layout

```
register.csv                              # file of record per protocol: sha256, File IRI, source
document_traits.csv                       # known hard spots per protocol: scanned pages, redactions, transcript faults
collections/{collection}/
├── collection.json
├── studies_protocols.xlsx
└── protocols/
    ├── index.html                        # collection index (generated)
    └── {protocol}/
        ├── {protocol}_soa.pdf            # SoA pages excerpted from the protocol
        ├── {protocol}_soa_pages/         # rendered page images + pages.json
        ├── soa-tables/
        │   ├── extracted/                # Layer 1: extraction JSON, corrections, extraction log, review page
        │   ├── resolved/                 # Layer 2
        │   ├── consolidated/             # Layer 3 + consolidation corrections sidecar
        │   └── rdf/{protocol}_facts.trig # transcription facts as RDF
        ├── doc-transcript/               # evidence layer for the aspects; failed checks in checks.json, shortfalls in document_traits.csv
        │   ├── {protocol}_checks.json    # check report (C1–C7), line ids only, no protocol text
        │   └── rdf/{protocol}_structure.trig  # document structure graph {M}/csp-text-v1
        └── aspects/                      # one graph per aspect; first aspect: Activity details
            ├── {protocol}_activity_review.html            # review page: details per Activity, quotes on the cited pages
            ├── {protocol}_activity_review_decisions.json  # review decisions sidecar (drafted on the review page)
            ├── {protocol}_activity_review.json            # Activity details for pages (schema activity-details-view 1.1: + highlight boxes; join on rows[].iri)
            ├── {protocol}_cdisc_links_review.html         # review page: lab, vital signs and ECG items linked to CDISC test terms
            ├── {protocol}_cdisc_links_review_decisions.json  # review decisions sidecar (drafted on the review page)
            ├── {protocol}_{lab,vs_eg}_cdisc_links.json    # CDISC links for pages (schema cdisc-links-view 1.0: test, specialization, specimen, unit at the cdisc-for-all pin; join on links[].activities)
            ├── context/{protocol}_*.json                  # protocol context the details are read from: soa2usdm (copied from soa2usdm-collections cdecda0) or, where it has none, doc-transcript context_read.py with its run record
            ├── pages/{protocol}_p{n}.png                  # images of the pages the quotes cite
            ├── rdf/{protocol}_lab_cdisc_links.trig        # lab items -> SDTM CT LB / MB / IS test terms (NCIt concept), COSMoS Specializations; AI proposals and checks as data, PROV
            ├── rdf/{protocol}_vs_eg_cdisc_links.trig      # measurement items -> SDTM CT VS / EG test terms, COSMoS Specializations, PROV
            └── rdf/{protocol}_activity_details.trig       # links to soa-tables Activity IRIs, cited quotes, page + quote-hash anchors, PROV
```

Full protocol PDFs are not stored here. `register.csv` names each file of record (the posted protocol document) by
its sha256 and source address; the RDF identifies the file by the same hash. The RDF interface is described in
soa-tables [`documents/rdf-interface.md`](https://github.com/kerfors/soa-tables/blob/main/documents/rdf-interface.md).

The `doc-transcript/` folder holds the document structure graph from
[doc-transcript](https://github.com/kerfors/doc-transcript): sections, headings, lists, labelled items, table and figure boxes, pages
and the link from the SoA table box to the soa-tables `SourceTable` (`dct:hasPart`). Its own terms (`ct:`) are at
[kerfors.github.io/doc-transcript/id/terms/](https://kerfors.github.io/doc-transcript/id/terms/). The text graph
(paragraph and item text, anchors) is not published.

The `aspects/` folder holds one graph per aspect and protocol. Each statement links to soa-tables Activity
IRIs and carries the short quote it rests on, with its page and a hash of the quote for the check against the
transcript; who or what made it, and who reviewed it, is stated with PROV-O. Short cited excerpts and images of the
cited pages are published; the full transcript text is not.

## Manifest

`collections/{collection}/studies_protocols.xlsx`: sheet `studies` (`nct_id`, `sponsor`, `study_acronym`, `study_code`,
`therapeutic_area`, `excluded_reason`; usdm_data has `d4k_folder` in place of `sponsor`, and a collection may add
columns of its own, e.g. `document_file`) and sheet `protocols` (`nct_id`, `soa_pages`, `protocol_url`; `soa_pages`
may list several comma-separated ranges).

**`soa_pages` are physical positions in the file of record** (`<id>.pdf`; the PDF viewer's page counter), not the page
numbers printed on the pages (decided 2026-12-04). Printed numbers are often missing, sometimes a sub-document's own
numbering, and in cpmp one lower than the physical page. The document page in the transcripts is the number in
`soa_pages`. usdm_data is the exception: its `soa_pages` are printed page numbers, and its column `soa_pages_physical`
gives the physical ranges (as many ranges, each of the same length; one or two pages higher in 14 protocols), taken
from `pages.json` `physical_page`. The extract notebook cuts `soa_pages_physical` where given, otherwise `soa_pages`.

**`sponsor` is the sponsor as printed on the protocol document**, the file of record — the organisation name as the
document gives it, not the current lead sponsor in ClinicalTrials.gov / AACT, which can name a later owner
(NCT03739203: Allergan on the document, AbbVie in AACT). A sub-study whose document prints no sponsor takes the sponsor
its master protocol prints (the cpmp sub-studies of H0P-MC-CPMP). Where `collection.json` derives the sponsor instead
(usdm_data, from `d4k_folder`), this rule does not apply.

## RDF

One TriG file per protocol, holding one named graph (the protocol's transcription). The SoA-specific terms (`st:`) and
the closed shapes are the SHACL file
[`schemas/rdf/soa-tables-facts.shacl.ttl`](https://github.com/kerfors/soa-tables/blob/main/schemas/rdf/soa-tables-facts.shacl.ttl)
in soa-tables; provenance and document structure use PROV-O, Dublin Core terms, FaBiO and DoCO (see
[Vocabularies](https://github.com/kerfors/soa-tables/blob/main/documents/rdf-interface.md#vocabularies)). To load every protocol into one dataset (Python, rdflib), from the repository root:

```python
from pathlib import Path
from rdflib import Dataset

ds = Dataset()
for f in sorted(Path("collections").glob("*/protocols/*/soa-tables/rdf/*_facts.trig")):
    ds.parse(f, format="trig")
for f in sorted(Path("collections").glob("*/protocols/*/doc-transcript/rdf/*_structure.trig")):
    ds.parse(f, format="trig")  # doc-transcript structure graphs, where published
ds.serialize("soa-tables-facts.nq", format="nquads")  # optional: all protocols as one N-Quads file (about 69 MB)
```

## License

Derived content is shared under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) (see [LICENSE-CONTENT](LICENSE-CONTENT)). Any code in this repo is under the [MIT License](LICENSE). Source protocol documents remain the property of their respective sponsors. Full protocols are not redistributed here; the SoA page excerpts are included for review.
