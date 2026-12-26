# jump-os-open-source source dossier

[Source revision](https://github.com/jumpstartscaling/jump-os-open-source/commit/4cdeef39d34c26a21f08730c3f65bfacb74ac0bb) · GitHub ID 1391364954

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 68 tracked paths at the checked commit. It contains 4 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Find JumpOS guidance for a role](https://github.com/jumpstartscaling/jump-os-open-source/blob/4cdeef39d34c26a21f08730c3f65bfacb74ac0bb/examples/mcp-reference-server/src/server.ts#L29-L29) — Use the reference MCP tool to select guidance for a role and optionally a specific component.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Find JumpOS guidance for a role](https://github.com/jumpstartscaling/jump-os-open-source/tree/4cdeef39d34c26a21f08730c3f65bfacb74ac0bb/examples/mcp-reference-server/src) · [line 29](https://github.com/jumpstartscaling/jump-os-open-source/blob/4cdeef39d34c26a21f08730c3f65bfacb74ac0bb/examples/mcp-reference-server/src/server.ts#L29-L29)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `bf9d08fc8b8afa97d09dc5de826938cdeffcdfe1` and the count with 68 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 4cdeef39d34c26a21f08730c3f65bfacb74ac0bb^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 4cdeef39d34c26a21f08730c3f65bfacb74ac0bb | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read find jumpos guidance for a role
git show 4cdeef39d34c26a21f08730c3f65bfacb74ac0bb:examples/mcp-reference-server/src/server.ts | nl -ba | sed -n '27,31p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
