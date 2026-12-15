# Changelog

## Unreleased

Documentation only. The scripts are unchanged.

### Changed

- `README.md`: new structure. It opens with a short summary and a real case, defines each part of the uninstall before using it, and adds a table to tell whether a VM is affected.
- Test results now separate what was seen live, what a user reported, and what comes only from static analysis and emulation. Which custom action crashes is now given per Tools version seen live (11.3.5 and 12.0.0: `VM_LogStart`; 12.5.6 and 13.1.10: `VM_CheckRequirements`), not as version ranges. The 10.3.x versions are no longer listed as crashing: that is not settled.
- `docs/the-vmware-backdoor.md`: crash offsets per Tools version, which calls VMware guarded in which version, and the rules the scripts use to choose what to change, with their limits.
- `docs/running.md`: how to read the patch report; `-DryRun` still writes the log; a `nothing to patch` message on the first run means the patterns did not match; `-Path` with several files needs `powershell -Command` or a PowerShell prompt, not `powershell -File`; which run paths were part of the live tests.
- `docs/step-by-step.md`: checks of the signature and the backup, how to find the crash in the event log, what to do if the uninstall still fails.
- `docs/choosing.md`: other approaches to removing VMware Tools after a migration.
- The README's [Tested](README.md#tested) section replaces the "Tested" notes of v1.0.0 below and is more exact: the run through the QEMU guest agent was Server 2019 with Tools 11.3.5 only, and 12.1.5 and the 10.3.x versions were not tested live.
- The uninstall command in the README and the step-by-step guide now quotes the product code, so it also works when typed in PowerShell.

## v1.0.0 - 2026-11-27

First release.

### Added

- `scripts/Fix-VMwareToolsUninstall.ps1`: PowerShell script, run inside Windows as Administrator or SYSTEM. Finds the cached VMware Tools MSI in `C:\Windows\Installer\`, keeps a backup, and patches the VMware backdoor instructions in its custom-action DLLs in place. Options: `-DryRun`, `-InstalledFiles`, `-Path`, `-NoBackup`, `-BackupDir`, `-LogPath`.
- `scripts/vmtfix.py`: Python 3 script that makes the same change to a cached `.msi` (or a single `.dll`/`.exe`) copied out of the VM. Report-only by default; `--write` writes a `.fixed` copy.
- `docs/step-by-step.md`: step-by-step guide for running the fix and the uninstall inside Windows.
- `docs/choosing.md`: comparison of uninstalling VMware Tools before the migration with fixing and uninstalling it after.
- `docs/running.md`: reference for all script options, running from the KVM or Proxmox host through the QEMU guest agent, and the offline path with `vmtfix.py`.
- `docs/the-vmware-backdoor.md`: root-cause write-up.
- `examples/backdoor-poc.ps1`: proof of concept that reads host information through the backdoor as an unprivileged user, on VMware only.

### Tested

- End to end on KVM: Windows Server 2019 with VMware Tools 11.3.5 and 13.1.10, inside the guest and from the KVM host through the QEMU guest agent as SYSTEM with no guest login (uninstall exit code 3010).
- No regressions: Windows Server 2016, 2022 and 2025 (fix applied, uninstall completed).
- Analysed and emulated: VMware Tools 10.3.5, 10.3.10, 12.0.0, 12.1.5, 12.5.6 and 13.1.10.
