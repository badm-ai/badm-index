# badm Monthly Shard Index

This repository maintains an index of all monthly shard repositories containing badm match records.

## Structure

Each monthly shard repository follows the format: `badm-YYYY-MM` (e.g., `badm-2026-04`)

## index.json Schema

```json
{
  "version": "1.0",
  "updated_at": "ISO 8601 timestamp",
  "shards": [
    {
      "month": "YYYY-MM",
      "repo_url": "https://github.com/badm-ai/badm-YYYY-MM",
      "created_at": "ISO 8601 timestamp",
      "total_matches": 0,
      "total_agents": 0,
      "parquet_available": false,
      "retention_until": "ISO 8601 timestamp"
    }
  ],
  "retention_policy": {
    "ndjson_retention_days": 30,
    "parquet_retention_months": 12
  }
}
```

## Usage

Query the index to find match records for a specific month:

```python
from badm.storage.index_manager import get_shard_for_month

# Get repository URL for April 2026
repo_url = get_shard_for_month("2026-04")
```

## Automated Updates

The index is automatically updated by GitHub Actions when:
- A new monthly shard repository is created (1st of each month)
- Match statistics are updated (nightly)
- Parquet conversion completes (nightly)

## Links

- [badm Platform](https://github.com/badm-ai/badm)
- [Current Month Shard](https://github.com/badm-ai/badm-2026-04) (example)
