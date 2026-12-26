# arc source dossier

[Source revision](https://github.com/jumpstartscaling/arc/commit/c893111aa6f90a95bb4f2f78bf70c03a19cfeb47) · GitHub ID 1188394392

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 96 tracked paths at the checked commit. It contains 6 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Register the locations router](https://github.com/jumpstartscaling/arc/blob/c893111aa6f90a95bb4f2f78bf70c03a19cfeb47/backend/app/api/v1/router.py#L10-L10) — The v1 API groups location routes under a common prefix alongside lead routes.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
