# arc source dossier

[Source revision](https://github.com/jumpstartscaling/arc/commit/c893111aa6f90a95bb4f2f78bf70c03a19cfeb47) · GitHub ID 1188394392

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 96 tracked paths at the checked commit. It contains 6 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Register the locations router](https://github.com/jumpstartscaling/arc/blob/c893111aa6f90a95bb4f2f78bf70c03a19cfeb47/backend/app/api/v1/router.py#L10-L10) — The v1 API groups location routes under a common prefix alongside lead routes.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Register the locations router](https://github.com/jumpstartscaling/arc/tree/c893111aa6f90a95bb4f2f78bf70c03a19cfeb47/backend/app/api/v1) · [line 10](https://github.com/jumpstartscaling/arc/blob/c893111aa6f90a95bb4f2f78bf70c03a19cfeb47/backend/app/api/v1/router.py#L10-L10)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `a05bf9ee3c239109cc139a5fed667adc9cbc29df` and the count with 96 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse c893111aa6f90a95bb4f2f78bf70c03a19cfeb47^{tree}
# Count tracked entries
git ls-tree -r -z --name-only c893111aa6f90a95bb4f2f78bf70c03a19cfeb47 | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read register the locations router
git show c893111aa6f90a95bb4f2f78bf70c03a19cfeb47:backend/app/api/v1/router.py | nl -ba | sed -n '8,12p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
