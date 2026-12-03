# MINT signed tree heads

This repository publishes, once a day, the signed tree heads of the MINT transparency log run by Marsad Technology. A tree head is the log's size and root hash at a moment, signed with the log key. Publishing them here, outside Marsad's own systems, means anyone can later check that the log they were shown is the log everyone was shown.

## What is here

- `heads/YYYY/MM/YYYY-MM-DD.jsonl`: the tree heads signed on that UTC day, one JSON object per line, in the order they were signed. Each file is written once and never changed. A day with no tree heads has no file.
- Each line holds:
  - `log_id`;
  - `key`: the log key's identifier;
  - `size`;
  - `root_hash`;
  - `timestamp`: when the head was signed, in UTC;
  - `signature`: the log key's signature over the canonical tree head;
  - `external_timestamp`: RFC 3161 tokens from independent timestamp authorities, where available.

## How to use it

- **To check a pack you hold:** the pack carries a tree head and a proof. Find a published head of the same log with the same or a larger size, and check that the pack's head is consistent with it. The MINT reader does this as a witness report.
- **To watch the log:** clone this repository and pull it daily. A later head must always be consistent with an earlier one, so a log that was rewritten would show here.
- **History is append-only.** The default branch forbids force-pushes and deletion. If this repository's history ever changes, the copies its watchers already hold are the record. Please open an issue.

## What is not here

No signals, no customer information and no keys. A tree head is two numbers, a hash and a signature over them.
