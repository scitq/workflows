# scitq workflows

Public, ready-to-run [scitq](https://github.com/scitq/scitq) workflow
templates that depend only on the bundled module library shipped with
the engine. Drop-in templates for QC, host removal, assembly,
taxonomic / functional profiling, and reference-free comparison.

## Requirements

- **scitq ≥ 0.7.8 for the full set.** The hard floor is set by
  `templates/metaphlan.yaml`, which imports `metagenomics/metaphlan@1.1.0`
  and depends on the new `metagenomics/metaphlan_catalog@1.0.0` companion
  module — both first bundled with scitq in 0.7.8.
- **scitq ≥ 0.7.7 for everything except `metaphlan`.** The other six
  templates (`preprocess`, `fastp_qc`, `megahit`, `simka`, `meteor2`,
  `eskrim`) only use modules already bundled in 0.7.7 and rely on the
  0.7.7 `yaml_runner` fix that lets `grouped: true` consume the
  iterator's outputs directly (`inputs: <itervar>.<group>`).
- **Older than 0.7.7:** you can still run any template here by manually
  uploading the missing modules to your server with `scitq module upload`
  before uploading the templates — but at that point upgrading is the
  cleaner path.

The bundled module library lives at
[`python/src/scitq2_modules/yaml/`](https://github.com/scitq/scitq/tree/main/python/src/scitq2_modules/yaml)
in the main scitq repo — every `import:` line in this repo references a
module from that tree.

## Layout

```
templates/   → workflow YAML templates, ready to upload
modules/     → (empty for now) extra modules a template might need
               that aren't yet bundled with scitq itself
```

## Usage

Upload any template via the CLI, then run it with a `--param` set for
the target. Each template file documents the supported parameters via
its embedded `params:` schema; `scitq template detail --name <name>`
shows the same schema rendered for the operator.

```sh
# Upload
scitq template upload --path templates/megahit.yaml

# Inspect parameters
scitq template detail --name megahit

# Run
scitq template run --name megahit --param \
  'input_uri=s3://my-bucket/raw/proj1,output_uri=s3://my-bucket/results/megahit/,location=azure.primary:swedencentral'
```

## Available templates

| template | summary |
|---|---|
| `preprocess` | fastp + bowtie2 host removal + seqtk rarefaction; the standard "metagenomics input prep" combo. Use as a building block before any downstream tool. |
| `fastp_qc` | fastp per-sample + multiqc fan-in; the "I just want clean reads and one QC report" pipeline. |
| `megahit` | de-novo metagenomic assembly with megahit. |
| `simka` | reference-free pairwise distance matrices (Bray-Curtis, Jaccard, Hellinger, …) via simka. Includes the same fastp/host-removal/seqtk prep as `preprocess`. |
| `metaphlan` | MetaPhlAn4 taxonomic profiling per-sample + inline merge to a single abundance table. |
| `meteor2` | meteor2 catalog-based species profiling, full 3-stage pipeline (`meteor fastq` → `mapping` → `profile`). |
| `humann` | HUMAnN functional profiling: gene-family + pathway abundance + pathway coverage per sample, plus an inline cross-sample join. Pulls ChocoPhlAn + UniRef + MetaPhlAn DBs once per workspace. |
| `eskrim` | ESKRIM k-mer fingerprinting per-sample. |

The `metaphlan`, `meteor2` and `humann` templates currently inline
their final-aggregation steps (`merge_metaphlan_tables.py`,
per-sample profile publishing, and `humann_join_tables` respectively)
because there's no bundled `*_compile` module for them yet. If/when
those land in the engine, the templates will be simplified to import
them.

## Compatibility table

| this repo tag | minimum scitq | notes |
|---|---|---|
| `v0.1.0` (initial public set) | `0.7.8` | All seven templates work as-is. On a 0.7.7 server, every template *except* `metaphlan` works without changes; `metaphlan` requires the 0.7.8 module additions or a one-time manual upload of `metagenomics/metaphlan_catalog@1.0.0` + `metagenomics/metaphlan@1.1.0`. |
