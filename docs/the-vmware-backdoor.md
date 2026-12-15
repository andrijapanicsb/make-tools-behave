# The VMware "backdoor"

"Backdoor" is a loaded word. In this case it is the actual name of the mechanism, but it does not mean a hidden way to bypass security. This page explains what it is, why it crashes the uninstaller off VMware, and how the fix works.

## It is a real mechanism, and "backdoor" is its actual name

VMware's own engineers named it. The open-source VMware Tools (open-vm-tools) has files and functions called exactly
this: `backdoor.c`, `Backdoor_InOut`, `Backdoor_HbIn`. "Backdoor" is the established term.

Here "backdoor" means a **private service channel between the guest and the hypervisor**, not a secret way to bypass a
login. It is a designed, intentional channel. The guest sends a request through it, and on VMware the hypervisor
answers.

## How a backdoor call works

The guest loads three values into CPU registers and executes one I/O instruction:

- **EAX = 0x564D5868**: the ASCII string "**VMXh**" (V, M, X, h). A magic value that identifies the request.
- **DX = 0x5658**: the I/O port, ASCII "**VX**".
- **ECX = a command**: for example `0x0A` = "which VMware version am I on?", `0x1E` = "open an RPC channel".
- Then: **`in eax, dx`**, a read from that port.

On VMware, the hypervisor intercepts port 0x5658. It sees the "VMXh" value, recognises a backdoor request rather than
real hardware I/O, and answers in the registers (version, RPC data, and so on). A higher-bandwidth variant on port
0x5659 ("VY") uses `rep ins`/`rep outs` for bulk transfer (the GuestRPC channel). VMware Tools uses this channel for
most host-related functions: time sync, copy and paste, shutdown notifications, reading VMX settings, and the heartbeat
that vCenter shows.

## Why it crashes off VMware, and why that is the bug

`in` and `out` are **privileged instructions**. A normal user-mode (ring 3) program is not allowed to access I/O ports.
On real hardware the CPU sees a ring 3 program attempting I/O and raises a fault. Windows reports **0xC0000096,
STATUS_PRIVILEGED_INSTRUCTION**, and the program ends, unless it handles that exception.

On VMware it does not fault, because the hypervisor deliberately allows that port access from user mode and answers. On
the KVM hosts where I tested, nothing answered and the instruction faulted, as it does on real hardware. I have not
tested Hyper-V or other hypervisors.

The bug is that VMware's uninstaller code makes this call with no exception handler around it. So the fault does not
come back as "no answer". It ends the helper process that runs the custom action (a VMware step in the Windows Installer
sequence).

### Which call crashes depends on the Tools version

Seen live on Windows Server 2019 on KVM. The custom action and the fault offset come from the Application event log
(event 1000: `MsiExec.exe`, module `MSI*.tmp`, exception code `0xc0000096`). The backdoor command comes from the
registers in a crash dump for 11.3.5, and from the disassembly at the same fault offset for the other three versions.

| VMware Tools | Custom action | Fault offset in the DLL | Backdoor command (`ECX`) | What the call does |
|---|---|---|---|---|
| 11.3.5 | `VM_LogStart` | `0xeff2f` | `0x1E`: open a GuestRPC channel | First step of a request to the host for its log setting (`guest.log.state`) |
| 12.0.0 | `VM_LogStart` | `0x1022af` | `0x1E`: open a GuestRPC channel | Same as 11.3.5 |
| 12.5.6 | `VM_CheckRequirements` | `0xfe6ef` | `0x0A`: GETVERSION | Asks which VMware version it runs on: the **"am I on VMware?"** check itself |
| 13.1.10 | `VM_CheckRequirements` | `0xffc8f` | `0x0A`: GETVERSION | Same as 12.5.6 |

In 12.5.6 and 13.1.10, the check that decides whether it is safe to talk to VMware is itself the unsafe operation. It
faults instead of returning "no". In 11.3.5 and 12.0.0 the crash comes earlier, in the logging step, before that check
runs.

If your event log shows this crash at one of these offsets, with the matching Tools version, it is the same bug. Other
Tools versions have other offsets.

### VMware knew how to make the call safely

A safe check exists: `CPUID` leaf `0x40000000` returns the string "VMwareVMware" and never faults. VMware's own code
has a function, `VmCheck_IsVirtualWorld`, that runs the CPUID check first, inside a guard. The crashing paths do not use
it; they call the raw backdoor directly, without a guard.

The exception tables in the DLLs show which calls VMware protected. Each of these versions guards one of the two custom
actions, but not the other. This comes from static analysis (reading the DLLs without running them), and it matches
the crashes seen live:

| VMware Tools | `VM_LogStart` | `VM_CheckRequirements` |
|---|---|---|
| 11.3.5, 12.0.0 | ❌ no guard: goes straight to the host log query | ✅ probes inside a guard that catches CPU faults |
| 12.5.6, 13.1.10 | ✅ probes inside a guard first, and skips host logging off VMware | ❌ no guard around the version query |

In the decompiled 13.1.10 code, `VM_CheckRequirements` skips the careful check during a removal. It logs "Inside a VM or
possibly uninstalling from outside of a VM." and then makes the unguarded version query.

### Why the removal failed only on Windows Server 2019 in my tests

Seen live: on Windows Server 2019, Windows Installer turns the crashed custom action into error 1603 and cancels the
removal. On Windows Server 2016, 2022 and 2025, the same crash is in the Application event log, but Windows Installer
counts the step as done and the removal completes. I have not traced the reason inside Windows. It does not change the
fix.

## Is it a security backdoor?

Not in the malicious sense. It is by design, initiated by the guest and serviced by the host (the guest can only ask;
the host decides what to answer). There are two caveats:

