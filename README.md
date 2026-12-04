<div align="center">

# PriorArtRegistry

**A bonded registry where "that idea already exists" is a decision someone has to pay to make — and only validators can settle.**

![GenLayer](https://img.shields.io/badge/GenLayer-Intelligent%20Contract-6a4cff)
![Python](https://img.shields.io/badge/Python-3.12-3776AB)
![Status](https://img.shields.io/badge/status-live%20on%20studionet-2ea44f)
![Tests](https://img.shields.io/badge/tests-14%20passed-2ea44f)

[Live Contract](https://explorer-studio.genlayer.com/address/0x30250b2d1E71177613b003BcC3DB268C21E498Bb) ·
[Security Audit](AUDIT.md) ·
[GenLayer Docs](https://docs.genlayer.com)

</div>

---

## Why

Every registry of ideas has the same unsolved problem: **uniqueness is semantic**.
A hash-deduplicated registry is defeated by one synonym. A human review board is the
bottleneck everyone is trying to remove. And an LLM-as-judge registry is worse still —
whoever writes the cleverest prompt wins, and the money moves on the model's opinion.

Two things are needed instead:

1. **plagiarism has to cost something to allege** — otherwise every entry gets spammed with
   challenges, and
2. **the verdict has to be a category, not prose** — so that the payout, which is just the
   movement of two bonds, cannot be bent by wording.

PriorArtRegistry does both. Registration is cheap and immediate. Adjudication only happens
when someone puts money behind a claim, and the only thing consensus produces is one of two
words: `duplicate` or `not_duplicate`.

## Live Deployment

| | |
|---|---|
| **Contract** | [PriorArtRegistry](https://explorer-studio.genlayer.com/address/0x30250b2d1E71177613b003BcC3DB268C21E498Bb) |
| **Address** | `0x30250b2d1E71177613b003BcC3DB268C21E498Bb` |
| **Network** | GenLayer studionet (chain `61999`) |
| **Constructor args** | none |
| **Deploy** | `python scripts/verify_onchain.py` (without `--address` it deploys a fresh instance and runs the 26 checks) |
| **On-chain code** | byte-identical to `contracts/prior_art_registry.py` (SHA-256 `caefa70b…98fc`) |

## The Mechanism

```
create_registry(registry_id, scope, entry_cap, stake, bond, challenge_window)
      |  the scope IS the standard: "what counts as the same idea here"
      v
register_entry(registry, entry_id, title, summary)   payable = stake
      |  status: provisional, challengeable until deadline
      +---------------------------+
      |                           |
  nobody challenges           someone challenges (pays bond + commits prior art)
      |                           |
      v                           v
finalize_entry (no AI)      resolve_challenge (consensus, permissionless crank)
 after the window                 |
 stake returned                   +-- duplicate     -> entry revoked,
 to the entrant                   |                    challenger takes bond + stake
                                  |
                                  +-- not_duplicate -> entry confirmed,
                                                       entrant takes stake + bond
```

Everything the contract holds is one of two bonds on a live entry, and every state has an
exit: the registry can never strand funds.

## Why Lazy Adjudication

| Design | Cost | Failure mode |
|---|---|---|
| Judge every registration | one consensus round per entry | expensive, and the model decides things nobody disputed |
| Never judge, trust the registry owner | free | the owner is the censor |
| **Judge only when challenged (this contract)** | **zero for honest use, one round per dispute** | **a challenge costs the bond, so disputes are rationed** |

The happy path touches no model at all. `finalize_entry` is permissionless: after the window
closes, anyone can confirm an uncontested entry and return the stake to its author.

## The Verdict Is the Settlement

```
judge:
  fetch the challenger's prior-art document -> verify sha256 against the commitment
    unreachable / mismatch -> not_duplicate  (the challenger controls this URL)
  build the corpus deterministically: every non-revoked entry registered strictly
    before the challenged entry (registration ordinal), capped by entry_cap
  exec_prompt(scope + challenged entry + corpus + prior art, response_format="json")
    verdict must be "duplicate" or "not_duplicate"

validator_fn:
  require leader Return + an allowed category + non-empty reasoning
  re-run the whole judge path independently
  accept only if the category matches EXACTLY
```

Then, in deterministic code:

| Verdict | Entry | Publisher | Entrant receives |
|---|---|---|---|
| `duplicate` | `revoked` | challenger receives `bond + stake` | nothing — the stake is the cost of a duplicate claim |
| `not_duplicate` | `confirmed` | challenger receives nothing | `stake + bond` — the bond compensates a failed challenge |
| `unchallenged` (window closed) | `confirmed` | — | `stake` returned |

The model chooses none of those numbers, recipients or states. It picks one of two words.

## Governing the Judge

A registry is only as fair as the standard it is judged against, so the standard is
on-chain and bound:

- **`scope` is set at creation** and enters `terms_binding`; it is quoted verbatim in every
  prompt for that registry, so an entry cannot be judged against a scope nobody agreed to.
- **The corpus is assembled by contract code**, in registration order, excluding the
  challenged entry and every revoked entry. Validators cannot be shown different reference
  records.
- **The corpus size is capped by `entry_cap`** (3–25), which bounds both prompt size and
  the cost of a consensus round.
- **The prompt defines both verdicts against the scope**: rewording, translation or a strict
  subset/superset is a duplicate; a different mechanism, scope or deliverable is not.
- **`reasoning` is audit-only** — required to exist, stored, never read again.

## Methods

| Role | Method | Guard |
|---|---|---|
| Anyone | `create_registry` | id allowlist; scope 20–600 chars; cap 3–25; stake > 0; stake ≤ bond ≤ 10× stake; window 1h–30d |
| Entrant | `register_entry` | payable exactly the stake; entry id unique in the registry; title 3–160; summary 20–600; cap enforced |
| Challenger | `challenge_entry` | payable exactly the bond; entry must be `provisional`; inside the window; not the entrant; public http(s) prior-art URL + 64-hex hash |
| Any (crank) | `resolve_challenge` | entry must be `challenged`; consensus over fetched, hash-verified prior art |
| Any (crank) | `finalize_entry` | window closed; no challenge; returns the stake |
| Any | `get_registry`, `get_entry`, `get_registry_entries` | read-only |

## Security Controls

- prior art is fetched **contract-side** and verified against the committed SHA-256; the
  challenger's evidence is what gets judged
- unverifiable prior art **loses** the challenge (the challenger carries that burden, and it
  is the URL they control)
- exactly one consequential consensus field, compared exactly, with no tolerance
- one active challenge per entry, one resolution per challenge; revoked entries leave the
  corpus and can never be revived
- bonds are settled **after** all state writes; accounting per entry (`stake`, `bond`) is
  zeroed on settlement so no path can pay twice
- SSRF-hardened URL validation; 300 KB document cap; 6000-char prompt cap; 12000-char corpus cap
- entrant cannot challenge its own entry; a challenger cannot be the entrant by address case
- `terms_binding`, `entry_binding`, `challenge_binding`, `verdict_binding`
- integer arithmetic only

## Limitations

- **The corpus is this registry only.** Prior art outside the registry must be supplied as a
  document by the challenger; the contract does not search the world.
- **A challenge is a one-shot at the entry level.** Once resolved, an entry is `confirmed` or
  `revoked` for good; there is no appeal, which is why the bond is large enough to make a
  frivolous challenge expensive.
- **The registry owner chooses the scope and the economics**, and cannot change them
  afterwards. Choose registries whose scope you would accept as a member.
- **`finalize_entry` requires the wall-clock window to close**, so it is exercised in
  direct-mode tests rather than in a live run.
- **Semantic judgement is not certainty.** The verdict is a bounded, paid, auditable
  decision — not a court ruling.
- **Not a trademark or patent office.** It records and settles *claims of sameness* inside a
  scope; it creates no legal right.

## Usage Sketch

```text
# 1. someone opens a registry with a scope and its economics
create_registry(
  registry_id="grants-2024",
  scope="Grant proposals for community-scale rural services. Two proposals are the same idea when they propose the same mechanism for the same beneficiaries.",
  entry_cap=20,
  registration_stake=100,
  challenge_bond=250,
  challenge_window_seconds=1209600,
)   # returns terms_binding

# 2. an entrant stakes a claim
register_entry(registry_id="grants-2024", entry_id="entry-solar",
               title="Shared solar micro-grid for alpine cooperatives",
               summary="Install shared photovoltaic micro-grids ...")   # value = 100

# 3a. nobody objects -> anyone finalises it after the window, stake returned
finalize_entry(registry_id="grants-2024", entry_id="entry-solar")

# 3b. someone contests it
challenge_entry(registry_id="grants-2024", entry_id="entry-solar",
                prior_art_url="https://raw.githubusercontent.com/org/repo/<commit>/prior-art.md",
                prior_art_sha256="<64 hex>")   # value = 250
resolve_challenge(registry_id="grants-2024", entry_id="entry-solar")
# -> {"verdict": "duplicate", "status": "revoked", "awarded_amount": 350, ...}
```

## Test

```bash
gltest tests/ -q      # 12 passed (direct mode)
```

Coverage: registry economics validation, staked registration with exact-stake enforcement,
the entry cap, challenge authorization (own entry, wrong bond, private host, bad hash, closed
window), the duplicate settlement (revoke + slash) and the not_duplicate settlement
(confirm + compensate), replay and double-resolve guards, unverifiable and substituted prior
art losing the challenge, validator exact-category enforcement, corpus assembly, and
finalising an uncontested entry without any consensus.

## Lint

```bash
genvm-lint check contracts/prior_art_registry.py
```

`check` passes: 8 methods (3 view, 5 write), 0 constructor params.

## Regression: a later copy is not prior art

A challenge used to be resolved against every entry in the registry, including entries
registered after the challenged one. That opened this attack: register an original,
register a copy of it afterwards, then challenge the original and point the judge at the
copy. The corpus handed the judge a document that describes the challenged entry,
`duplicate` came back, and the copy took the original's stake.

The corpus is now bounded by registration order. Each `Entry` records `ordinal` (the
insertion index at registration), and `resolve_challenge` stops collecting reference
records at the challenged entry's ordinal, so only records that existed earlier can
count:

```python
challenged_ordinal = int(entry.ordinal)
for index in range(int(registry.entry_count)):
    if index >= challenged_ordinal:
        break  # later entries are never prior art
```

Two direct-mode tests pin the behaviour:

| Test | Setup | Expected |
| --- | --- | --- |
| `test_late_copy_cannot_revoke_the_original` | original `entry-a`, then copy `entry-a-copy` of the same text, challenge the original with unrelated art | `not_duplicate`, corpus 0, original confirmed, copy provisional |
| `test_earlier_record_still_counts_for_a_later_entry` | same pair, challenge the copy with the original's document | `duplicate`, corpus 1, copy revoked |

The on-chain run repeats both halves inside registry `grants-late`: the original survives
a challenge that only a later copy could have supported, and the copy is revoked when the
earlier original is offered against it.

## On-Chain Verification

Deterministic studionet run (`leader_only=True`), script
[`scripts/verify_onchain.py`](scripts/verify_onchain.py) — **26/26 PASS**, 32 transactions:

| Step | Result |
|---|---|
| Cap below minimum / bond below stake / window above 30 days / short scope | reverted (expected) |
| `create_registry` | accepted, scope + economics stored, `terms_binding` 64 hex |
| Duplicate registry id | reverted (expected) |
| Wrong stake on registration | reverted (expected) |
| `register_entry` | accepted, `status=provisional`, stake recorded, index updated |
| Entrant challenging its own entry / wrong bond / private host / bad hash | reverted (expected) |
| Unknown entry challenged | reverted (expected) |
| `challenge_entry` | accepted, `status=challenged`, bond recorded, binding stored |
| Second challenge on the same entry | reverted (expected) |
| `resolve_challenge` with matching prior art | `duplicate` -> `revoked`, stake and bond zeroed |
| Second resolution of the same entry | reverted (expected) |
| `resolve_challenge` with unrelated prior art | `not_duplicate` -> `confirmed`, bonds zeroed |
| `resolve_challenge` with unfetchable prior art | `not_duplicate`, reasoning *could not be verified* |
| Original challenged with unrelated art while a later copy exists | `not_duplicate` -> `confirmed`, copy untouched |
| Copy challenged with the earlier original document | `duplicate` -> `revoked`, earlier record counts |
| Unknown registry read / entry index | raises / lists every entry with its final status |

`finalize_entry` requires the wall-clock window to close, so it is verified in direct mode
rather than on a live run.

Deployment: [`0x30250b2d1E71177613b003BcC3DB268C21E498Bb`](https://explorer-studio.genlayer.com/address/0x30250b2d1E71177613b003BcC3DB268C21E498Bb),
deploy tx `0x917189832197b8ca559c0fe70f6fa7425097e5f8181356536bffd6a97b2d0b01`, code sha256
`1ccf1b547e755557e2fb1eff21baa6081914e5c325e4353aa7fdf67997810d5b`.

### Full AI consensus (real validators)

Prior art pinned to the repository `evidence/` documents, fetched and hash-verified by the
contract itself. The verdict and reasoning below are read back from the deployed contract
after consensus.

**Case A — a duplicate is revoked and slashed.**

| | |
|---|---|
| Registry | `grants-2024` (scope: community-scale rural services), stake 100, bond 250 |
| Entry | `entry-solar` — *shared solar micro-grid for alpine cooperatives* |
| `register_entry` tx | `0xca927f428a0c1223a7e385a55cac04c36cbcae2c032623b6c6c7a46061fd0c25` |
| `challenge_entry` tx | `0x1e3d3be6ba3e94b9b200b9e06fe5d17bd7c79189cea6530b25698363cf490291` |
| `resolve_challenge` tx | `0xd419d064e0a9374268a7cd17dfecf899467e428078c77bf390a2eddaf4e03023` |
| Verdict | `duplicate` — *Component 2 discloses shared 40 kW photovoltaic micro-grids with battery storage on alpine farm cooperatives … the same mechanism for the same beneficiaries* |
| Result | `status=revoked`, stake and bond zeroed, challenger awarded `350` |
| `verdict_binding` | `97fdcd36d0be6994a18639a6748c21943fa439490afa2c18f83de11c1064315b` |

**Case B — an unrelated prior art document loses the challenge.**

| | |
|---|---|
| Entry | `entry-vet` — *monthly mobile veterinary route for herder communities* |
| Prior art | the 2019 fibre-backhaul report (no energy, no veterinary activity) |
| `register_entry` tx | `0x417ae88e6a969d72f254edf79571a49b077b959bac441573fbf6523f98ef550a` |
| `challenge_entry` tx | `0xee1ee018a56f9ad05dc906e245f71db40c50f68c3c5e47643360fe3c888595dc` |
| `resolve_challenge` tx | `0xdc6d034f2d13c2a2184d6afab095614a49e80a1526cf564355fcf1b5d5cb496f` |
| Verdict | `not_duplicate` — *there are no earlier entries … the prior art describes a fibre optic network project, materially different from the mobile veterinary clinic* |
| Result | `status=confirmed`, entrant awarded `350` |
| `verdict_binding` | `8e9f5cd9cb699839f068747a077e655778d49842bac69d76cb41abeafb341539` |

**Case C — a later copy is never prior art.**

| | |
|---|---|
| Registry | `grants-late`, entries `entry-original` then `entry-later-copy` (identical text) |
| `create_registry` tx | `0x119987de9132bab5539f745d7840d48681d3e24a62e3089d385619de03d4620b` |
| original registration tx | `0x40a961f687db08687f076e7d4277977f204590ed7c8e825ea921e2290948bc9b` |
| copy registration tx | `0xb81aaeaba941e77fdffcb8bff81ff4df2a6701072d27ba14da51b125f4c8a76b` |
| original challenged with unrelated art | tx `0x60da4d8053eaadc08dd7d6e0182a4d11c25555711f041c945f1185f644ca7d13` |
| original resolved | tx `0x561eecb8643071f995fd1b367d752fa8afe55a99b88953fae03a4877de579ff5` -> `confirmed`, binding `1594b19e5997e6ae3b11d2f4f2c0e5c45ef24db82e3a702ba716972f8892edd0` |
| copy challenged with the original document | tx `0xfd1c5851ed13f695df2bfa58baf492b541f60713ee050262addca5e85126b91d` |
| copy resolved | tx `0x341f8f8b7de58b4b3daa5faa63aa86e906220fd2012631a4b1233d3267189af2` -> `revoked`, binding `723b8a2996aa1a9a3681a475494f33a7062ffbffa8b65d36e10574006c7a0329` |

The two halves differ only in which entry is challenged. The original survives a challenge
that only the later copy could have supported, and the copy is revoked when the earlier
original is offered against it — the settlement is code keyed on registration order, not a
model opinion about which document came first.

