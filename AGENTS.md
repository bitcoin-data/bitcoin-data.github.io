# Instructions for agents

This repository generates [bitcoin-data.github.io](https://bitcoin-data.github.io/),
an index of public Bitcoin related datasets. The most common task is adding a
dataset. Follow the steps below; they are written so that a coding agent can
complete the task from a single request like "add the dataset at <url>".

## Repository layout

- `datasets/<slug>.toml`: one file per dataset. This is the only thing to
  create when adding a dataset.
- `categories.toml`: the allowed categories. Do not add a category without
  asking the maintainers; pick the closest existing one.
- `subpages.toml`: the topic subpages, each a page at `/topics/<id>/` listing
  datasets from any category that answer the same question. See
  [Topic subpages](#topic-subpages).
- `build.py`: validates all entries and generates the site. Python 3.11+,
  standard library only.
- `templates/`, `static/`: page template and stylesheet. Leave them alone when
  adding a dataset.

## Adding a dataset

### 1. Collect facts

Read the dataset's own sources before writing anything. Typically:

- The README of its repository or its website.
- The `LICENSE` file and any data-specific license file such as `LICENSE-DATA`.
  Do not infer a license from the README text alone if a license file exists.
- The data files themselves: format, one or two sample rows, which network
  (mainnet, testnet, signet), the earliest and latest data points.
- How the data is collected and how often it is updated: CI workflows, the
  commit history, scripts in the repository.
- A DOI if the dataset is archived on Zenodo or similar.

Only state facts you verified. If something is unknown, leave the optional
field out or say so in the description rather than guessing.

### 2. Pick a slug, a category, tags, formats and subpages

- Slug: lowercase kebab-case, usually the repository name, e.g. `stale-blocks`.
  It becomes the file name `datasets/<slug>.toml` and the URL `/datasets/<slug>/`.
- Category: one `id` from `categories.toml`.
- Tags: reuse existing tags whenever one fits. List them with:

  ```sh
  python3 build.py --tags
  ```

  Good tags describe the subject (`blocks`, `p2p`, `mining`) and the network
  (`mainnet`, `signet`). Use three to seven tags. Tags are lowercase
  kebab-case. The data format is not a tag; it goes in the `format` field.
- Format: one or more of `csv`, `json`, `jsonl`, `parquet`, `sqlite`, `text`,
  `binary`, describing the files a user downloads. Ask the maintainers before
  adding a format to `FORMATS` in `build.py`.
- Subpages: read every definition in `subpages.toml` and check the dataset
  against each one. Most datasets fit none; then leave the field out. See
  [Topic subpages](#topic-subpages) for the test to apply.

### 3. Write the entry

Copy an existing entry, for example `datasets/stale-blocks.toml`, and fill in
the fields:

| Field         | Required | Content |
| ------------- | -------- | ------- |
| `name`        | yes      | Display name, sentence case, e.g. `Stale blocks`. |
| `category`    | yes      | Category id from `categories.toml`. |
| `tags`        | no       | List of tags, see above. |
| `format`      | yes      | List of data formats, see above. |
| `subpages`    | no       | List of subpage ids from `subpages.toml` the dataset belongs on, see [Topic subpages](#topic-subpages). |
| `description` | yes      | Three short sentences, see below. |
| `links`       | yes      | One or more `[[links]]` tables. |
| `license`     | yes      | Free text. Name the data license and, if different, the code license, e.g. `CC0 1.0 (data), MIT (code)`. If there is no license, write `Not specified`. |
| `author`      | no       | The person, group or project publishing the dataset. |
| `doi`         | no       | Bare DOI, e.g. `10.5281/zenodo.22667157`. Prefer the concept DOI that resolves to the latest version. |
| `period_start` | no      | First time the records are about: `YYYY`, `YYYY-MM`, or `YYYY-MM-DD`. |
| `period_end`  | no       | Last time the records are about, in the same form. |
| `period_open` | no       | `true` when the publisher is still extending the series. Leave `period_end` out in that case. |

The description is exactly three short sentences, about 50 to 70 words in
total. Each answers one question:

1. **What is in it?** What one record represents and the file format.
2. **Where does it come from?** How the data is collected and by whom.
3. **What is it for, and what is the catch?** A typical use, then the main
   caveat a user should know.

Descriptions must be timeless. Do not include dates, time ranges, row or file
counts, sizes, version numbers, update frequencies, or status words such as
"currently", "since", "recently" or "stopped". These facts change and nobody
updates them. Describe what the dataset is, not its state today. Put dates in
`period_start`, `period_end`, and `period_open` instead, and leave those keys
out when the dataset's own sources do not state a range. Set `period_open`
only when a source shows the publisher is still adding records, and cite that
source in the pull request. Block heights alone are not dates. When a file
stores a raw block header and no time column, `nTime` is the uint32
little-endian at byte offset 68 of the 80-byte header: use the earliest as
the start and, for a closed series, the latest as the end, written as
`YYYY-MM-DD` UTC.

Write plainly for someone who knows Bitcoin but not this dataset. No marketing
language, no "comprehensive" or "powerful". The index page shows every
description in full, so keep it short.

Links use these types, in this order of preference: `repository`, `website`,
`download`, `documentation`, `paper`, `other`. Include the repository, the
website or dashboard if one exists, and a direct `download` link to the main
data file or directory. Give `download` and `documentation` links a `label`
that names the file or document. Use `https://` URLs and the repository's
default branch for raw file links.

### 4. Validate

```sh
python3 build.py --check
```

Fix every error it reports. The validator rejects unknown fields, unknown
categories and link types, tags that are not kebab-case, malformed DOIs and
entries without links. Optionally run `python3 build.py` and open
`site/datasets/<slug>/index.html` to see the result.

### 5. Commit and open a pull request

- Add only the new file under `datasets/`. Do not edit other entries, the
  build script or the templates as part of adding a dataset.
- Commit message: `Add <name> dataset`.
- In the pull request description, list the sources you used for each claim
  in the description and the license, so a reviewer can check them quickly.
  Mention anything you could not verify.
- If the entry sets `subpages`, name the file, table or column that makes it
  fit each one.

## Updating a dataset

Edit its file under `datasets/`, keep the three-sentence structure, run
`python3 build.py --check`, and open a pull request titled `Update <name> dataset`
that says what changed and why.

## Topic subpages

A subpage answers a question people keep asking, such as "which datasets have
transaction arrival times?", by listing every dataset that can answer it,
whatever its category. List the subpages and how many datasets each has with:

```sh
python3 build.py --subpages
```

A dataset belongs on a subpage when its files contain what the subpage's
`description` in `subpages.toml` asks for, and you have seen it in the data or
its documentation: the column, table or file that holds it. A related subject
is not enough. A mempool snapshot without a per-transaction time does not
belong on the arrival times page, and a transaction graph with anonymised
ids and no labels does not belong on the labels page. A dataset may be on
several subpages. When in doubt, leave it off and say so in the pull request;
a reviewer can add it.

Subpages differ from tags. A tag is a loose keyword anyone may add and its
page is generated without explanation. A subpage is curated: it has a written
definition, a fixed id, and a reviewer checks each dataset against it.

When adding a dataset, do not add a subpage in the same pull request. If the
new dataset and at least two existing ones would answer a question that no
subpage covers, suggest the subpage in the pull request description and let
the maintainers decide. To add a subpage in its own pull request:

- Add a `[[subpages]]` table to `subpages.toml` with a kebab-case `id`, a
  sentence-case `name`, and a `description` of one or two sentences that
  states what a dataset's files must contain to qualify. Like dataset
  descriptions, it is timeless and names no individual dataset.
- Go through every file in `datasets/`, not only the ones with a matching
  tag, and add the id to each entry that qualifies.
- In the pull request description, list the entries you considered and left
  off, with the reason.
