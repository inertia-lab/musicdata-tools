# Music data integration tools

This repository contains tools for importing and preprocessing the [Music Listening Histories Dataset (MLHD+)](https://www.cp.jku.at/datasets/MLHD/) and [MusicBrainz](https://musicbrainz.org/) artist metadata.

## Environment setup

This project uses [Pixi](https://pixi.sh/) to manage its dependencies. Install Pixi, then run from the repository root:

```console
pixi install
pixi shell
```

## Source data

The pipeline requires the original MLHD+ archives and MusicBrainz artist and recording archives, arranged as follows:

```text
source/
├── mlhdplus/
│   └── mlhdplus-complete-*.tar
└── musicbrainz/
    ├── artist.tar.xz
    └── recording.tar.xz
```

Obtain the source data from the respective providers and place the files at the paths above before reproducing the pipeline. Source datasets are not included in this repository.

## Data preparation

From the repository root, run:

```console
dvc repro
```

The DVC pipeline performs the following steps:

| Stage | Output |
| --- | --- |
| `import-musicbrainz` | `data/musicbrainz.db` |
| `import-mlhd` | `data/mlhd/` and `data/mlhd_ids.parquet` |
| `prep-mlhd` | `data/mlhdv2/` |
| `agg-prep-mlhd` | `data/solo-artist-count/chunk.parquet` |

Preprocessing removes duplicate listening records, multi-artist events, artists not identified as individual people in MusicBrainz, and records with missing or non-applicable artist gender. It also restricts listening events to those before January 2014. The final step aggregates listening events by user–artist pair, retaining listen counts and first/last interaction timestamps.

The pipeline processes large datasets and requires substantial computing resources and disk space. Individual stages can be run with `dvc repro <stage-name>`.

## License

This repository is licensed under the [MIT License](LICENSE). The underlying MLHD+ and MusicBrainz datasets remain subject to their respective terms of use.
