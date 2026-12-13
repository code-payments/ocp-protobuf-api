# AGENTS.md

Open Code Protocol (OCP) Protobuf API: the gRPC services and models between OCP clients and server (Flipcash is the main consumer), built on Solana (Ed25519 keys, Solana transactions, the Code VM) for payments, the currency launchpad and swaps.

This is a schema-only repo: no application code, no tests, and no CI (there is no `.github/`). A change is a `.proto` edit plus its regenerated code under `generated/`, committed together.

If a task assignment explicitly specifies its own procedure (which checks to run, how to pin a dependency), follow it where it differs from the procedures here. That never loosens a safety rule in this file, such as additive-only schema changes, never hand-editing `generated/`, never committing unrelated generated changes, or the release policy.

## Layout

| Domain | Purpose |
|---|---|
| `common` | Shared types: account types, Solana primitives, intent and swap IDs, keepalive ping/pong |
| `account` | OCP account checks and token account info |
| `balance` | Unauthenticated balances for many owners |
| `currency` | Launchpad currencies and market data |
| `transaction` | Intents, swaps, limits, withdrawals, gift card voiding |
| `messaging` | Rendezvous-key message streams for the bill scan-code flow |

Each domain is one file, `proto/<domain>/v1/ocp_<domain>_service.proto`, except `proto/common/v1/model.proto`. Imports: `currency` and `balance` import `common`; `transaction` imports `common`, `currency`; `account` and `messaging` import `common`, `currency`, `transaction`. Keep it acyclic.

`build/go/` and `build/protobuf-es/` hold the generator images and their `generate.sh`. `proto/buf.gen.yaml` is unused and buf runs nowhere; treat `proto/buf.yaml` (FILE breaking, DEFAULT lint) as a statement of intent.

## Commands

Generation needs only Docker. The first image build is slow.

```bash
make               # clean, build both images, generate everything
make go            # Go only
make protobuf-es   # TypeScript only
```

Checking the generated Go needs Go at the version in `go.mod`:

```bash
go build ./...     # generated Go compiles
go mod tidy -diff  # go.mod matches what the generated code imports
```

`make` deletes `generated/` before building the images, so a failed image build leaves it deleted (`make go` and `make protobuf-es` build their image first). Rerunning deletes `generated/` again, including anything modified or added there since, so commit or copy out such work first. To recover without rerunning, restore only the tracked files now missing, which leaves modified and untracked files alone:

```bash
git ls-files -z --deleted -- generated/ | xargs -0 git restore --
```

## Generated code

Never hand-edit anything under `generated/`. Resolve merge conflicts there, `index.ts` included, by regenerating, never by hand-merging.

After `make`, expect changes only in:
- the edited `.proto` and its `generated/go/<domain>/v1` and `generated/protobuf-es/<domain>/v1`;
- `index.ts` files whose only change is line order. Barrels are written in `find` order, which depends on the filesystem; commit these;
- `index.ts` files exporting newly generated files. The root `index.ts` gets one `export * as <Domain>` line per `.proto` file, so a new `.proto` in an existing domain adds a duplicate line. That is expected.

The images are only partly pinned: the npm generators have no versions, `googleapis` is cloned at its latest commit, and `protoc` comes from apt on floating base images. A fresh image build may produce different output or fail to build. Generated changes your edit didn't call for (a new `protoc` version in every Go header, every TS file rewritten) are not committed, not hand-fixed and not worked around by editing the build files: stop and report them.

Compatibility: the committed TS uses the class-based Protobuf-ES v1 API (`protoc-gen-es v1.10.1`), so a newer major generator changes it throughout. The old Go validate plugin generates `Validate()` but no `ValidateAll()`.

## Adding a proto file or service

