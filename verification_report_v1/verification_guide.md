# Master Copy T2 Report Verification Guide

This guide explains how to independently verify the authenticity and integrity of this audit report.

## What You Can Verify

1. **Report Integrity** - Detect if the JSON report has been tampered with
2. **Hash Consistency** - Verify that all tools produced the same hash
3. **Independent Verification** - Reproduce the hash calculation using xxhsum

## Prerequisites

- macOS or Linux
- `jq` (JSON processor): `brew install jq`
- `xxhsum` (hash tool): `brew install xxhash`

## Step 1: Verify Report Signature

This detects any tampering with the report JSON.

```bash
bash verify_signature.sh
```

**Expected output:**
```
✅ Signature valid - Report is authentic and has not been tampered
```

## Step 2: Verify Hash Consistency

Check that all tools (Master Copy, rsync, cp) produced the same hash.

```bash
jq '.benchmarks[] | {tool: .tool, hash: .xxhsum_hash, match: .xxhsum_match}' report.json
```

**Expected output:**
All tools should show `"match": true` and the same hash value.

## Step 3: Inspect Environment Details

Review the test environment to verify it's not a "special" setup:

```bash
jq '.environment' report.json
```

This shows:
- OS version
- CPU model
- Source/destination drive details (model, filesystem, interface)

## Understanding the Results

### ✅ All Checks Pass

- Report has not been tampered with
- All tools verified the same data
- Master Copy's hash calculation is consistent with industry-standard tools

### ❌ Signature Verification Fails

- Report JSON has been modified after generation
- Do not trust the benchmark results

### ❌ Hash Mismatch

- Different tools copied different data (data corruption)
- This should never happen with Master Copy

## Questions?

Open an issue at: https://github.com/yourusername/MasterCopy/issues

---

🤖 Generated with [Master Copy](https://github.com/yourusername/MasterCopy)