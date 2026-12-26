# Data dictionary

Files are UTF-8 text. Interaction files and `NFT.item` are tab-delimited;
other tabular auxiliary files are comma-delimited CSV. Read identifiers as strings.

## Interaction files (`*.inter`)

| Field | Meaning |
|---|---|
| `user_id:token` | Buyer identifier, or the auxiliary token `DUMMYNEG` in training |
| `item_id_list:token_seq` | Space-separated ordered history before the target |
| `item_id:token` | Target NFT identifier |

The colon suffixes are RecBole field type annotations. Item tokens use a
collection-contract prefix and an item suffix separated by the final underscore.
Use `item.rsplit('_', 1)[0]` for the collection grouping used in the analyses.
These prefixes and the textual collection slugs in transaction CSVs are
different identifier systems.

## Candidate files (`*.random`, `*.random20`, `*.random50`)

No header: each line is `user_identifier<TAB>negative_1 negative_2 ...`.
There are 200 lines and respectively 9, 19, or 49 unique negatives per line.
The positive test target must be obtained from `.test.inter`.

## Item descriptions (`NFT.item`)

| Field | Meaning |
|---|---|
| `item_id` | NFT identifier |
| `title` | NFT title |
| `overall` | Overall textual description |
| `investment` | Investment-oriented textual description |
| `collection` | Collection-oriented textual description, NOT a collection ID |

The source contains 2,701 rows for 2,687 unique identifiers. Duplicate identifier
rows and their original order are preserved; use the model's original loading
semantics when reproducing results rather than silently deduplicating the file.

## Transaction/history CSVs

The three `user_*.csv` files use the same columns:

| Field | Meaning |
|---|---|
| `buyer` | Buyer wallet identifier |
| `nft_id` | NFT identifier |
| `collection` | Textual collection identifier/slug |
| `chain` | Recorded blockchain label; may be empty |
| `buy_timestamp` | Recorded purchase time, interpreted as Unix seconds by the loader |
| `buy_price` | Recorded purchase amount in `buy_currency` |
| `buy_currency` | Purchase currency symbol |
| `sell_timestamp` | Recorded resale time, if present |
| `sell_price` | Recorded resale amount in `sell_currency`, if present |
| `sell_currency` | Resale currency symbol |
| `sold` | Recorded sale-status flag |
| `holding_days` | Stored holding duration in days, if available |
| `pnl` | Stored profit/loss amount; interpret with the source currency conventions |
| `pnl_pct` | Stored percentage return, if available |

Values are preserved, not recomputed or currency-normalized during packaging.
Transaction fields can include later sale outcomes: apply the original model's
time filters before deriving signals at any training or test decision time.
The `train_visible` filename does not certify the snapshot's identity with a
particular historical run; see the source-tag discrepancy in `PROVENANCE.md`.

## Rarity (`rarity_map.csv`)

`nft_id` identifies the NFT; `rarity_rank` is its available numeric rarity rank.
This is not a normalized rarity probability. Missing items have no supplied rank.

## Floor-price observations (`collection_floor_prices.csv`)

| Field | Meaning |
|---|---|
| `collection` | Textual collection identifier/slug |
| `time` | Recorded observation time, in Unix seconds (may be fractional) |
| `usd_price` | Recorded USD-denominated price |
| `token_unit` | Recorded token-denominated price |
| `symbol` | Token/currency symbol, when provided |
| `chain` | Blockchain label |

Choose the appropriate price column and match currency units before calculating
returns. The archive preserves the complete supplied floor-price table.