- Keep the `ocp_` filename prefix (it avoids filename conflicts with implementation apps; PR #51) and copy the header. `transaction` keeps a legacy `APB` prefix; use `CPB`:
  ```proto
  package ocp.<domain>.v1;
  option go_package = "github.com/code-payments/ocp-protobuf-api/generated/go/<domain>/v1;<domain>";
  option java_package = "com.codeinc.gen.<domain>.v1";
  option objc_class_prefix = "CPB<Domain>V1";
  ```
- `index.ts` barrels are generated, but by hand add a link to the new proto in the README's **Services** list, and a new domain to the table above.

## Protobuf conventions

- **Compatibility.** Never renumber, retype or rename existing fields, messages or enums; add new fields or `oneof` variants instead. Default to additive changes and confirm with the user before removing or renaming anything public. Removals have happened when clients were coordinated (PR #66 removed `GetBalance`); an approved field removal reserves its number and name.
- **Style.** Match the surrounding style rather than "fixing" lint: bare enum values like `OK = 0`, `oneof Filter`, PascalCase values in `CanWithdrawToAccountResponse.AccountType`.
- **Locked misspellings.** `VerifiedLaunchapdCurrencyReserveStateBatch` and `AckMesssagesResponse` stay.
- **Authentication.** Nearly every request carries a `signature` over `serialize(request)` with the signature field(s) unset, made with the relevant private key; new RPCs should follow this. Exceptions: public reads of blockchain or market state (`GetBalances`, every Currency RPC except `Launch`/`UpdateIcon`/`UpdateMetadata`, `CanWithdrawToAccount`) and `AckMessages`.
- **Validation.** Give every new field `protoc-gen-validate` rules: required messages, byte lengths, regex patterns (currency codes `^[a-z]{3,4}$`, printable-ASCII names, hex colors), enum rules (`not_in: 0`, `in`, `defined_only`), `const` for fixed protocol values, repeated min/max items (1024 is the usual cap, commented `// Arbitrary`).
- **Results.** Responses use a nested `Result`/`Code` enum with `OK = 0`, not gRPC status codes. The intent and swap streams use separate `Success` and `Error` messages with their own codes.
- **Bidirectional streams** multiplex message types (request/pong, response/ping, initiate/submit signatures) with a `oneof` marked `option (validate.required) = true`.
- **Direction.** When a message travels both ways, split server-set and client-set fields (e.g. `server_exchange_data` vs `client_exchange_data` in a `oneof`) and document which side sets each.
- **Amounts.** Token amounts are `uint64` quarks; fiat amounts are doubles; limits are floats.
- **Comments are the contract.** RPC semantics, action specs, Solana instruction lists and keepalive protocols live in proto comments, and clients and server are written against them. Update them with every behaviour change.

## Protocol concepts

- **Intents never exchange transactions.** Each side builds the transaction or Code VM instruction from exchanged accounts and arguments, and the server checks the client's signatures against its own. `SubmitIntent` streams `SubmitActions` → `ServerParameters` (one per action, in order) → `SubmitSignatures` → `Success`/`Error`; when nothing needs the client's signature, the server answers `SubmitActions` with `Success` directly. `Action.id` equals its index; every action and metadata carries its `mint`.
- **Intent metadata types** each document an exact action spec; keep it in sync. Any intent may carry `AppMetadata` (1–4096 bytes). "Indirect send" is the current term for what some names still call remote send or gift card.
- **Verified data.** `VerifiedCoreMintFiatExchangeRate` and `VerifiedLaunchpadCurrencyReserveState` are server-signed so clients can submit them back as proofs (`VerifiedExchangeData`). New price or state data that feeds payments should follow this pattern.
- **Swaps sit outside intents.** `StatefulSwap` submits best effort and applies balances after finalization; `StatelessSwap` has neither its state management nor its best-effort submission. Their server parameters list Solana instructions in comments; update them when a flow changes. Clients requesting v1 transactions (`transaction_version`) must still handle v0 parameters.

## Commits, PRs and releases

- Commit subjects and PR titles use conventional commits: `type(scope): summary`, the summary imperative and lowercase. Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`, `ci`, `build`. The optional scope names the area (`feat(transaction): add the v1 swap format`). Mark breaking changes with `!` after the type or scope.
- PRs are squash-merged and GitHub appends `(#N)`. A one-commit PR lands with that commit's subject, a multi-commit PR with its title (which summarizes the whole change), so every commit subject follows the format.
- History before December 2026 uses plain imperative titles; leave it as it is.
- Consumers pin by semver tag (`vX.Y.Z`, published as GitHub releases). Tagging is a separate step from merging and not something to do unprompted.
