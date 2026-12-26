# DynaNFT experimental dataset

## Scope and version

This package contains the existing server **NFT-dense-200-mix** benchmark snapshot
for *Beyond Preference: A Dynamic Decision-aware Agent Learning Framework for NFT Recommendation*.
It includes the main ranking protocol, nested candidate-size robustness sets,
and auxiliary transaction, rarity, market, and item-description inputs.
This is a data package, not the complete training software or a set of model outputs.

**Version status:** the main split statistics match the reported benchmark.
The packaged training-visible transaction cache-source tag is `6cacdff7e47a7467`;
the tag recorded for the previous server analysis is `6cacdff7e47a7467`.
These tags match.
The package records the supplied input snapshot. Historical experiment inputs
must be identified separately from current files. See `PROVENANCE.md` for the
comparison with the previously reported five-seed cache-source tag.

## Dataset statistics

| Quantity | Value |
|---|---:|
| Real benchmark users | 200 |
| Purchases in the benchmark sequences | 2,000 |
| Initial context purchases per user | 2 |
| Real training targets | 1,200 |
| Validation / test targets | 200 / 200 |
| Training-visible purchases including initial context | 1,600 |
| Training file rows including auxiliary rows | 1,240 |
| Unique catalog NFTs | 2,687 |
| Catalog collection identifiers (item-token prefixes) | 156 |
| Item-description rows / unique NFT identifiers | 2,701 / 2,687 |
| Candidate set sizes including the positive | 10, 20, 50 |
| Same-collection ratio of the 200 test purchases | 0.865 |
| Sparse-collection threshold / selected test cases | 8 / 102 |

## Files

All data files are under `dataset/NFT-dense-200-mix/`.

| File | Purpose |
|---|---|
| `NFT-dense-200-mix.train.inter` | Sequential training examples and 40 auxiliary `DUMMYNEG` rows |
| `NFT-dense-200-mix.valid.inter` | One validation target per real user |
| `NFT-dense-200-mix.test.inter` | One test target per real user |
| `NFT-dense-200-mix.random` | Nine fixed test negatives per user |
| `NFT-dense-200-mix.random20` | Nineteen fixed test negatives per user |
| `NFT-dense-200-mix.random50` | Forty-nine fixed test negatives per user |
| `NFT.item` | NFT titles and overall, investment, and collection descriptions |
| `rarity_map.csv` | Available item rarity ranks; coverage is partial |
| `collection_floor_prices.csv` | Collection-level price observations |
| `user_sell_records_api.csv` | 2,000 benchmark purchase/resale records |
| `user_sell_records_train_visible.csv` | Existing 1,600-row training-visible transaction snapshot |
| `user_full_history.csv` | Extended history restricted to the 200 benchmark users (52,450 rows) |

`DATA_DICTIONARY.md` explains the fields. `validation_report.json` records
computed statistics and structural checks. `SOURCE_MANIFEST.json` records the
unmodified source inputs. `SHA256SUMS.txt` describes the packaged files.

## Evaluation protocol

Each user's ordered benchmark sequence contains ten purchases. The first two
provide initial context. Purchases 3--8 are six training targets, purchase 9 is
the validation target, and purchase 10 is the test target. Histories are stored
explicitly in the interaction files; do not randomly re-split them or infer
their order by re-sorting auxiliary CSV timestamps.

The `DUMMYNEG` rows register additional item tokens in the interaction-based
catalog. They do not represent a real test user or additional observed
benchmark purchases. Preserve these rows when reproducing the existing loader
inputs, and exclude them from real-user population and purchase statistics.
This package does not assert that every model implementation ignores them in
its fit loop.

The `.random*` files have no header and contain **negative items only**. Add the
corresponding test target exactly once to form each complete candidate set.
The 10-candidate negatives form a prefix of the 20-candidate negatives, which
form a prefix of the 50-candidate negatives. All candidate sets are fixed files;
there are no separate per-seed candidate files in this snapshot. Seeds 40--44
refer to experimental runs, not five independent data splits. Candidate position
shuffling and model randomness are implemented by the experiment code.

For sparse-collection analysis, count the first eight purchases once per real
user, including the two initial-context items. Do not count repeated prefixes
in `.train.inter` multiple times. The median training collection frequency over
the 200 test targets is eight; selecting frequencies <= 8 gives 102 test cases.
Collection continuity compares the last test-history item with the test target.

## Use and verification

Extract the archive. With Python 3 (standard library only), run:

```bash
python verify_package.py
```

To compare the source manifest with the server inputs, run from the extracted
package root on the server:

```bash
python verify_package.py --source ~/DynaNFT/dynanft/dataset/NFT-dense-200-mix
```

The second command compares **original source** hashes, including the original
unfiltered full-history file. It reports differences without changing any data.
The first command checks the integrity of the delivered package, including its
filtered full-history file. The checks do not run an LLM or consume API credit.

To use the data with an existing DynaNFT checkout, place the dataset directory
under that checkout's `dataset/` directory. Keep a backup of any existing inputs
and resolve version differences before replacing them. Runtime configuration,
LLM credentials, saved states, response caches, and checkpoints are not included.

## Data interpretation and availability

Auxiliary history and price files contain observations from multiple times.
Availability at a decision time must be enforced by the consuming code; the
presence of a row in the archive does not make it available to every prediction.
Prices must be interpreted using their currency fields. Empty fields represent
missing values, not zero. Candidate catalog membership is not evidence of an
item's marketplace listing availability at a particular time.

The original wallet and NFT identifiers are retained for joins. This package
is not an anonymized dataset. NFT descriptions are modeling inputs and should
not be treated as independently verified statements of asset value. The package
does not include private API credentials or account configuration.

## Attribution and distribution

This package does not assign a new license to third-party source material.
Source attribution and redistribution terms must be retained when making a
repository release. A dataset DOI has not yet been assigned. After publication
in a data repository, use that record's citation and DOI; do not invent a DOI or
claim that the associated manuscript has already been accepted.
