---
name: windows-integrity-label-diagnostics
description: Diagnose and safely repair Windows mandatory integrity labels and related file ACLs when downloads, installers, or applications cannot write to files or folders. Trace inheritance and likely policy sources without assuming which agent changed them.
---

# Windows integrity-label diagnostics

Use this skill when a Windows file or folder has an unexpected mandatory integrity label, or an application reports a write failure that may involve integrity levels, ACLs, temporary folders, or sandbox policy. It applies regardless of whether the work is being done through Codex, Claude Code, Pi, an IDE, or another tool.

## Distinguish the security layers

- A DACL controls which users and groups have ordinary access rights.
- A mandatory integrity label (Low, Medium, or High) adds Windows Mandatory Integrity Control rules. Inspect it with `icacls`; `Get-Acl` may not display it because it is stored in the SACL.
- `Zone.Identifier` records download-origin information such as `ZoneId=3`. It is separate from the mandatory integrity label. An unsigned file or a `ZoneId=3` mark does not prove that the file is Low integrity.
- UAC elevation, the file's label, and the launched process token are separate facts. Inspect the actual failing process token; do not infer its integrity level from the account's administrator membership or the file label alone.

## Diagnose before changing

1. Confirm the exact failing file, operation, and destination. Record the error text and time. Do not broaden the task to unrelated files or folders.
2. Inspect the target file, its containing folder, relevant ancestors, and a comparable sibling folder. Read the DACL and `Mandatory Label` with `icacls`. Check inherited markers and continue upward until the explicit label is found. A child that inherited Low points to an ancestor but does not identify who set that ancestor's label.
3. Read `Zone.Identifier` separately when present, and inspect the file signature and hash when authenticity or corruption is relevant. Preserve the origin mark during integrity-label diagnosis.
4. Check the actual failing process's token integrity level, the TEMP/TMP values visible to that process, free space, and the temporary folder's ACL and label. A uniquely named create-and-delete probe can test write access; remove only the probe created for the diagnosis. A successful probe by the current shell does not prove that a differently restricted installer process can write there.
5. Capture the failed file operation with an appropriate process/file tracing tool when needed. Distinguish the exact `ACCESS DENIED` path and process from nearby successful operations. Reproduce only when running the application or installer is authorized.
6. Trace the likely policy source using enabled Windows object-access auditing, permission-change security events, relevant setup logs, and agent or IDE sandbox configuration. Audit records may be unavailable if auditing was not enabled at the time. A sandbox-specific ACE, a nearby setup executable, or timing correlation is a lead, not proof of authorship.
7. Establish the intended label by comparing parent and sibling folders and checking for organizational or application policy. Ordinary interactive user-data folders are commonly Medium, but retain an intentional Low label when a managed sandbox depends on it.

## Repair narrowly

Before editing, preserve the current ACL and label evidence and identify a recovery path. When the intended value is confirmed and the user has authorized the change, modify only the named target. Do not reset the entire DACL, take ownership, grant broad access, disable endpoint protection, or remove the download-origin mark to get past a write error.

On Windows, `icacls <folder> /setintegritylevel "(OI)(CI)M"` sets a folder to Medium and propagates that label to newly created children. `icacls <file> /setintegritylevel M` changes one file. Verify each changed object with `icacls`. Changing a folder does not necessarily update labels already stored on its existing descendants; inspect and change only the descendants included in the authorized scope. Do not use recursive `/T` unless the user authorized the full tree and its contents were reviewed.

After the change, confirm the target's new label, its ordinary DACL, and the relevant process's effective token. Retest the original operation only when authorized. If the dialog remains, capture the file operation and follow its actual failing path; do not keep changing security settings based on the same symptom.

## Attribution and reporting

Report separately:

- what is directly observed (labels, inherited ACEs, environment values, event records, process token, and failed path);
- what the evidence supports as a likely source;
- what remains unconfirmed because audit history or tracing is missing;
- which exact objects were changed and how they were verified.

Do not attribute a persistent ACL or integrity-label change to Codex, Claude Code, Pi, a browser, or an installer solely because the issue followed its use. If the label was corrected but the original failure was not retested, say that the metadata is repaired and the causal link to the failure remains unverified.

## Portability

Do not hard-code a username, drive letter, profile path, download location, or installation directory in reusable instructions. Use the target path supplied for the current task, operating-system known-folder APIs, or variables derived at runtime. Keep examples parameterized and preserve the user's existing ACLs and policy boundaries.

For the Chinese version, see [SKILL.zh-CN.md](SKILL.zh-CN.md).
