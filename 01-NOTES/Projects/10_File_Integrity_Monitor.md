# Project: File Integrity Monitor

## Purpose

Create a defensive utility that records hashes and metadata for a selected set of files and later compares them to detect changes. It should not monitor arbitrary systems without owner approval.

## Design

- Operator selects an allowlisted directory.
- Tool records relative path, size, mtime, mode/permissions and SHA-256.
- Manifest is written atomically with restrictive permissions.
- Verification detects added, removed and modified files.
- Output identifies changes without automatically deleting or repairing anything.

## Integrity model

A SHA-256 hash detects content changes if the baseline is trustworthy. Store the baseline outside the monitored directory, protect it from write access, optionally sign it with a key controlled separately and record who updated it. Metadata changes may be operationally normal; treat content hash and metadata separately.

## Safe implementation concerns

Resolve paths beneath the approved root; avoid following symlinks outside the root; handle races; stream hashing; skip sockets/devices; report permission errors; handle large files; avoid reading secrets unnecessarily; and do not store raw file contents. Consider filesystem snapshot support for consistency.

## Validation

Test known file modifications, rename, delete, addition, symlink, permission change, file lock, unreadable directory and manifest tampering. Document limitations such as TOCTOU and concurrent file updates.
