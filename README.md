# Android reference sources

Older Xiaomi and Qualcomm code, used to see how stock software did something when we work on the POCO F3 (alioth). Ready indexes search it without downloading the sources. It is for reading: nothing here is an Android 17 build input.

[Search recipes](docs/SEARCH.md) · [Where it comes from](docs/SOURCE_MAP.md) · [Project notes](https://github.com/PocoF3Releases/Agents.md)

## Search it

Needs Linux or WSL, Python 3 and SQLite with FTS5. Nothing to install.

```bash
git clone --filter=blob:none --sparse --single-branch --branch main https://github.com/PocoF3Releases/references_code.git
cd references_code
git sparse-checkout set tools/repoindex index docs evidence scripts
python3 tools/repoindex workspace impl 'BPSNode::ExecuteProcessRequest' --scope camera --limit 5
```

This downloads about 760 MiB. The first search unpacks up to 3.9 GiB.

| To find | Use |
| --- | --- |
| A file | `files '*AudioFlinger*'` |
| A C/C++ declaration | `symbol NAME` |
| Exact text in code | `impl 'text'` |
| Lines of a file | `source PATH --line N --limit 20` |

Narrow with `--scope` or `--tree`; `--json` is for scripts.

## Branches

`main` has the tool and two indexed trees: `android-t-qcom/` (Android 13, Qualcomm and Xiaomi) and `LA.UM.8.12.r1-11900-sm8250.0/` (Qualcomm SM8250). The others are not indexed:

| Branch | Holds |
| --- | --- |
| `frameworks_*`, `art`, `bionic`, `external_dng_sdk` | Xiaomi changes on AOSP 13 |
| `clo_frameworks_*` | Xiaomi changes on Qualcomm's Android 13 |
| `vendor_xiaomi_*` | Xiaomi's own framework code |
| `android13-miui14-cn_beta` | C/C++ files of a MIUI 14 tree |

## Maintain it

[Index sizes](docs/INDEX_GUIDE.md) · [Validation](docs/VALIDATION.md) · [Maintenance](docs/MAINTENANCE.md) · [Tool](tools/repoindex/README.md). Agents start with [AGENTS.md](AGENTS.md).

## Credits

Code belongs to its owners; notices are kept. Search tool: [repoindex](https://github.com/johnmart19/repoindex).
