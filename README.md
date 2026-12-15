# make-tools-behave

**In short:** after a Windows VM moves from VMware to another hypervisor, the VMware Tools uninstaller can crash, and on Windows Server 2019 the removal then fails with error `1603`. The scripts in this repository change a few bytes in the copy of the Tools installer that Windows keeps on the VM, so that VMware's own uninstall runs to the end.

**[Step-by-step guide](docs/step-by-step.md)** · [Reference for all run paths](docs/running.md) · [Which approach should I use?](docs/choosing.md) · [Root cause](docs/the-vmware-backdoor.md) · [Test results](#tested)

## Why it matters

A typical case: you migrate a Windows Server 2019 VM from VMware to Proxmox. It boots, and storage and network work. Now VMware Tools has to go, because its services and drivers have no VMware host to talk to. You run the uninstall, or your migration tool runs it at the first boot. It stops with error `1603`, and VMware Tools stays installed. The Application event log shows `MsiExec.exe` crashing with exception `0xc0000096` (the program ran a CPU instruction that it is not allowed to run).

It is harder when you cannot log in to the VM. A service provider who migrates VMs that belong to customers often has no guest password at all ([issue 1](https://github.com/andrijapanicsb/make-tools-behave/issues/1) describes this case). On KVM and Proxmox, the fix and the uninstall can run from the host through the QEMU guest agent (a service inside the VM that the host can send commands to). The agent runs them as SYSTEM, the built-in Windows account with full rights, so no guest login is needed.

On Windows Server 2016, 2022 and 2025 I saw the same crash in the logs, but there the removal completed.

> [!NOTE]
> [Error `1603`](https://learn.microsoft.com/en-us/windows/win32/msi/error-codes) is the general "fatal error" code of Windows Installer. Many different problems end with it. This repository fixes one of them: a crash with exception `0xc0000096` in a VMware step of the uninstall. [Does this apply to my VM?](#does-this-apply-to-my-vm) shows how to tell.

## How the uninstall works, and where it breaks

The uninstall involves these parts:

| Part | What it is |
|---|---|
| **Windows Installer** (`msiexec.exe`) | The Windows service that installs and removes `.msi` packages. |
| **Cached MSI** | When VMware Tools was installed, Windows kept a copy of its installer package in `C:\Windows\Installer\`, with a random name such as `1a2b3c.msi`. The uninstall runs from this copy. The product's `LocalPackage` registry value holds its path. |
| **Custom action** | A step that VMware added to the standard Windows Installer sequence. Two of them matter here: `VM_LogStart` (prepares VMware's installer logging) and `VM_CheckRequirements` (checks the environment). |
| **Custom-action DLL** | The code that runs a custom action. VMware stores it inside the cached MSI as embedded files (streams): `_toolsinstutil.dll` and `_instutils.dll`, in 64-bit and 32-bit builds. The packages I tested hold 8 such copies. Windows Installer unpacks one to a temporary `MSI*.tmp` file and runs it in a helper `MsiExec.exe` process. |
| **VMware backdoor** | VMware's own name for a private channel between the guest and the VMware hypervisor. The code puts a magic value and a command number in CPU registers and runs one I/O instruction, `in eax, dx`, on port `0x5658`. On VMware the hypervisor answers. [How it works](docs/the-vmware-backdoor.md). |
| **`0xC0000096`** | `STATUS_PRIVILEGED_INSTRUCTION`: the Windows exception code for a normal (user-mode) program that runs an instruction it is not allowed to run. |

**Where it breaks.** VMware's custom-action code calls the backdoor with no exception handler around the call. In my tests on KVM, nothing answered the instruction. The CPU refused it, Windows raised `0xC0000096`, and the helper process crashed. Which call crashed depended on the Tools version:

| VMware Tools (seen live) | Custom action that crashed | What the crashing call does |
|---|---|---|
| 11.3.5, 12.0.0 | `VM_LogStart` | Opens a GuestRPC channel to the host (backdoor command `0x1E`), as part of a request for the host's log setting. |
| 12.5.6, 13.1.10 | `VM_CheckRequirements` | Asks the hypervisor for its VMware version (backdoor command `0x0A`, GETVERSION). This is the "am I on VMware?" check itself. |

What Windows did after the crash depended on the Windows version:

| Windows Server (seen live) | After the crash |
|---|---|
| 2019 | Windows Installer turned the crash into error `1603` and cancelled the removal. VMware Tools stayed installed. |
| 2016, 2022, 2025 | Windows Installer counted the crashed step as done, and the removal completed. The crash was visible only in the event log. |

I have not traced why only Server 2019 behaves like this. More detail, with the crash offsets and the disassembly: [docs/the-vmware-backdoor.md](docs/the-vmware-backdoor.md).

![VMware's uninstaller talks to the hypervisor with one privileged instruction; in newer Tools versions this is the "am I on VMware?" check itself. On VMware the hypervisor answers. On KVM with default settings nothing answers, the uninstaller crashes, and on Windows Server 2019 the removal fails with 1603. The fix turns that instruction into a "nobody home" answer, and the removal completes.](docs/img/vmware-backdoor-terminal.png)

## Does this apply to my VM?

| What you see | What it means | What to do |
|---|---|---|
| ✅ The uninstall works, and the Application log shows no `MsiExec.exe` crash | You are not affected. | Nothing. You do not need the fix. |
| ❌ The removal fails with `1603`, and the Application log has event 1000 for `MsiExec.exe`, module `MSI*.tmp`, exception code `0xc0000096` | This bug. | Use the fix: [step-by-step guide](docs/step-by-step.md). |
| ⚠️ The removal completes, but the Application log shows the same `MsiExec.exe` crash | This bug, on a Windows version that counts the crashed step as done. | The fix is optional. I have not checked what the crashed steps leave behind. |
| The removal fails with `1603`, but there is no `0xc0000096` crash | A different problem. | The fix will probably not help. Find the first `Return value 3` in the uninstall log. |
| The fix script reports `cached MSI package not found` | Windows no longer has the cached MSI. | The fix needs that file, so it cannot help here. |
| The VM still runs on VMware | On VMware the uninstall works. | Read [Which approach should I use?](docs/choosing.md) before you migrate. |

The commands to read the uninstall log and the event log are in the [step-by-step guide](docs/step-by-step.md#if-something-goes-wrong).

## Which approach should I use?

There are two ways to deal with VMware Tools during a migration. Neither is perfect.

- **A. Uninstall VMware Tools on VMware, before migrating.** This is the common advice and the simplest. But it changes the source VM. If the migration has to be rolled back, the VM must boot on VMware again without the Tools drivers it was using (PVSCSI storage, VMXNET3 network). It can then fail to boot or come up without network, and you need a snapshot, a backup, or a Tools reinstall to recover.
- **B. Migrate first, then fix and uninstall Tools on the target (this repository).** The source VM stays untouched, so a rollback stays clean. The downsides: an extra step on the target, it edits a signed VMware file, and it needs Administrator or SYSTEM rights in the guest (or the QEMU guest agent).

The full comparison, and other approaches I know of, are in [docs/choosing.md](docs/choosing.md).

## Tested

**Legend:** ✅ removal completed, no `MsiExec.exe` crash · ❌ removal failed · ⚠️ removal completed, but a VMware custom action crashed · ➖ not tested

All live tests ran on KVM with its default settings, on Windows VMs migrated from VMware. By default KVM does not answer VMware’s backdoor.

| Windows Server | VMware Tools | Without the fix | With the fix |
|---|---|---|---|
| 2019 | 11.3.5 | ❌ `1603`, crash in `VM_LogStart` | ✅ exit `3010` |
| 2019 | 12.0.0 | ❌ `1603`, crash in `VM_LogStart` | ➖ |
| 2019 | 12.5.6 | ❌ `1603`, crash in `VM_CheckRequirements` | ➖ |
| 2019 | 13.1.10 | ❌ `1603`, crash in `VM_CheckRequirements` | ✅ exit `3010` |
| 2016 | 11.3.5 | ⚠️ completed, crash in the log | ✅ exit `3010` |
| 2022 Core | 11.3.5 | ⚠️ completed, crash in the log | ✅ completed |
| 2022 Core | 13.1.10 | ⚠️ exit `0`, the same crash twice | ➖ |
| 2025 | 11.3.5 | ⚠️ exit `3010`, crash in the log | ✅ completed |

Exit code `3010` means success, with a reboot needed to finish.

**How the fix was run.** For Server 2019 with Tools 11.3.5, once from the KVM host through the QEMU guest agent, as SYSTEM, with no guest login. In that VM the removal at the first boot had failed with `1603`. After the fix, the same removal exited with `3010`. In the other "with the fix" rows, I ran the script inside the guest just before the migration, and the removal ran on KVM at the first boot.

**What "completed" was checked against.** In every row with the fix, `MsiExec.exe` did not crash, and VMware Tools was gone afterwards: no `VMTools` service, no program folder, no Programs and Features entry. The full uninstall logs (kept for every row with the fix except Server 2016) also show that `VM_LogStart` and `VM_CheckRequirements` returned success, and one more crash: the VMware step `UninstallPlugin` runs the installed program `cblauncher.exe`, which ended with the same exception (`returned actual error code -1073741674`, which is `0xC0000096`). The package tells Windows Installer to ignore that step's result, so the removal was not affected. The default fix does not patch installed programs.

**Reported by a user, not tested by me.** Server 2025 with Tools 12.5.1, on Proxmox, through the QEMU guest agent with no guest login: the script patched 8 DLL streams, 33 sites, 106 bytes, and the uninstall exited with `3010` ([issue 1](https://github.com/andrijapanicsb/make-tools-behave/issues/1)). The report has no run without the fix.

**Static analysis and emulation only, not tested live.** Static analysis means reading the DLLs without running them. Emulation means running VMware's functions in a CPU emulator.

- 12.1.5: static analysis puts the crash in `VM_LogStart`, as in 11.3.5.
- 10.3.5 and 10.3.10: the patch patterns match. Not tested live yet, so I make no claim about whether their removal fails off VMware.

**Not tested:**

- Any VMware Tools version not in the table above. The versions under "Static analysis and emulation only" were not run live.
- Windows versions other than Windows Server 2016, 2019, 2022 and 2025. No 32-bit Windows.
- Hyper-V, other hypervisors, and physical machines.
- The `-InstalledFiles` option.
- Patching the package on VMware and then keeping the VM on VMware, for example after a cancelled migration.
- The offline path with `vmtfix.py` on a real migration.
- A full audit of what the removal leaves behind (driver packages, devices, registry), with or without the fix.
- Guests with a policy that enforces valid signatures (for example AppLocker or Windows Defender Application Control).

Which run paths and commands were part of these tests: [docs/running.md](docs/running.md#tested).

**What's next: applied insanity.** I am now testing every Windows release of VMware Tools I could get: more than 50 versions, from 10.0 to 13.1.10, each from a clean install. First on Windows Server 2019, where the removal fails. After that, as time allows, other Windows Server versions and possibly Windows 10 and 11. Results will be added here as they come in.

## Quick start inside Windows

> [!IMPORTANT]
> Take a snapshot or backup of the VM first. Try one VM before you do many.

The commands assume that the release is extracted to `C:\vmtools-fix\` ([step 2 of the guide](docs/step-by-step.md#step-2-put-the-script-on-the-vm)). Run them in PowerShell as Administrator.

1. **Test run.** It reports what would change. It changes no file except its own log.

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File C:\vmtools-fix\scripts\Fix-VMwareToolsUninstall.ps1 -DryRun
   ```

   Check the `product:` line (Tools version and cached MSI) and that the `MSI` line ends with `found (dry run)`.
2. **Fix.** The script keeps a backup of the cached MSI, then patches it in place.

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File C:\vmtools-fix\scripts\Fix-VMwareToolsUninstall.ps1
   ```

   The `MSI` line must end with `patched`. The script exits with code 0 also when it could not patch a file, so read its output, not its exit code.
3. **Uninstall** VMware Tools in the normal way, with its product code:

   ```powershell
   msiexec /x '{PRODUCT-CODE}' /quiet /norestart REBOOT=ReallySuppress /l*v C:\Windows\Temp\vmtools-uninstall.log | Out-Null; $LASTEXITCODE
   ```

   Keep the quotes around the product code: without them, PowerShell reads `{...}` as a script block and `msiexec` never gets the code. `| Out-Null` makes PowerShell wait until the uninstall has finished; `$LASTEXITCODE` then prints its exit code.

   Exit code `0` or `3010` means success.
4. **Reboot** and check that VMware Tools is gone.

The [step-by-step guide](docs/step-by-step.md) has every command, the expected output, and what to do if something goes wrong. To do all of this from a KVM or Proxmox host without a guest login, see [docs/running.md, section 2](docs/running.md#2-from-the-kvm-or-proxmox-host-qemu-guest-agent).

## What the fix changes

The fix finds the backdoor I/O instructions in the custom-action code by their byte patterns. It replaces each one, in place and with the same length, with code that gives the answer of a machine without the backdoor: `EAX = 0xFFFFFFFF` (all ones), or a "failed" status for the high-bandwidth calls. VMware's callers already read that as "not on VMware" or "RPC failed", so VMware's own fallback code runs. No VMware logic is removed, and the order of the uninstall steps does not change.

| Site | Before | After |
|---|---|---|
| Standard backdoor call, x64 (`Backdoor_InOut`) | `mov rax, [rax]` ; `in eax, dx` (`48 8B 00 ED`) | `or eax, -1` ; `nop` (`83 C8 FF 90`) |
| Standard backdoor call, x86 | `mov eax, [eax]` ; `in eax, dx` (`8B 00 ED`) | `or eax, -1` (`83 C8 FF`) |
| High-bandwidth transfer, port `0x5659` (`Backdoor_HbIn`, `Backdoor_HbOut`) | `rep insb` / `rep outsb` (`F3 6C` / `F3 6E`) | `xor ebx, ebx` (`31 DB`): status "failed" |
| Inline version probe | `mov dx, 0x5658` ; `in eax, dx` (`66 BA 58 56 ED`) | `or eax, -1` ; 2-byte `nop` (`83 C8 FF 66 90`) |

- Each site changes 2 to 5 bytes. In the packages I tested live, that was 38 sites and 132 bytes (Tools 11.3.5) and 33 sites and 106 bytes (13.1.10).
- **Which file changes.** By default only the cached MSI in `C:\Windows\Installer\`. Nothing under `Program Files`, and no running service, unless you ask for that with `-InstalledFiles`.
- **Kernel drivers (`.sys`) are never touched.** Both scripts skip any program image marked as native (PE subsystem 1), which is how kernel drivers are built. The VMXNET3, PVSCSI and memory-control driver files stay as they are.
- **Signature.** After the fix, `Get-AuthenticodeSignature` reports the cached MSI as `HashMismatch` instead of `Valid`. Any signature on the patched DLLs inside it no longer matches either. In all my tests, Windows Installer still used the package for the removal.
- **How the scripts find the sites.** They search the executable code of every embedded Windows program in the MSI for the byte patterns in the table above. They do not select by DLL name or by a list of known builds. A different Tools build can give other matches, or none. [The matching rules and their limits](docs/the-vmware-backdoor.md#how-the-scripts-choose-what-to-change).

## Scope and safety

**Facts about the scripts** (from their code):

- **It patches your own installed copy.** This repository contains no VMware code or binaries. You run it against the Tools package that is already on your machine.
- **A backup is kept** of every changed file, as `<name>.orig` in `C:\Windows\Temp\vmtools-uninstall-fix-backup\`, unless you use `-NoBackup`. An existing backup is never overwritten. [How to undo](docs/running.md#undo).
- **It is safe to run again.** A second run finds nothing left to patch and changes nothing.
- **The exit code does not tell you if it worked.** The PowerShell script exits with code 0 also when it could not patch a file. In automation, check its output or log for the `patched` and `done:` lines, or `ERROR`.

**Possible risks, not seen in my tests:**

> [!WARNING]
> A policy that enforces valid signatures (for example AppLocker or Windows Defender Application Control rules for installer packages or DLLs) could block the patched package, and the uninstall would then fail. Security or inventory tools that check signatures may report the changed file. I have not tested either case.

- It is a community fix, not a procedure supported by VMware.
- Removing VMware Tools before you migrate is also a valid approach, with its own trade-offs. See [docs/choosing.md](docs/choosing.md).

## Proof of concept: the backdoor from an unprivileged user

[`examples/backdoor-poc.ps1`](examples/backdoor-poc.ps1) is a small, self-contained demo. Run as an ordinary, non-admin user inside a Windows guest on VMware, it calls the backdoor with a single instruction and reads facts that the host provides about the VM (that it is on VMware, the product version, the host CPU speed).

It is not a VM escape: the guest can only ask, and the hypervisor decides what to answer. It is safe to run on any 64-bit Windows. It uses the non-faulting `CPUID` check first and only calls the backdoor when it is actually on VMware. Off VMware it prints a note instead of crashing. That `CPUID` check is the guard that is missing in front of the calls that crash VMware's uninstaller.

## Contents

| File | What it is |
|---|---|
| [docs/step-by-step.md](docs/step-by-step.md) | Step-by-step guide: the fix and the uninstall inside Windows, from the beginning. |
| [docs/running.md](docs/running.md) | Reference: all script options, running from the KVM or Proxmox host through the QEMU guest agent, and the offline path with `vmtfix.py`. |
| [docs/choosing.md](docs/choosing.md) | Uninstall before the migration, or fix and uninstall after it. Other approaches. |
| [docs/the-vmware-backdoor.md](docs/the-vmware-backdoor.md) | Root cause: the backdoor, the crash, and how the scripts choose what to change. |
| [scripts/Fix-VMwareToolsUninstall.ps1](scripts/Fix-VMwareToolsUninstall.ps1) | The fix, in PowerShell. Runs inside Windows as Administrator or SYSTEM. |
| [scripts/vmtfix.py](scripts/vmtfix.py) | The same fix in Python 3, for a cached `.msi` copied out of the VM. |
| [examples/backdoor-poc.ps1](examples/backdoor-poc.ps1) | Backdoor proof of concept. |
| [CHANGELOG.md](CHANGELOG.md) | Changes per release. |

## License

[MIT](LICENSE). Keep the copyright notice. There is no warranty: this tool edits binaries, so test it on a copy first.
