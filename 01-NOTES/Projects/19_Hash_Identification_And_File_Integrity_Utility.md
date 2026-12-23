# Project: Hash Identification and File Integrity Utility

## Purpose

Build a utility that calculates supported file digests and verifies a trusted manifest. The tool should not claim that a hash identifies a file's purpose or proves it is malware.

## Features

- Streaming SHA-256 hashing for large files.
- Optional legacy hashes (MD5/SHA-1) only for compatibility lookup, clearly labelled unsuitable for collision-resistant integrity decisions.
- Format-aware manifest with path, size, digest algorithm, digest, timestamp and tool version.
- Verify mode that reports match, mismatch, missing and unexpected files.
- CSV/JSON output and exit codes for automation.
- Optional digital signature of the manifest using a reviewed signing tool/key.

## Trust model

A digest is meaningful only when the expected digest arrives through a trusted channel. An attacker who can replace both file and manifest can make them match. Protect manifests separately, sign them or store them in trusted immutable storage.

## Tests

Test empty files, large files, path spaces, Unicode paths, symlinks, unreadable files, content mutation during hashing and corrupted manifest data. Never infer trust from file extension or hash reputation alone.
