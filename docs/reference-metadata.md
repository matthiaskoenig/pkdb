# Literature reference metadata

A study's `reference.json` is a saved bibliographic snapshot. Create or enrich it from a PubMed ID, DOI, or manual citation using the Python client or the local curation interface. Retrieval uses HTTP APIs directly; no Biopython or provider SDK is required.

## Automatic repair during validation and upload

When a study's `reference` identifier is a PubMed ID, `pkdb prepare`, `pkdb validate`, `pkdb upload`, and validation or upload in the local curation app keep `reference.json` in step with it. If `reference.json` is missing, or its `sid` or `pmid` differs from the study's reference, the command retrieves the PubMed record and writes a fresh `reference.json` into the study folder before validating. The replaced snapshot described another publication, so none of its fields or curator corrections are kept; review the change with your version control. Each result reports the rewrite, for example `Created reference.json from PubMed 23628617`.

A matching `reference.json` is never changed. Offline commands use cached PubMed responses only and fail with an explanation when the record has not been retrieved before. Studies whose reference is not a PubMed ID need an explicitly resolved `reference.json`, as described below.

In study format 2, `study.json` names the publication with `reference.pmid` and/or `reference.doi`, `pkdb validate` reports a `reference.json` that does not match them as `reference_mismatch` instead of rewriting it, and `pkdb reference resolve <folder> --write` refreshes `reference.json` from these identifiers without changing `study.json`.

The reference of a study format 2 study is named after its publication: the reference `sid` is the normalized PubMed ID, else the DOI in lowercase, that `study.json` names, so an enriched snapshot cannot change it; a manual reference keeps the `sid` of its snapshot. In `study.json`, a PubMed ID is written as digits without leading zeros and a DOI starts with `10.`. Because the server matches publications by their normalized PubMed ID or DOI, an identifier that has no normalized form, such as a PubMed ID of more than 16 digits or a malformed DOI, is reported by `pkdb validate` and `pkdb upload` at its field in `study.json` or `reference.json`.

## Resolve a PubMed ID or DOI

The study directory must contain `study.json`, including its stable `reference` identifier. The resolver preserves that identifier and the reference name. It can create a missing `reference.json`.

```bash
# Review metadata and changed fields. This does not modify the study.
pkdb reference resolve /path/to/Study --pmid 6138080
pkdb reference resolve /path/to/Study --doi 10.1111/j.1365-2125.1983.tb02270.x

# Save the snapshot explicitly after review. The previous lookup is cached.
pkdb reference resolve /path/to/Study --pmid 6138080 --write

# Reuse cached data without any network requests.
pkdb reference resolve /path/to/Study --offline

# Retrieve current provider metadata and review the differences.
pkdb reference resolve /path/to/Study --refresh
```

PMIDs, PubMed URLs, DOIs, and doi.org URLs are accepted. With both identifiers, conflicting provider identities fail. DOI lookups also search PubMed and accept a PMID only when its returned DOI matches exactly. Unavailable optional PubMed enrichment produces a visible warning while retaining the DOI metadata. A citation search never automatically chooses a publication.

To provide minimal JSON input, use `--input input.json` with either:

```json
{"pmid": "6138080"}
```

or:

```json
{"doi": "10.1111/j.1365-2125.1983.tb02270.x"}
```

## Manual references and candidate search

A manual reference requires a title and at least one author or organization. Its publication date is optional. Unpublished or unindexed literature remains usable without an identifier. `pkdb new SUBSTANCE/NAME --title TITLE (--author NAME | --organization NAME) [--reference-key KEY] [--publication-date DATE]` creates such a study in one step: `study.json` names no publication, and the `sid` of `reference.json` is the reference key, which defaults to the name of the study. The server matches the study by that key instead of a PubMed ID or a DOI, so a report of a regulatory agency, such as a review of the PMDA, the FDA or the EMA, is curated like a paper.

```bash
pkdb reference resolve /path/to/Study \
  --title "Internal pharmacokinetic study report" \
  --organization "Research team" --publication-date 2020 --offline --write

# Find up to five candidates; inspect the returned title, authors, year, and DOI.
pkdb reference search "Heizmann midazolam bioavailability 1983"
# Select a candidate by passing its DOI to reference resolve.
```

Use `--author` repeatedly for author display names, or provide structured names in `--input`:

```json
{
  "title": "Internal pharmacokinetic study report",
  "authors": [{"first_name": "Ada", "last_name": "Smith"}],
  "publication_date": "2020-03"
}
```

Unknown dates stay null. `publication_date` preserves year, month, or day precision. `date` is populated only when a full date is available; no first-of-month or first-of-year dates are invented. PubMed indexing completion dates are not publication dates. Structured abstracts retain every section and nested text.

## Local curation

In the [local curation app](local-curation.md), the Reference card of the Metadata section shows whether `reference.json` matches the PMID and DOI of `study.json`. **Correct title, authors, journal...** opens the Reference dialog. For a study with a PMID or DOI, correct the title, the authors, the organizations, the journal or the publication date. **Fetch the metadata again** retrieves the metadata anew, and **Use the fetched metadata instead of saved corrections** drops the saved corrections. For a study without a PMID or DOI, **Search** finds candidates for a citation, and **Use DOI** puts the DOI of a candidate into the form of `study.json`; save `study.json` to fetch its reference. You can also enter a manual reference with a title and at least one author. **Preview** shows the metadata and the changed fields, and **Save reference** writes only the previewed version. Editing a field invalidates the preview.

The source files are checked again before saving. If another editor changed `study.json` or `reference.json`, preview again. Saving `reference.json` is a change of the study like any other, so On save follows. Offline mode restricts retrieval to cached responses and manual input.

## Corrections, storage, and refresh

The saved reference includes normalized bibliographic fields and `provenance`: original input, curator overrides, last resolved provider fields, provider identifiers, retrieval timestamps, and optional enrichment warnings. Personal authors retain ordered first/last names; corporate authors use `organization`. These fields survive upload, database storage, canonical export, and API reads.

Direct edits to the saved bibliographic fields are detected on the next resolution and preserved as overrides. Values supplied through CLI options or input JSON are also explicit overrides. Legacy references have no provider baseline, so their existing nonempty fields are preserved conservatively. Review those fields when adopting metadata retrieval, particularly old dates. Use `--reset-overrides` (or **Use the fetched metadata instead of saved corrections** in the local curation app) to preview provider values without retaining those legacy fields; add `--write` only after reviewing the result. Selecting a different identified publication clears overrides belonging to the previous publication while retaining the internal SID.

References remain owned by individual studies. This change does not merge reference records or change study access and replacement rules.

Provider responses are cached under the PK-DB cache directory's `references/` subdirectory. `--cache-dir`, `PKDB_CACHE_DIR`, and platform cache defaults control its location. Successful responses remain available until explicitly refreshed or removed; not-found responses expire after one hour. Temporary network failures do not replace successful cache entries. Requests use bounded retries, timeouts, and process-wide throttling; concurrent lookups share cached responses.

The cache is disposable. Saved references remain usable without it. Ordinary preparation, validation, upload, and server reads never fetch literature metadata or rewrite source files.

The backend migration `p003reference` adds publication-date precision, author organizations, and provenance without rewriting legacy references. Upgrade the backend alongside the client when uploading enriched references.

Provider documentation: [NCBI E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25497/), [DOI content negotiation](https://support.datacite.org/docs/what-is-the-best-way-to-make-a-content-negotiation-request-for-any-doi), and [Crossref REST API](https://www.crossref.org/documentation/retrieve-metadata/rest-api/).