- Malware uses it as a **VM-detection technique**: "try the VMXh request; if something answers, this is a VMware VM."
  This is a well-known use.
- Over the years, **bugs in how the host handled backdoor and RPC commands have led to VM-escape CVEs**. The channel is
  therefore security-relevant, and hardened environments sometimes disable parts of it. The channel itself is
  intentional, not a planted exploit.

## The CVEs

The guest-to-host channel has a public record of vulnerabilities. A selection, grouped by how directly they involve
the backdoor and RPC command handling (primary sources only):

**Backdoor and RPC command-handling bugs**

- **CVE-2012-1516**: the host VMX process mishandles RPC commands (ESX/ESXi 3.5-4.1): a guest user can cause a denial
  of service or possibly host code execution (VMSA-2012-0009). <https://nvd.nist.gov/vuln/detail/CVE-2012-1516>
- **CVE-2012-1517**: uninitialized memory in the VMware *backdoor interface* itself (`ghi.guest.trashFolder.state`).
  Same advisory. The advisory describes a full escape as possible but not publicly demonstrated.
  <https://nvd.nist.gov/vuln/detail/CVE-2012-1517>

**Demonstrated guest-to-host code execution over RPC-based features (drag-and-drop and copy-paste use the same channel)**

- **CVE-2017-4901**: drag-and-drop out-of-bounds write, guest-to-host code execution, CVSS 9.9 (VMSA-2017-0005,
  demonstrated at Pwn2Own 2017). <https://nvd.nist.gov/vuln/detail/CVE-2017-4901>
- **CVE-2017-4905**: uninitialized read in the backdoor callback handler (same advisory family).
- **CVE-2016-7461**: drag-and-drop/copy-paste RPC flaw; a full guest-to-host patch analysis was published.

**Recent: exploited in the wild (2025)**

VMSA-2025-0004 (March 2025): three guest-to-hypervisor zero-days, exploited in the wild, one later used in ransomware.

- **CVE-2025-22224**: TOCTOU leading to an out-of-bounds write, code execution as the VMX host process, CVSS 9.3.
- **CVE-2025-22225**: arbitrary kernel write leading to a sandbox escape (confirmed in ransomware activity).
- **CVE-2025-22226**: HGFS information leak of VMX process memory.
  <https://nvd.nist.gov/vuln/detail/CVE-2025-22224>

Note: CVE-2025-22224 and CVE-2025-22225 are VMCI and kernel-write bugs rather than bugs in the legacy backdoor port
specifically. They belong to the same class: the guest reaching into the host over a guest-host channel. The 2012 and
2017 entries are the backdoor and RPC-handler bugs. The conclusion is the same: this channel is security-relevant,
which is why hardened environments restrict parts of it. The channel is intentional; the bugs in how the host handled
it were not.

## What the disassembly shows

In the disassembly, the crashing stub loads EAX="VMXh", DX=0x5658, ECX=command, and executes `in eax,dx`. For Tools
13.1.10 the failing call is ECX=`0x0A` (GETVERSION, "am I on VMware?"). For 11.3.5 it is ECX=`0x1E`, which opens a
GuestRPC channel to the host, as part of a request for the host's log setting. The fix replaces the `in` and the
instruction before it with code of the same total length that returns 0xFFFFFFFF. The guest then gets the same answer a non-VMware machine gives
("no VMware here"), and VMware's own "not on VMware" path runs instead of crashing. The exact bytes for each kind of
site are in the [README](../README.md#what-the-fix-changes).

## How the scripts choose what to change

An MSI file is an OLE compound file: a small file system inside one file. Each embedded file in it is a **stream**. The
custom-action DLLs are streams. Both scripts, `Fix-VMwareToolsUninstall.ps1` and `vmtfix.py`, use the same rules:

1. They read every stream at or above the compound file's mini-stream cutoff (normally 4,096 bytes). Smaller streams
   are stored separately (in the "mini stream") and are not scanned.
2. They keep only streams that start with `MZ`, the mark of a Windows program (PE image).
3. They skip native images (PE subsystem 1), which is how kernel drivers are built.
4. They search only the sections marked as executable code for the byte patterns of the four kinds of site.
5. They map each match back to its position in the MSI file and change those bytes in place. The MSI tables, the order
   of the uninstall steps and the file size stay the same.

The PowerShell script finds the cached MSI of the installed VMware Tools, keeps a backup, and changes the file in place.
`vmtfix.py` only reports, unless you add `--write`. Then it writes a separate `FILE.fixed` and leaves the original as it
is. For a single EXE or DLL, it also lists any backdoor-like instruction left after the patch (`LEFT`), and with
`--write` it recomputes the PE header checksum. For the same MSI, both scripts give byte-identical results: I checked
this on the 11.3.5 and 13.1.10 packages (equal SHA-256).

**Limits of this method:**

- A pattern match finds a sequence of bytes. It does not prove what the code does in every release.
- There is no allow-list. Every embedded program with a match is patched, whatever its name or build. The DLL names in
  this documentation describe the packages I examined.
- If no pattern matches, the PowerShell script logs `nothing to patch (already fixed, or no VMware custom-action DLLs)`.
  After an earlier patch run, that is expected. On a first run, it means the patterns do not fit this build. Do not
  assume that the file is already fixed. In my tests, `Get-AuthenticodeSignature` showed `Valid` for an unpatched
  VMware Tools MSI and `HashMismatch` for a patched one.

**How I checked the patterns** (static analysis and emulation, not live tests):

- In the custom-action DLLs I examined (29 distinct files), a disassembler listed 3 to 5 real I/O instructions per DLL
  before the patch, and none after it.
- For the four versions with a live crash, an emulator run of VMware's own functions stopped at the same offset as the
  live crash. The patched functions returned without any I/O instruction.
