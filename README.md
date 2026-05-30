# Key-value database

## Description
Implement a persistent KV store (Bitcask or simple LSM). WAL, compaction basics, get/put/delete API, tests for recovery after crash.

## Grading Rubric
- put/get/delete API works across restarts
- Write-ahead log or equivalent durability mechanism
- Tests simulate crash and recovery
- README explains storage format on disk
