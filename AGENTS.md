# AGENTS.md

Open Code Protocol (OCP) Protobuf API: the gRPC services and models between OCP clients and server, with generated Go and TypeScript committed under `generated/`. The repo holds no application code and no tests. A schema change is a `.proto` edit committed together with its regenerated output; documentation-only changes need no regeneration.

If a task assignment explicitly specifies its own procedure (which checks to run, how to pin a dependency), follow it where it differs from the procedures here. It never loosens a safety rule in this file.

## Layout

Each domain is one file, `proto/<domain>/v1/ocp_<domain>_service.proto`: `account`, `balance`, `currency` (launchpad currencies and market data), `transaction` (intents and swaps) and `messaging`. Shared types live in `proto/common/v1/model.proto`. `proto/buf.gen.yaml` is unused and buf runs nowhere; treat `proto/buf.yaml` (FILE breaking, DEFAULT lint) as a statement of intent.

## Generating and verifying

Generation needs only Docker. Verifying the generated Go needs Go at the version in `go.mod`.

```bash
make               # clean, build both images, generate everything
make go            # Go only
make protobuf-es   # TypeScript only
go build ./...     # generated Go compiles
go mod tidy -diff  # go.mod matches what the generated code imports
```

All three `make` targets delete generated output: `make` removes `generated/` before building the images, and each language target empties its own directory. They write nothing outside `generated/`, so work elsewhere is unaffected.

**Ordinary regeneration.** Before running any of them, `git status --porcelain -- generated/` and `git ls-files --others -- generated/` (untracked files, including ignored ones that status can hide) must both print nothing. If either prints anything, don't regenerate: stop and report it. Don't commit, stash or otherwise set that work aside unless the user authorizes it.

**Merge or rebase conflicts in `generated/`**, `index.ts` included, are resolved by regenerating, never by hand-merging. Start a merge or rebase only when both checks above pass. Regenerate only if every change in `generated/` came from git's merge: nothing there has been edited or staged since the merge began except by git, and `git ls-files --others -- generated/` still prints nothing. If you can't confirm that, stop and report rather than regenerate. Otherwise resolve any `.proto` conflicts first, then regenerate and stage the output. If regeneration fails during conflict resolution, stop and report: don't run the recovery command below or try another fix.

**Recovery.** Only after a failed ordinary regeneration, with no unresolved merge or rebase conflicts, restore any tracked generated files it left missing. This restores only missing tracked files and leaves modified and untracked files alone:

```bash
git ls-files -z --deleted -- generated/ | xargs -0 git restore --
```

## Generated code

Never hand-edit anything under `generated/`, and never hand-merge conflicts there: resolve them as **Merge or rebase conflicts** above says.

After `make`, expect changes only in:
- the edited `.proto` and its `generated/go/<domain>/v1` and `generated/protobuf-es/<domain>/v1`;
- `index.ts` files whose only change is line order. Barrels are written in `find` order, which depends on the filesystem; commit these;
- `index.ts` files exporting newly generated files. The root `index.ts` gets one `export * as <Domain>` line per `.proto` file, so a new `.proto` in an existing domain adds an expected duplicate line.

The images are only partly pinned (unversioned npm generators, `googleapis` at its latest commit, `protoc` from apt on floating base images), so a fresh image build may change the output or fail. Generated changes your edit didn't call for (a new `protoc` version in every Go header, every TS file rewritten) are not committed, not hand-fixed and not worked around by editing the build files: stop and report them.

Version notes: the committed TS uses the class-based Protobuf-ES v1 API (`protoc-gen-es` v1), so a newer major generator changes it throughout. The old Go validate plugin generates `Validate()` but no `ValidateAll()`.

## Adding a proto file or service

- Keep the `ocp_` filename prefix, which avoids filename conflicts with implementation apps.
- Copy the header options (`package`, `go_package`, `java_package`, `objc_class_prefix`) from a neighbouring service proto such as `proto/balance/v1/ocp_balance_service.proto`, substituting the domain. New files use the `CPB` prefix in `objc_class_prefix`; `transaction` alone keeps a legacy `APB` prefix, which must not be copied.
- `index.ts` barrels are generated, but by hand add a link to the new proto in the README's **Services** list, and list a new domain under Layout.

## Compatibility

- Default to additive changes: new fields or `oneof` variants.
- Never renumber or retype an existing field.
- Never rename or remove a public field, message, enum, enum value, RPC or service without the user's explicit approval. A field rename keeps the binary wire format but breaks generated code and JSON names; an RPC or service rename changes the gRPC method path and breaks existing clients. An approved field removal reserves the field's number and name.
- `VerifiedLaunchapdCurrencyReserveStateBatch` and `AckMesssagesResponse` are misspelled and stay that way under any circumstances.

## Conventions

- **Style.** Match the surrounding style rather than "fixing" lint: bare enum values like `OK = 0`, `oneof Filter`, PascalCase values in `CanWithdrawToAccountResponse.AccountType`.
- **Authentication.** Authenticated requests carry a `signature` over `serialize(request)` with the signature field(s) unset; new authenticated RPCs follow this and document it in a comment. Whether the server requires or verifies a signature is server behaviour that neither the schema nor a field's presence shows: confirm it from the proto comments and the server implementation before asserting it.
- **Validation.** Give every new field `protoc-gen-validate` rules, following similar existing fields.
- **Results.** New responses default to a nested `Result`/`Code` enum with `OK = 0`, not gRPC status codes.
- **Bidirectional streams** multiplex message types with a `oneof` marked `option (validate.required) = true`.
- **Direction.** When a message travels both ways, split server-set and client-set fields and document which side sets each.
- **Amounts.** Token amounts are `uint64` quarks.
- **Comments are the contract.** Client and server implementations are written against the proto comments. Update them with every behaviour change.

## Commits, PRs and releases

- Every commit subject and PR title uses conventional commits: `type(scope): summary`, the summary imperative and lowercase. Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`, `ci`, `build`. The scope is optional and names the area. Mark breaking changes with `!` after the type or scope.
- Releases are semver tags (`vX.Y.Z`) published as GitHub releases. Tagging is a separate step from merging and not something to do unprompted.
