# Master Copy T2 Audit Report

**Report ID**: T2-DB50C207
**Generated**: 2026-01-31T05:18:14Z
**Signature**: 6a6775df07cff21f...

## Summary

This report demonstrates Master Copy's performance and reliability through independent third-party verification.

- ✅ All tools verified with xxhsum (independent hash tool)
- ✅ Hash verification: PASS
- ✅ Verification tool: xxhsum 0.8.3 by Yann Collet 
- ✅ Algorithm: xxHash128

## Environment

| Item | Value |
|------|-------|
| OS | macOS Version 14.8.0 (Build 23J21) |
| CPU | Apple M3 Max |
| Machine | Apple Silicon |
| Source Drive | AV PRO CFexpress (hfs, PCI-Express) |
| Dest Drive | SHGP31-2000GM (apfs, PCI-Express) |

## Benchmark Results

| Tool | Runs | Avg Speed | Hash Match |
|------|------|-----------|------------|
| Master Copy CLI | 3 | 1070.2 MB/s | ✅ YES |
| cp | 3 | 1147.8 MB/s | ✅ YES |
| rsync | 3 | 102.9 MB/s | ✅ YES |

**Note**: Speeds shown are averages across all runs.

## Independent Verification

- **Hash Tool**: xxhsum 0.8.3 by Yann Collet 
- **Algorithm**: xxHash128
- **All Hashes Match**: ✅ YES

## Source Manifest

- **Files**: 10
- **Total Size**: 141.42 GB
- **xxhsum Hash**: 9d8d40332ad8c1be8d070029fa7a6cbe

## How to Verify This Report

See [verification_guide.md](verification_guide.md) for step-by-step instructions.

### Quick Verification

```bash
# Verify report signature (detects tampering)
bash verify_signature.sh
```

## Signature

- **Algorithm**: SHA-256
- **Hash**: 6a6775df07cff21f0450d47720ebae25d7556f53ca492fdb51265d8bdc6fdd08
- **Generated**: 2026-01-31T06:48:52Z

---

🤖 Generated with [Master Copy](https://github.com/yourusername/MasterCopy)