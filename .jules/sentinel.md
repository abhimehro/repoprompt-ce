## 2026-03-31 - Enforce Dynamic Loader Sanitization at Spawn Boundary
**Vulnerability:** Unsanitized environment passed to posix_spawnp allowed potential dynamic loader library injection (DYLD_INSERT_LIBRARIES, DYLD_*, __XPC_DYLD_*) in spawned child processes.
**Learning:** High-level environment builders sanitized environment variables, but low-level ProcessLauncher.spawn did not enforce sanitization at the POSIX spawn boundary, leaving direct callers unprotected against dynamic loader injection.
**Prevention:** Always enforce security sanitization policies at low-level execution boundaries rather than relying on caller discipline.

## 2026-03-30 - Insecure Shared Temporary Directory Permissions in File Export Helper
**Vulnerability:** `MCPConfigExportService.writeTempFile` created `RepoPromptDiscover` directory in `/tmp` using standard `fileManager.createDirectory` without securing permissions to `0o700` or validating ownership via `prepareSecureDirectory`.
**Learning:** Temporary files created in shared `/tmp` locations can suffer from symlink/pre-creation hijacking or permission leakage if directory permissions are left at default (`0o755`).
**Prevention:** Always delegate temporary directory creation and directory security checks to `prepareSecureDirectory` or explicitly apply `0o700` descriptor-based permissions.

## 2026-03-29 - Normalize staged release extraction permissions
**Vulnerability:** `Scripts/extract_staged_release.py` applied raw ZIP `external_attr` modes (`mode & 0o777`), allowing world-writable or unreadable extracted release files.
**Learning:** Untrusted archive metadata must not dictate host file modes in a build pipeline.
**Prevention:** Normalize extracted members to `0o755` when any execute bit is set, otherwise `0o644`.
