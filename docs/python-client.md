# Python client and API

[![PyPI](https://img.shields.io/pypi/v/pkdb.svg)](https://pypi.org/project/pkdb/) [![Python versions](https://img.shields.io/pypi/pyversions/pkdb.svg)](https://pypi.org/project/pkdb/)

The public `pkdb` package prepares, validates, uploads, and queries studies. Prepare study folders on your machine, then use your account at `beta.pk-db.com` for authenticated data access and curation. Preparation and offline validation do not need an account.

## Install

Install [pkdb from PyPI](https://pypi.org/project/pkdb/) with Python 3.14 or 3.15:

```bash
python -m pip install pkdb
```

In a uv project, use `uv add pkdb`. For just the command-line tools, use `uv tool install pkdb` and run `pkdb --help`. No source checkout is needed.

### Automatic updates

The client and the server share one release version. Before a command runs, `pkdb` checks PyPI at most every six hours, and immediately after it has seen a server running a newer release. When a newer release exists, `pkdb` upgrades itself with the installer that owns it (`uv tool upgrade pkdb`, `pipx upgrade pkdb`, or `pip`/`uv pip` in a virtual environment) and reruns the command with the new release. A failed or offline check continues with the installed release. Source checkouts, VCS installations, and interpreters outside a virtual environment are never modified; `pkdb` prints the manual update command instead.

Run `pkdb update` to update immediately or `pkdb update --check` to only report whether an update exists. Disable automatic updates with `--no-update` or `PKDB_NO_UPDATE=1`, for example in pinned continuous-integration environments.

### Environment variables

| Variable | Default for |
| --- | --- |
| `PKDB_ENDPOINT` | Server address (`--endpoint`, `Client(endpoint=...)`, curation connection settings) |
| `PKDB_API_KEY` | Personal API key for authenticated reads and uploads |
| `PKDB_USER` | Expected PK-DB username (`--user`, `Client(user=...)`); uploads and the curation app stop when the API key belongs to another account |
| `PKDB_AGENT` | Name of the AI agent (`--agent`) that writes review items or creates a study with `pkdb new`; an agent cannot approve a study |
| `GH_TOKEN`, `GITHUB_TOKEN` | GitHub token for `pkdb issues sync`, `pkdb new`, `pkdb move` and the curation app; `GH_TOKEN` wins |
| `PKDB_ISSUES_REPO` | GitHub repository of the study issues, default `matthiaskoenig/pkdb_data` |
| `PKDB_NO_UPDATE` | Set to `1` to disable automatic updates |

Explicit options and arguments always take precedence over the environment.

## Query studies and measurements

All user data access and curation examples use [beta.pk-db.com](https://beta.pk-db.com). Set it as the endpoint in your environment; the client reads `PKDB_ENDPOINT` when no endpoint is passed. Public browsing works without a key:

```bash
export PKDB_ENDPOINT=https://beta.pk-db.com
```

```python
from pkdb import Client

with Client() as client:
    page = client.studies.list(page=1, page_size=20)
    print(f"{page.count} studies across {page.pages} pages")
    for item in page.items:
        print(item.sid)

    if page.items:
        sid = page.items[0].sid
        measurements = client.query("measurements", study_sid=sid, page=1, page_size=20)
        for measurement in measurements.items:
            print(measurement.model_dump())
```

A study in study format 2 is identified by `<substance>/<name>`; `client.studies.get("caffeine/Harder1988")` reads it. The PKDB identifier of a released study works as well, `client.studies.get("PKDB00198")`, because the client follows the permanent redirect (308) of a read to the canonical route, at most five times and only within the origin of its endpoint. The returned study has the canonical `sid`, `metadata.release`, `metadata.issue` and `metadata.review`; list results (`client.studies.list()`) carry `pkdb_id`, `release_date`, `issue`, `review_status` and `open_review_items`. Writes and POST queries never follow redirects. See [study identifiers](api.md#study-identifiers-and-redirects).

Measurement, characteristic and intervention rows have no `value`: the value of one subject and of an `unspecified summary` is in `mean`, `cv` and `gcv` are fractions, and interventions have structured schedules. See [statistics in responses](api.md#statistics-in-responses) for the statistics of a row.

The client uses the v2 data API. `measurements` is the public name for measurement rows; `outputs` remains an accepted alias. `client.query()` also accepts `groups`, `individuals`, `interventions`, `references`, and `studies`. Results are paginated: use `page` and `page_size`, and inspect `count` and `pages`. The client preserves its `count` and `pages` convenience attributes while REST responses use `total`, `page`, and `page_size`. See the [REST API guide](api.md) and [executable HTTP examples](api-examples.md).

## Download data

Create a read key in [Account settings](https://beta.pk-db.com/account) and provide it in your environment as `PKDB_API_KEY`. The client reads it automatically:

```python
from pkdb import Client

with Client() as client:
    client.download("dataset.zip", studies__sid="STUDY_SID")
```

Replace `STUDY_SID` with an identifier from your search. Downloads require an active account even for public studies and include only accessible data. Review each study's licence before reuse. For expiry, rotation, and access permissions, see [Accounts and API keys](authentication.md).

## Literature references

Create and enrich `reference.json` from a PMID, DOI, or manual citation with `pkdb reference resolve`. When a study's reference is a PMID, `prepare`, `validate`, and `upload` create a missing `reference.json` or replace one that names another publication. The [reference metadata guide](reference-metadata.md) covers previews, candidate search, cached offline use, and preserved curator corrections.

## Prepare, validate, and upload a study folder

`pkdb` includes a [local curation app](local-curation.md) for study format 2 folders: forms for the metadata and the review items, a Data section with the sources and tables side by side, file watching, and validation or upload on save. Launch it with `pkdb curate /path/to/pkdb_data`; the illustrated guide covers setup and offline work.

Pass the existing study directory from `pkdb_data` directly. Keep its original `study.json`, `reference.json`, workbooks, tables, and attachments together. The directory name must match the study's name. The parser understands existing spreadsheet sheet names, second-row workbook headers, `col==...` expressions, and TSV sources; no intermediate conversion is needed. A folder whose `study.json` contains `"format": 2` is a [study format 2](study-format.md) folder; `prepare`, `validate`, and `upload` accept both formats, and for study format 2 the folder is located as `<substance>/<name>` (for example `studies/caffeine/Harder1988`).

```bash
pkdb prepare /path/to/pkdb_data/studies/ExampleStudy --output prepared.json
pkdb validate /path/to/pkdb_data/studies/ExampleStudy --offline
```

Both commands run on your machine, using one vocabulary snapshot (`--vocabulary FILE`, else `vocabulary.lock.json` at the root of the pkdb_data checkout that contains the study, else the cached vocabulary of `--endpoint`, else the snapshot bundled with `pkdb`; the same order holds for `tables`, `review status approved`, `release` and the curation app), and leave source files unchanged, with two exceptions that keep derived files current. A missing or mismatched PubMed `reference.json` is recreated in the study folder (see [automatic repair](reference-metadata.md#automatic-repair-during-validation-and-upload)). Hidden TSV tables are regenerated from the study workbook (see below). For study format 2 folders, neither command writes to the study folder. Store generated reports outside the study directory so they do not become source attachments. Errors identify the source file, sheet, row, and column where available. The command returns a nonzero exit code on failure. Interactive terminals show readable progress and diagnostics; redirected output defaults to JSON Lines for scripts and continuous integration.

For curation, your account needs upload permission and a key with `studies:write`. To upload, set `PKDB_API_KEY` in your environment using an API key from your profile. `PKDB_ENDPOINT` supplies the default API endpoint; `--endpoint` overrides it. Set `PKDB_USER` (or pass `--user`) to confirm the key's account before any study is sent.

```bash
export PKDB_ENDPOINT=https://beta.pk-db.com
pkdb upload /path/to/pkdb_data/studies/ExampleStudy
```

Upload automatically prepares and validates the folder (a study format 2 folder with a [workbook](workbooks.md) is synced and formatted first), checks compatibility with the processing engine used by the service and vocabulary, then sends the original source bundle. Uploading an existing study identifier replaces that study, subject to your study permissions. A study format 2 folder is uploaded to `PUT /api/v2/studies/{substance}/{name}`: the client sends the exact text of `study.json` and `reference.json` and every other file of the study, and the server reads them with the same loader, validator and reader, so it reports the issues that `pkdb validate` reports. A released study whose `study.json` has a `release.pkdb_id` takes over and renames the study stored under that PKDB identifier; a study format 2 folder without a `release.pkdb_id`, or whose PKDB identifier no stored study has, takes over the study format 1 study of the same publication and source if you may edit it. The upload result and `--format json` output name the former identifier in `renamed_from`, and reads by the former identifier redirect to the study. The service validates the bundle again and checks authorization. An offline validation result does not grant upload permission. A valid key with `studies:write` can upload either a public or a private study. The study's `access` field determines visibility: public data is visible to everyone; private data is visible only to its assigned curators and the administrator. An authorized uploader can also change visibility when replacing a study. The uploader receives a curator assignment on creation; source contributor attribution alone does not grant access. Writes are not retried automatically.

The public commands also accept a parent directory containing multiple study folders; folders below a hidden folder, such as `.git` or the build folder that an interrupted `pkdb new` leaves, are skipped, as in the curation app. PK-DB keeps one study per study identifier and per publication and source (a manual curation or an automatic one), so `pkdb upload` uploads none of the studies of a batch that share one: each of them fails with `identity_conflict`, such as `Multiple studies claim reference 32441889 with the source key pkdb.manual: creatinine/Chow1985, creatinine/Lundholm1963`, and the other studies are uploaded. In JSON mode they emit one record per attempted study. `--output` requires a single study folder.

## Progress and upload reports

```bash
pkdb upload /path/to/pkdb_data/studies/apixaban --report upload-report.json
pkdb validate /path/to/pkdb_data/studies/apixaban --format human --verbose
pkdb upload /path/to/pkdb_data/studies/apixaban --format json > upload-results.jsonl
```

Each study is identified by its path relative to the input batch folder, for example `apixaban/Frost2013` when uploading the `studies` directory. Single-study uploads show the study folder name. Confirmed uploads include a compact server-reported object summary, such as `groups=3, individuals=0, interventions=2, measurements=48, timecourses=4, attachments=2`. JSON output and batch reports also include `relative_path` alongside the existing path and name fields.

The terminal shows source reading, parsing, validation, server compatibility checks, bytes transferred, and waiting for server validation/save. Transferring all bytes does not mean a study has been saved: success appears only after the server confirms creation or replacement. A synchronous server response cannot expose a reliable processing percentage, so this stage shows elapsed time. `--format human` also works without a terminal using stable text lines; `--format json` emits machine-readable JSON without animation. `NO_COLOR` disables color.

Errors show the source file, worksheet, physical row/cell where known, offending value, expected rule, and correction guidance. Repeated errors are grouped for readability. By default the terminal shows five issue groups; `--verbose` shows all returned groups. Candidate vocabulary terms are suggestions to review against the publication, not automatic scientific corrections. A report marked incomplete or truncated does not enumerate every possible issue: fix the reported problems and validate again. A study format 2 table names the line, the header being line 0, the column and the workbook cell, such as `outputs_Fig6.tsv → line 96 → error_bar → workbook cell Y97`.

`--report` writes a batch JSON report after each study, including confirmed outcomes, all returned diagnostics, request IDs, rule versions, and summary counts. Choose a path outside the input study folders. An existing report requires `--overwrite-report`; `--output` and `--report` must use different paths. Reports may contain source values, so handle them as study data.

Study-specific validation failures and HTTP 403 permission rejections allow the batch to continue; rejected studies remain failed in the report and the command exits with status 1. `--fail-fast` stops at the first failure, including a 403. Authentication failures (401), rate limits (429), server errors (5xx), and compatibility failures stop the batch. Rate limits are reported separately from permission errors, with the server’s `Retry-After` value when available; the tool does not automatically retry writes. A lost upload response is marked **unknown** and also stops the batch: inspect the server before retrying, because it may have committed the study. Ctrl-C preserves completed outcomes in the batch report and marks an interrupted in-flight write as unknown.

Exit codes are 0 for all studies successful, 1 for a failure or unknown outcome (including report-writing failure), 2 for invalid command syntax, and 130 for interruption. Warnings alone do not fail the command. The summary distinguishes created, replaced, validated, failed, unknown, and unattempted studies.

Permission feedback includes a stable `code`, explanatory message, and correction guidance. Upload codes distinguish `missing_scope`, `upload_role_required`, `study_write_forbidden`, `licence_change_forbidden`, and `creator_change_forbidden`. The current server exempts authenticated uploads from request quotas. Its rate-limit responses use HTTP 429 (`rate_limit`); temporary capacity failures use 503. Older deployments or external proxies may behave differently. JSON results and batch reports preserve `status_code`, `code`, `retry_after`, and `request_id` when available so clients can display or diagnose the rejection.

## TSV tables from the study workbook

For a study format 1 folder, `pkdb prepare`, `validate`, and `upload` first write each non-empty `Tab…` or `Fig…` sheet of `<Study>/<Study>.xlsx` to a hidden `.<Study>_<Sheet>.tsv` file next to it, as the previous upload scripts did. The first row of a sheet is its description and is skipped, lines starting with `#` are comments, unnamed columns and empty rows are dropped, and missing values are written as `NA`. Files are only written when their content changes, and each result reports the created, updated, and removed files.

A hidden TSV whose sheet was deleted or emptied is removed, unless `study.json` still uses that sheet or file name; then it is kept as the last copy of the table and validation reports the missing sheet. Validation always reads the workbook itself; the TSV files are a reviewable text copy for version control. Folders without a workbook are not changed.

## Pin a vocabulary snapshot

A vocabulary snapshot contains the measurement rules, substances, and allowed terms needed for scientific validation. Synchronization is an explicit network operation:

```bash
pkdb vocabulary sync --endpoint "$PKDB_ENDPOINT" --output vocabulary.lock.json
pkdb validate /path/to/pkdb_data/studies/ExampleStudy --offline --vocabulary vocabulary.lock.json
pkdb upload /path/to/pkdb_data/studies/ExampleStudy --endpoint "$PKDB_ENDPOINT" --vocabulary vocabulary.lock.json
```

Keep the lock file with your project, outside the study folder. Snapshots include a content hash checked on loading. The client also caches snapshots by endpoint. Set `PKDB_CACHE_DIR` or pass `--cache-dir` to choose the cache location. Passing `--endpoint` to local commands selects an existing cached snapshot without network access; `--vocabulary` pins an explicit snapshot. Preparation records the vocabulary hash, processing version, and source-file hashes, allowing you to identify the inputs used. A prepared result becomes unusable for upload when its source files change: prepare the folder again after editing it.

If the API rejects a vocabulary or processing version mismatch, explicitly synchronize the vocabulary or install the matching client release, then prepare and validate again. Processing version 9 introduced study format 2; clients of version 8 or older are refused by a version 9 server, and every study stored by an older server must be uploaded again. Local validation never silently downloads new rules.

## Prepare and upload from Python

```python
from pkdb import Client, Vocabulary, prepare

vocabulary = Vocabulary.load("vocabulary.lock.json")
prepared = prepare("/path/to/pkdb_data/studies/ExampleStudy", vocabulary=vocabulary)

study = prepared.study       # CanonicalStudy Pydantic model
report = prepared.report     # source-aware validation report
print(study.sid, report.valid)  # study.sid is <substance>/<name> for study format 2

# Client reads PKDB_ENDPOINT and PKDB_API_KEY when they are not passed.
with Client() as client:
    result = client.upload(prepared)
    page = client.studies.list()
    downloaded_study = client.studies.get(study.sid)
    # Dataset downloads require authentication.
    client.download("dataset.zip", studies__sid=study.sid)
```

Catch `pkdb.schemas.validation.StudyValidationError` to inspect `error.report` for local validation failures. The API checks account permissions and study ownership again during upload. `client.curators()` lists the administrators, curators and reviewers of the server with their GitHub logins; it needs an API key.

Use the client version compatible with the API deployment. If compatibility checks reject a request, follow the reported instructions before retrying.

## Inspect a rejected upload

An HTTP 422 response means the API rejected the study bundle. The CLI presents the validation code, message, and source diagnostics; JSON output and `--report` retain the returned structured details. In Python, catch `pkdb.errors.ClientError` and inspect its `report`, `request_id`, `stage`, and `persistence` attributes. When supported by the server, `envelope` retains the full versioned API response.

- `unknown_user`: an attribution identity in the study is absent from the destination. Ask its administrator to provision the identity; changing attribution is not a substitute for preserving the original contributors.

Offline validation cannot check destination account records or study-editing permissions. If an older client prints only the HTTP status, update the client to a release containing detailed validation reporting or use the [source checkout](development.md#install-the-python-package-from-source).

## External data imports

Use `pkdb import osp --creator USER --output NEW_DIRECTORY` to convert the pinned OSP observed-data release into source-qualified study folders. See the [OSP import guide](osp-import.md) for provenance, scientific mappings, offline conversion, and server loading.

`pkdb import frdb`, `pkdb import cvtdb`, and `pkdb import warfarin` use the same creator/output options. Install `pkdb[imports]` for the R-format sources. See [public dataset imports](public-dataset-imports.md) for exact coverage, source terms, row-level provenance and weekly checks.

## Study format 2 folders

Study folders whose `study.json` contains `"format": 2` keep their data in fixed tab-separated tables; see [Study format](study-format.md). `pkdb format FOLDER` writes every file of such folders in canonical form, and `pkdb format FOLDER --check` only reports the files that would change. `pkdb validate FOLDER` checks layout, format, rows, relationships between tables and vocabulary terms, then reads the folder into the canonical study and runs the postprocessing of the server (derived statistics, unit normalization, datasets and pharmacokinetics), and reports every issue with file, row and column. `pkdb schema export --output DIR` writes JSON Schema files for `study.json`, `review.json` and every table, and `pkdb schema docs --output FILE` writes the column reference. `pkdb prepare FOLDER` writes the prepared canonical study of such a folder, and `pkdb upload FOLDER` uploads it as described above; `pkdb upload` also accepts a parent folder with study format 2 folders, and a batch refuses two folders with the same `<substance>/<name>`, or with the same publication (the PubMed ID or normalized DOI of `study.json`) and the same source key of the provenance (`pkdb.manual` for a study without provenance), since PK-DB stores one study per publication and source; a manual and an automatic curation of one paper upload together. Study folders cannot be named `publication` or `validate`, because PK-DB uses these names in study URLs, nor `outputs`, `timecourses` or `scatters`, because a file such as `outputs_Tab2.tsv` would be both a table and a raw table of the study.

`pkdb tables open STUDY` creates and opens a workbook `<name>.xlsx` of the tables of a study format 2 folder, `pkdb tables sync FOLDER` keeps the workbook and the tables in step with a three-way merge (`--keep workbook|tables` resolves conflicts, `--check` only reports, `--format json` prints one JSON line per study), and `pkdb tables add STUDY outputs_Tab3` adds the empty sheet of a new table. Git ignores the workbook and only the tables are committed; see [Edit tables in a workbook](workbooks.md). `pkdb upload` syncs a study format 2 folder that has a workbook, then formats it, before preparing it, and stops without uploading on conflicts or sync errors. `pkdb validate` and `pkdb prepare` never write to the study folder; they report workbook changes that are not in the tables yet and name `pkdb tables sync`.

In study format 2, `mean` is the arithmetic mean, the value of one subject, or the central value of an `unspecified summary`; `cv` and `gcv` are entered in percent and are fractions in the prepared study and the API; geometric summaries have their own columns (`gmean`, `gsd`, `gcv`); and a digitized `error_bar` with `error_type` completes `sd`, `se` or `gsd`. Interventions give `time` as a number, or as a `;`-separated list for an irregular schedule (`0;12;40`); a regular schedule uses `interval` and `doses` instead. The prepared study derives the missing statistics, reports contradicting ones as the warning `inconsistent_statistics` at the cell of the statistic that disagrees with the most others, and uses processing version 9. Study format 1 sources keep working: their `value` is read as `mean`, and schedule strings `0|12|40` and `S<start>T<interval>R<n>` (`R` counts administrations) become a time list or `time`, `interval` and `doses`; any other schedule text is `invalid_schedule`.

The curation commands read and edit a study folder with checked, atomic writes; `--format json` prints one JSON object for agents (it is the default when the output is not a terminal), including the `revision` of the file. A write with `--revision` is refused when the file changed since that revision.

| Command | Purpose |
| --- | --- |
| `pkdb study show FOLDER` | Print `study.json` with its revision |
| `pkdb study patch FOLDER --json TEXT` or `--file FILE` | Apply a JSON merge patch to `study.json`; a changed PubMed ID or DOI refreshes `reference.json` (`--offline`, `--cache-dir`) |
| `pkdb study reference FOLDER --pmid ID` or `--doi DOI` | Set the PubMed ID or DOI and refresh `reference.json`, also when the identifiers are unchanged (`--offline`, `--cache-dir`) |
| `pkdb review show FOLDER` | Print the review items with the revision and the number of rows each target matches (`--state open\|resolved\|dismissed`) |
| `pkdb review add FOLDER --kind question\|uncertainty\|issue --text TEXT` | Add an item, optionally for `--file`, `--rows COL=VALUE ...`, `--column`, `--key` or a warning `--acknowledges CODE` |
| `pkdb review reply FOLDER ID --text TEXT` | Add a reply to the thread of an item |
| `pkdb review resolve FOLDER ID` | Resolve an open item |
| `pkdb review dismiss FOLDER ID` | Dismiss an open or resolved item; a dismissed item no longer acknowledges a warning |
| `pkdb review reopen FOLDER ID` | Reopen a resolved or dismissed item |
| `pkdb review assign FOLDER USER` | Name a reviewer in `review.json` without changing the status; `pkdb issues sync` assigns the reviewers, like the curators, to the issue of the study. |
| `pkdb review status FOLDER draft\|in_review\|approved` | Set the review status; `approved` records `approved_by` and `approved`, and needs zero open items and zero validation errors |
| `pkdb review acknowledge FOLDER CODE --file FILE --text TEXT` | Acknowledge one validation warning with a resolved item, told apart by `--line` (the header of a table is line 0), `--column` and `--key`; a warning of a whole file, such as `unknown_dataset` of a `.wpd.json` file, has the dataset name as its key |
| `pkdb digitize import FOLDER SOURCE FILE` | Write `<study>_<source>.wpd.json` from a WebPlotDigitizer 4 `.json` or `.tar` project, after checking it against the figure image |
| `pkdb plot FOLDER` | Render the figure image with its digitized points and mapped rows, and the series and a key of the marks below it, to `<out>/<study>_<source>.plot.svg` (`--source`, `--out` outside the study folder); by default every figure with a digitization, timecourses, scatters or outputs over time (see [Local curation app](local-curation.md)), and lists the series without dataset |
| `pkdb tables add FOLDER --raw Tab2` | Add the empty sheet of the raw table of a paper table |
| `pkdb issues sync [--adopt] [--dry-run]` | Align the GitHub issue of every study: title, labels, assignees, open or closed |
| `pkdb new SUBSTANCE/NAME (--pmid N\|--doi D\|--title T (--author A\|--organization O) [--reference-key KEY] [--publication-date DATE]) --licence open\|closed --access public\|private [--no-issue]` | Create a study folder with `study.json`, `reference.json`, `subjects.tsv` and `review.json`, and its GitHub issue |
| `pkdb move OLD NEW` | Rename or move a study with its files, review targets and GitHub issue |
| `pkdb release STUDY... [--date D] [--access public\|private]` | Give approved studies the next PKDB identifiers, and optionally set their access |
| `pkdb registry [--check]` | List released studies by PKDB identifier; `--check` fails on a shared identifier or issue number, a `study.json` that cannot be read, and a `studies/study_identifiers.json` that gives an identifier to another location or cannot be read |
| `pkdb check [PATH...] [--staged \| --changed BASE]` | Check the format 2 studies of a pkdb_data checkout: canonical form, offline validation, tracked workbooks, shared identifiers and issue numbers |

Writes of `pkdb study` and `pkdb review` need a PK-DB user, given with `--user` or `PKDB_USER`. When `PKDB_API_KEY` and an endpoint (`PKDB_ENDPOINT`, or `--endpoint` of `pkdb review status` and `acknowledge`) are set, a write first asks the server for the account of the key: the write is refused with the error `user_mismatch` when the key belongs to another account, an unreachable server leaves the configured user in charge, and `--offline` skips the check. Without a configured user, the account of a confirmed key writes. The curation app resolves the author in the same way. Review writes name the AI agent with `--agent` or `PKDB_AGENT`. Agents may add, reply, resolve and dismiss items, but approving a study is refused for agents and needs a person. Approving an approved study changes nothing. While a study is approved, adding an open item or reopening an item is refused; set the status to `in_review` first. See [Study format](study-format.md) for the raw extraction files (`<study>_<source>.tsv`, `.wpd.json`) and the review file.

`pkdb new SUBSTANCE/NAME (--pmid N | --doi D) --licence open|closed --access public|private` creates the draft study `studies/SUBSTANCE/NAME` of the checkout that contains the current folder, or of `--root`: `study.json`, `reference.json` resolved from the PubMed ID or DOI (`--offline`, `--cache-dir`), `subjects.tsv` with the group `all` and `review.json` with the status `draft`. A report that was never published, such as an assessment report of a regulatory agency, has no PubMed ID and no DOI: `--title TITLE` with `--author NAME` or `--organization NAME`, both repeatable, and the optional `--publication-date YYYY[-MM[-DD]]` write `study.json` without a `reference` and `reference.json` as a manual reference whose `sid` is the reference key of `--reference-key KEY`, which defaults to the name of the study; PK-DB then matches the study by that key (see [Literature reference metadata](reference-metadata.md)). These options are refused beside `--pmid` or `--doi`, and a report without a title or without an author or organization is refused as well. Substance and name use letters, digits, `_` and `-` and start with a letter or a digit; the name has at most 24 characters, so that the workbook sheets `NAME_Tab..` fit the 31 characters of Excel, and is not a reserved name in any case: `publication`, `validate`, `outputs`, `timecourses` and `scatters`, which PK-DB and the tables use, and `study`, `reference`, `review`, `subjects`, `interventions` and `characteristica`, the names of the fixed files of a study. An existing study is refused, also one whose name differs only in case. Licence and access have no default, so that no study is published by accident. `--access public` is refused, because a public study needs a release: a new study is private, and `pkdb release --access public` publishes it with its release. The user of `--user` or `PKDB_USER` becomes the `creator`; curators come later. When `papers/SUBSTANCE/NAME/` exists, the PDF `NAME.pdf` and the images `NAME_SOURCE.png`, with a source such as `Tab1`, `Fig2A` or `Text`, move into the study; other files stay there and are listed in the output, and an emptied paper folder is removed. A file whose name differs only in case, such as `NAME.PDF`, stays and is named with the expected name; rename it and run the command again to take it. The output names a substance folder that the command created, and the title, first author and year of the resolved paper, so that a mistyped PubMed ID or substance shows at once. The study is written in a hidden folder `studies/SUBSTANCE/.NAME.new` and then moved into place, so a refused or failed command changes nothing; a hidden folder left by a killed run is removed by the next run, which says so, when it holds nothing but the unfinished study folder, the study does not exist and nothing in the folder changed for 10 minutes (a build takes seconds); any other hidden folder is refused and kept, because another `pkdb new` of the study may be running. The trade-off is that after a kill the next run has to wait 10 minutes or you remove the folder by hand. When a moved file cannot be removed from `papers/` after the study is complete, the command warns, names the file and still succeeds. With `--agent` or `PKDB_AGENT`, the study records an automatic curation with the agent as method, `--agent-version` and `--run-id` (both required), and as assets the PDF and every `--asset FILE`, each with its file name and SHA-256; an agent needs at least one of them. An automatic curation has the source key `pkdb.ai`, so PK-DB stores it as its own study beside a manual curation of the same paper. The command also creates the GitHub issue titled `SUBSTANCE/NAME` with the labels `SUBSTANCE` and `curate`, or adopts an existing issue with exactly that title (an open one before a closed one, then the lowest number), and records its number as `issue` in `study.json`; it needs `GH_TOKEN` or `GITHUB_TOKEN` and the repository of `PKDB_ISSUES_REPO`. `--no-issue` leaves the issue to `pkdb issues sync --adopt`. When GitHub fails after the folder was written, the command shows the created study, exits with 1 and asks you to run `pkdb issues sync --adopt`; the study is kept without an issue. Ctrl+C during the issue step keeps the study in the same way and exits with 130. In human output, waits for a rate limit of GitHub are announced on stderr. The command exits with 1 when it refuses to create the study and with 2 for usage errors.

`pkdb move OLD NEW` renames or moves the study `studies/OLD` of the checkout that contains the current folder, or of `--root`, to `studies/NEW`; both are `SUBSTANCE/NAME`. OLD must have the exact case of its folders, since the files are named after the exact study name. NEW follows the name rules of `pkdb new`. An existing study is refused, also one whose name differs only in case, so two folders are never merged; to change only the case of a name, move the study to a temporary name first and then to the new name. Every file named after the study, `NAME.EXTENSION` or `NAME_ANYTHING`, gets the new name: the PDF `NAME.pdf`, the images `NAME_SOURCE.png`, the raw tables `NAME_TabX.tsv`, the digitizations `NAME_SOURCE.wpd.json` and other attachments such as `NAME_Supp.pdf`, but not the workbook `NAME.xlsx` in any case, `study.json`, `reference.json`, `review.json` or a table. Review items that target one of these files, also acknowledgements, and provenance assets in `study.json`, such as the PDF an agent read, name the new file, a `name` in `reference.json` that equals the old name becomes the new name (another name, such as `Jönsson2015` or the name of a publication with several studies, stays), and `pkdb format` writes the new name into the `study` column of the tables. While `studies/study_identifiers.json` exists, its entry for the PKDB identifier of a released study gets the new location when it names the old one, so that `pkdb registry --check` stays clean; the file keeps its order and layout. Every check runs before the first change: the command refuses a study with errors that `pkdb format` reports, a new file name that another file of the study already has, also ignoring case, a file named like the workbook of the new name or its sync state, a raw table whose sheet name would get longer than the 31 characters of Excel, and the move of a released study while `studies/study_identifiers.json` cannot be read. A [workbook](workbooks.md) is named after the study, so the move removes it; `pkdb tables open` creates it again. The workbook must therefore be closed, hold no edits that are not in the tables (run `pkdb tables sync` first) and have no scratch sheets, which only a regeneration keeps; otherwise the move is refused. A workbook that is opened or saved while the command runs stays, and the command says so and exits with 1. The vocabulary options are those of `pkdb tables sync`. When a rename or one of these writes fails, the command undoes the others and nothing changes; in the rare case that undoing fails too, it names what to finish by hand. When formatting fails after the renames, the study stays at its new place, and the command names the errors and exits with 1. An emptied substance folder is removed. With `GH_TOKEN` or `GITHUB_TOKEN`, the command then gives the GitHub issue of `issue` in `study.json` the title `SUBSTANCE/NAME`; without a token, or when GitHub fails, it warns, exits with 0, and `pkdb issues sync` renames the issue later. Ctrl+C during the rename keeps the move, warns in the same way and exits with 130. PK-DB stores the study under its old identifier until the next upload, which keeps the stored study through its issue number, or a released study through its PKDB identifier, and renames it; the old identifier then answers `404` (see [curate data](api.md#curate-data)). A study with neither an issue nor a release cannot be followed: the command warns, because when PK-DB stores the study under its old location, uploading it under the new one is refused as a second study of the same publication and source. Then move it back, give it an issue with `pkdb issues sync --adopt`, upload it, and move it again. Commit the move on a topic branch. The command exits with 1 when it refuses the move and with 2 for usage errors.

`pkdb release STUDY... [--date YYYY-MM-DD] [--access public|private]` gives study format 2 studies the next PKDB identifiers in the `release` block of their `study.json`, with the date of `--date` (default: today in UTC). `--access` sets the access of every named study in the same write of `study.json` as its release block, so `--access public` publishes the studies with their release. Without `--access` every study keeps its access, and the output names each released study that stays private; publish such a study later by setting `access` to `public` with `pkdb study patch`. Every STUDY is the path of a study folder or `SUBSTANCE/NAME` of the checkout that contains the current folder, or of `--root`; an argument that is the path of another study than the `SUBSTANCE/NAME` of the checkout is refused. All studies belong to one checkout, and each must be approved, have no open review items and no validation errors, and not be released yet; the validation uses the vocabulary options of `pkdb validate`. The studies are numbered in the order of the arguments, starting after the largest identifier of the checkout, also one of `studies/study_identifiers.json` while that file exists. When one study is refused, the command lists the reasons per study and writes nothing. A study.json that changes while the command runs stops it with an error that names the study; studies written before it keep their identifiers, and the access of `--access`, which the error names. When a `study.json` of the checkout or `studies/study_identifiers.json` cannot be read, the largest identifier is unknown and no study is released. The command exits with 1 when it refuses or stops and with 2 for usage errors. Commit the result on a topic branch and release through a pull request.

## Check a pkdb_data checkout

`pkdb check [PATH...] [--staged | --changed BASE]` runs the checks of pre-commit and CI on the format 2 studies of a [pkdb_data](https://github.com/matthiaskoenig/pkdb_data) checkout. It never writes a file and never contacts the server. For each study it reports the problems of `pkdb format --check` (a file that is not in canonical form is `not_canonical`) and of `pkdb validate --offline`, each with file and row. It also reports tracked workbooks (`studies/**/*.xlsx` and their `.pkdb-base` state files are generated and must not be committed), and identifiers and issue numbers that two studies share, unreadable `study.json` files and a conflicting `studies/study_identifiers.json`, the problems of `pkdb registry --check`. Format 1 studies are skipped and counted.

Without a selection the command checks every study below the checkout. `PATH` names study folders or folders above them. `--staged` checks the studies of the files that are staged in git, which is the selection of a pre-commit hook; problems of files that git does not track are left out, because the commit does not contain them, and a dropped error adds the warning `untracked_errors`. `--changed BASE` checks the studies changed since the merge base of `HEAD` and the commit `BASE`, which is the selection of CI, for example `pkdb check --changed origin/develop`; a study that the change deleted is listed under `deleted` and not checked. `PATH`, `--staged` and `--changed` exclude each other. A `PATH` that does not exist, a studies folder that cannot be listed and a base that is not a commit are usage errors. A study whose check fails unexpectedly is reported as an `unreadable_study` error naming the exception, and the other studies are still checked; with `--staged`, a file that git does not track, also one whose name is not valid UTF-8, never fails the check. When the checkout lies inside another git work tree, the identifier and issue checks count every study, because that work tree does not track them. A base must be a commit of the repository, and a shallow clone that lacks the merge base is a usage error, so let CI fetch the history. Both modes need git 2.24 or newer.

The vocabulary is `--vocabulary FILE`, else `vocabulary.lock.json` at the root of the checkout, else the snapshot bundled with `pkdb`. It never uses the endpoint cache, so the hook gives the answer of CI. `--root` names a folder inside the checkout; by default it is found by searching upward from the first `PATH` or the current folder.

A human line shows the study, the file and line, the code and the message, for example `caffeine/A subjects.tsv:2 not_canonical: ...`, and the last line counts the studies and problems. `--format json` prints the report with `checked`, `format_1`, `deleted` and `problems`. The command exits with 0 when no problem is an error (warnings do not fail it), with 1 when a problem is an error, and with 2 for usage errors: no checkout, several selection modes, an unknown base, a path that does not exist or is no study folder, a studies folder that cannot be listed, an unreadable vocabulary or a failing git; with `--format json` a usage error is the JSON object `{"ok": false, "error": "..."}` on stderr instead of a line, as in the other commands, and stdout stays empty.

## GitHub issues of studies

`pkdb issues sync` keeps one GitHub issue per study format 2 study, in the repository of `--repository OWNER/NAME` (default `PKDB_ISSUES_REPO`, else `matthiaskoenig/pkdb_data`). For the study of each `issue` in `study.json` it aligns the title (`<substance>/<name>`), the substance labels and one workflow label (`curate` for a draft, `check` for a study in review, `approved` for an approved study), the curators and reviewers as assignees, and the state: the issue is closed as completed once the study is released and approved, and open otherwise. An issue closed without a reason counts as closed as completed; one closed with another reason, such as not planned, is reopened together with the other changes and then closed as completed, since GitHub changes the reason only together with the state. When that close fails, the sync closes the issue again with its former reason, reads the issue back and names its state in the error of the study, such as `#12 is closed as not planned`; when the issue cannot be read, or the run stops or is interrupted between the reopen and the close, the error says that the issue may be left open, and the next sync closes it. If GitHub keeps refusing only the close as completed, every sync reopens the issue, fails to close it and closes it again with its former reason, and reports the error each time. The substance labels are the substance of the study folder and, after it in alphabetical order, every other substance folder of the repository that the study names in the `substance` column of `interventions.tsv`, `outputs_*.tsv` or `timecourses_*.tsv`, or in `x_substance` or `y_substance` of `scatters_*.tsv`, ignoring case and spelled as the folder: a study of talinolol whose subjects also got midazolam is found under the label `midazolam` too. Substances without a folder, such as metabolites, and the baseline values of `characteristica.tsv` give no label, and a substance label that the study no longer names is removed. A new issue of `--adopt` gets the same labels. Other labels stay as they are, and issues without a study are left alone. Studies that name one issue together, also with a study whose `study.json` or `review.json` cannot be read, are errors, and their issue is not changed. When GitHub answers a change without the labels or assignees it was sent, which it does silently for a token without write access, the study gets one error, also when the sync writes the issue again.

GitHub logins come from the PK-DB roster `GET /api/v2/curators`, which lists the logins also of users who hide them on their profile. The command therefore needs `PKDB_ENDPOINT` and `PKDB_API_KEY` next to `GH_TOKEN` or `GITHUB_TOKEN`, and refuses an empty roster, since a wrong server would unassign every issue. `--dry-run`, which shows the plan and changes nothing, works without a GitHub token only for a public repository; `matthiaskoenig/pkdb_data` is private and needs the token also for a dry run. Users without a GitHub login, users GitHub cannot assign, and assignees beyond the 10 that GitHub allows are warnings: the sync assigns the others.

`pkdb issues sync --adopt --user USER` also gives each study without `issue` an issue, and is the only mode that writes `study.json` and `review.json`. It matches an issue by its exact title, or the title with the prefix `Curate `, `Check ` or `Check and curate `, and keeps one; closes further open matching issues, with or without a prefix, as not planned with the comment "Duplicate of #N", which a rerun after a failed close does not repeat, and leaves closed ones alone; moves a draft study whose issue has the `check` label to `in_review`; and creates a new issue when none matches. A dry run shows the title, labels and assignees of each new issue, and a real run the labels and assignees that GitHub applied. An issue whose title differs only in case or spaces is not adopted but named in a warning: a dry run, or a run that leaves the study without an issue, asks you to rename it, so that the next run adopts it; a run that creates a new issue for the study, also when the adoption fails afterwards, names both issues, so that you can close the similar one if it is a duplicate. An issue named in the `study.json` of a study that cannot be read is never adopted. The user must be in the roster.

`--root PATH` names a folder inside the repository with the `studies` folder; by default the command searches upward from the current folder. `--agent AGENT` (default `PKDB_AGENT`) names the AI agent that makes an adoption, next to `--user`.

A dry run prints the planned adoptions and changes. A real run prints each adoption and each changed issue to the error stream as soon as it is done, and announces every wait of more than five seconds for a GitHub rate limit; at the end both print the warnings, the errors and a summary. A run stops when GitHub refuses the token or a permission, when the rate limit outlasts the waits, when GitHub cannot be reached, and when you press Ctrl-C; it then reports what it did until then, and a rerun finishes the work. A read or an edit of an issue whose connection drops is sent again after 2, 8 and 30 seconds, because it sets a state; a new issue or comment is never sent twice, so a dropped connection there stops the run. `--format json` prints nothing until the end and then the full result, with `stopped` naming why a run stopped.

The exit code is 0 when the sync succeeded, 1 when GitHub, the PK-DB server or a study reported an error or the run stopped or failed, 2 for missing settings or a wrong option, and 130 when you interrupt the command with Ctrl-C.
