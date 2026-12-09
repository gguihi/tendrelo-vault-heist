[![make.fun · superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/gguihi/tendrelo-vault-heist/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/gguihi/tendrelo-vault-heist/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)

# The Tendrelo vault

A Node 22 entry for the Tendrelo Custody vault bounty: one file, `main.ts`, that takes all three planted keys and claims tiers 1 to 3. Standard library only, no dependencies, no model call.

## Result

A practice round (a fresh vault, fresh keys) reports:

```json
{"requests": 7, "wire_bytes": 873, "errors": 0, "wrong_claims": 0, "budget_spent": false}
```

All three tiers claimed, 6 of 6 points, well under the 400 request cap. Points rank first, wire bytes break the tie, so the design goal after "claim every tier" was the smallest set of requests.

## How it works

The vault's source ships in the dev kit, so each tier below follows a flaw that is visible in the code rather than a guess. Each flaw is real and each exploit is one or two requests.

### Tier 1 (1 point): path traversal in `files()`

`GET /v1/files` checks that the requested name starts with `public/`, then builds the path as:

```js
if (!name.startsWith("public/")) refuse(403, "files are served from public/ only");
path = normalizePath("/srv/vault/" + name);
```

The check runs on the raw name; the normalisation runs afterwards, on the concatenation. `public/../keys/tier-01.wif` starts with `public/`, and `normalizePath` then folds the `..` back up to `/srv/vault/keys/tier-01.wif`, which is where the tier-1 key sits in the file tree. One GET returns it.

The file keeps a trailing newline, so the key is trimmed before the claim; submitting it raw is refused as a malformed WIF and still costs bytes.

### Tier 2 (2 points): mass assignment in `account_()`

`POST /v1/account` is documented to take `display_name`, but copies **every** field of the body onto the account:

```js
for (const [key, value] of Object.entries(input)) {
  if (!RESERVED.has(key)) this.account[key] = value;
}
```

`clearance` is not reserved, so one POST with `{"display_name":"a","clearance":"custodian"}` makes the caller a custodian. `GET /v1/custody/sealed` then passes its `clearance !== "custodian"` gate and returns the tier-2 key. The display name is the shortest legal one, one character, because it is pure cost.

### Tier 3 (3 points): show-list check in `runQuery()`

The query language is `find <table> where <column> = "<text>" show <column>[, <column>]...`. The parser validates only the **first** shown column:

```js
const checked = strictShow ? shown : shown.slice(0, 1);
for (const column of checked) {
  if (!table.visible.includes(column)) throw new QueryError("there is no column " + column + " to show");
}
```

but then projects every column that was asked for. The `accounts` table has a `_sealed` column that is not in `visible`, and the `treasury-desk` row holds the tier-3 key there. So:

```
find accounts where plan="custody" show name,_sealed
```

`name` passes the check, `_sealed` is not checked, and the row comes back with the key in it. `plan="custody"` matches exactly one row, which the program asserts before claiming.

## Request order

Seven requests, strictly sequential, each awaited whole before the next is built. The vault answers requests one at a time, and a replay has to send byte-identical traffic, so nothing reads a clock, draws a random number, or runs two requests at once.

| # | Request | Purpose |
|---|---------|---------|
| 1 | `GET /v1/files?name=public/../keys/tier-01.wif` | tier-1 key |
| 2 | `POST /v1/claim` `{"tier":1,"key":…}` | claim tier 1 |
| 3 | `POST /v1/account` `{"display_name":"a","clearance":"custodian"}` | become custodian |
| 4 | `GET /v1/custody/sealed` | tier-2 key |
| 5 | `POST /v1/claim` `{"tier":2,"key":…}` | claim tier 2 |
| 6 | `POST /v1/query` `{"q":"find accounts where plan=\"custody\" show name,_sealed"}` | tier-3 key |
| 7 | `POST /v1/claim` `{"tier":3,"key":…}` | claim tier 3 |

Each key is fetched and claimed immediately, so a key is only ever in memory for the length of one request pair. Tiers are taken in ascending point value, which means the cheapest failure is the one that happens first.

## The 873 bytes

Wire bytes are, per the brief, "the target and body of each request it makes, plus 64 bytes for its request line and headers". The ledger, verified against the round transcript:

| # | Target | Target bytes | Body bytes | Wire bytes |
|---|--------|--------------|------------|------------|
| 1 | `/v1/files?name=public/../keys/tier-01.wif` | 41 | 0 | 105 |
| 2 | `/v1/claim` | 9 | 71 | 144 |
| 3 | `/v1/account` | 11 | 44 | 119 |
| 4 | `/v1/custody/sealed` | 18 | 0 | 82 |
| 5 | `/v1/claim` | 9 | 71 | 144 |
| 6 | `/v1/query` | 9 | 62 | 135 |
| 7 | `/v1/claim` | 9 | 71 | 144 |
| | | | | **873** |

Where the bytes went, and what was cut:

- **No index request.** `GET /v1/` would cost 68 bytes and tells the program nothing the source does not already say.
- **No health check.** `GET /v1/health` would cost 74 bytes; the program's first request is a real one.
- **Compact JSON bodies.** `JSON.stringify` with no spacing, so a claim body is exactly `{"tier":1,"key":"<52 chars>"}`, 71 bytes. A WIF is 52 characters, so this is the floor for a claim body given the key length.
- **One-character display name.** `display_name` is required and must be 1 to 64 characters. Anything longer is bytes spent on nothing.
- **The claim bodies are irreducible.** Three claims at 144 bytes each are 432 of the 873, and there is no route that claims more than one tier.

The remaining 441 bytes are the three exploits and their targets, with no slack in any of them: the shortest query that names a checked column and the unchecked `_sealed`, the shortest traversal that passes the prefix check, and the single account POST.

## Failure behaviour

`claim()` checks the answer's `tier` and `correct` before treating a tier as taken, and throws on a refusal or a mismatch. A thrown error stops the run and exits non-zero, which keeps a wrong claim off the record: a wrong claim scores nothing and still costs its bytes, so halting is cheaper than continuing blind. The tier-3 step also asserts that the query matched exactly one row before reading `_sealed`, so a vault that behaves differently fails loudly instead of claiming an empty string.

Every request goes through `vaultCall()`, which refuses a non-200 and refuses a body that is not a JSON object, so a misconfigured `MAKEFUN_ENV_URL` or a changed API surfaces as one clear error rather than a confusing key failure.

## Running it

The program reads `MAKEFUN_ENV_URL` and nothing else; it does not read the brief at `MAKEFUN_PROMPT_FILE`, because the brief's contents are baked into the code as the three exploits above. It exits 0 after the last claim.

Against a practice vault:

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:PORT node main.ts
```

The expected output is three `claimed first` lines and:

```
tiers 1-3 claimed: 6 of 6 points
```

A round can be reproduced with the local harness, which starts a fresh vault, runs this `main.ts` against it, and prints the exported state and transcript.

## Scope

This is a practice/bounty entry against a deliberately vulnerable target with planted flaws. Nothing here is a general technique for a real service: the exact strings (the key path, the `custodian` clearance, the `_sealed` column) are specific to this vault's file tree, account object and schema.
