# Running the fix: reference

This page is the reference for all ways to run the fix. If you are working inside Windows and have not done this before, use the [step-by-step guide](step-by-step.md) instead.

## What the fix changes

**One file.** When VMware Tools was installed, Windows kept a copy of its installer package in `C:\Windows\Installer\` (a file with a random name such as `1a2b3c.msi`). This is the **cached MSI**. Its path is in the `LocalPackage` value of the VMware Tools product registration. The uninstall runs from that cached package.

During the uninstall, Windows Installer runs VMware's own steps, called **custom actions**. Their code is in DLLs that are embedded in the cached MSI, and the crashing code is in those DLLs. The fix changes a few bytes in those DLLs, inside that one `.msi` file. By default nothing else on the system is changed. The PowerShell script also writes its own log and, unless you turn it off, a backup of the original file. The [README](../README.md#how-the-uninstall-works-and-where-it-breaks) explains each part.

| Script | Use it when | What it does |
|---|---|---|
| [`scripts/Fix-VMwareToolsUninstall.ps1`](../scripts/Fix-VMwareToolsUninstall.ps1) | The VM is running Windows (the normal case). Run inside the guest (section 1) or from the KVM or Proxmox host through the QEMU guest agent (section 2). | Finds the cached VMware Tools `.msi` and fixes it in place, keeping a backup. |
| [`scripts/vmtfix.py`](../scripts/vmtfix.py) | Optional. You cannot or do not want to run anything inside Windows. | The same fix, run with Python 3 on a copy of that `.msi` file taken out of the VM (section 3). |

Both make the same change: each VMware backdoor instruction is replaced with one of the same length that returns what a non-VMware machine returns, so VMware's own "not on VMware" code path runs. Kernel drivers (`.sys`) are never touched. The [README](../README.md#what-the-fix-changes) shows the exact bytes. [How the scripts choose what to change](the-vmware-backdoor.md#how-the-scripts-choose-what-to-change) explains the matching rules and their limits.

Take a snapshot or clone of the VM before you start. Test one VM before a fleet.

---

## 1. Inside the guest

The full walkthrough, with expected output, is in the [step-by-step guide](step-by-step.md). In short, in an elevated PowerShell window, run the numbered steps one at a time. Check the output of each step before you run the next one. Stop if step 3 shows no VMware Tools entry, or more than one.

```powershell
# 1. Report what would change. The cached MSI is not changed; only the script's log is written.
powershell -NoProfile -ExecutionPolicy Bypass -File C:\vmtools-fix\scripts\Fix-VMwareToolsUninstall.ps1 -DryRun

# 2. Patch the cached VMware Tools MSI. A backup is kept.
powershell -NoProfile -ExecutionPolicy Bypass -File C:\vmtools-fix\scripts\Fix-VMwareToolsUninstall.ps1

# 3. Find the VMware Tools product code.
$tools = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                          'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' |
         Where-Object DisplayName -eq 'VMware Tools'
$tools | Select-Object DisplayVersion, PSChildName

# 4. Uninstall.
$p = Start-Process msiexec.exe -Wait -PassThru -ArgumentList "/x $($tools.PSChildName) /quiet /norestart REBOOT=ReallySuppress /l*v C:\Windows\Temp\vmtools-uninstall.log"
$p.ExitCode
```

Expected results:

- Step 1 logs a `product:` line with the Tools version and the cached package, and an `MSI` line ending in `found (dry run)`.
- Step 2 logs one line per patched package, for example `MSI  C:\Windows\Installer\1a2b3c.msi: <n> DLL stream(s), <n> site(s), <n> byte(s) patched`, and ends with `done: 1 file(s) changed, <n> site(s)`.
- Running step 2 a second time reports `nothing to patch (already fixed, or no VMware custom-action DLLs)`. It is safe to repeat.
- If you see that same `nothing to patch` message on the **first** run, the patterns did not match this build. Do not assume that the file is already fixed. See [the limits of the matching rules](the-vmware-backdoor.md#how-the-scripts-choose-what-to-change).
- The uninstall exits with **0** or **3010** (3010 means success, reboot required). Reboot when it suits you.
- If VMware Tools is not installed, the script says so and exits without changing anything.

The script exits with code 0 whenever it reaches its end: also when it could not patch a file, and also when it found nothing to patch. In automation, check its output or log for the `patched` and `done:` lines (or `ERROR`), not its exit code.

### Reading the patch report

The `MSI` line of the PowerShell script counts three things:

| Field | What it counts |
|---|---|
| `DLL stream(s)` | Embedded program copies in the MSI with at least one match. The same DLL is stored more than once (per custom action and per architecture). |
| `site(s)` | Places in the program code where one of the patterns starts. Each place is one instruction to replace. |
| `byte(s)` | The total number of bytes written (or, in a dry run, that would be written) over all sites. |

The packages in my live tests gave `8 DLL stream(s), 38 site(s), 132 byte(s)` (Tools 11.3.5) and `8 DLL stream(s), 33 site(s), 106 byte(s)` (Tools 13.1.10). The user in [issue 1](https://github.com/andrijapanicsb/make-tools-behave/issues/1) reported `8 DLL stream(s), 33 site(s), 106 byte(s)` for Tools 12.5.1. Other versions can give other counts.

`vmtfix.py` reports differently. Its first line gives `PE streams` (every embedded program it read, also those without a match) and `patched sites`. Then it prints one line per embedded program, with its own site count. In report mode, `patched sites` means the sites that would be patched.

### Options

| Option | What it does |
|---|---|
| `-DryRun` | Report only. No target file is changed. The script still appends to its log. |
| `-InstalledFiles` | Also patch the user-mode EXE and DLL files in the VMware Tools program folder. Not needed for the uninstall. Useful only if you keep Tools installed on the new platform for a while and want its user-mode helpers to stop crashing. Not tested live. |
| `-Path <file>[,<file>]` | Patch these MSI, EXE or DLL files instead of finding the installed package. See the note below. |
| `-NoBackup` | Do not keep backups. Not recommended. |
| `-BackupDir <dir>` | Where backups go. Default: `C:\Windows\Temp\vmtools-uninstall-fix-backup` |
| `-LogPath <file>` | Log file. Default: `C:\Windows\Temp\vmtools-uninstall-fix.log`. New runs are appended. |

The script needs Administrator or SYSTEM rights.

**Note on `-Path` with more than one file.** With `powershell -File ... -Path a.msi,b.msi`, PowerShell passes `a.msi,b.msi` as one file name, and the script reports an error for it. With `-File`, give one file per run. A comma-separated list works when PowerShell itself reads the command line, for example:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "& 'C:\vmtools-fix\scripts\Fix-VMwareToolsUninstall.ps1' -Path C:\temp\a.msi,C:\temp\b.msi"
```

### Undo

Before a file is changed, it is copied to the backup folder as `<name>.orig`. If a backup with that name already exists, the script keeps it and does not copy again, so the backup holds the file as it was before the first patch run. To undo, copy it back over the patched file, for example:

```powershell
Copy-Item C:\Windows\Temp\vmtools-uninstall-fix-backup\1a2b3c.msi.orig C:\Windows\Installer\1a2b3c.msi -Force
```

To check that a backup is an unchanged VMware package before you restore it, run `Get-AuthenticodeSignature` on it. In my tests, the original VMware Tools MSI showed `Valid`, and the patched one showed `HashMismatch`.

Undo only matters before the uninstall. It puts back the original cached package. It does not reverse an uninstall that has already run, fully or in part. For that, use the snapshot or backup of the VM.

---

## 2. From the KVM or Proxmox host (QEMU guest agent)

If the VM runs on KVM and has the QEMU guest agent (`qemu-ga`) installed and running, everything in section 1 can be done from the host. Many migration tools install the agent during conversion. The agent runs as SYSTEM and needs no guest credentials. The VMware Tools uninstaller does not stop it, so it remains available for the whole job.

> [!WARNING]
> **Security note.** By default the QEMU guest agent gives the host full SYSTEM access to a Windows guest (root on Linux): it can read and write any file and run any program. That is what makes this section work. Use it only on VMs that you are allowed to administer. Once the migration work is done, consider locking the agent down to the commands you actually need, with an allow list (`--allow-rpcs`, or `--block-rpcs` for a block list, on the command line or in its configuration file).

### libvirt (`virsh`)

```bash
VM=my-windows-vm
GUEST_PS1='C:\\Windows\\Temp\\Fix-VMwareToolsUninstall.ps1'

# copy the script into the guest
H=$(virsh qemu-agent-command "$VM" "{\"execute\":\"guest-file-open\",\"arguments\":{\"path\":\"$GUEST_PS1\",\"mode\":\"wb\"}}" | grep -o '[0-9]\+')
virsh qemu-agent-command "$VM" "{\"execute\":\"guest-file-write\",\"arguments\":{\"handle\":$H,\"buf-b64\":\"$(base64 -w0 scripts/Fix-VMwareToolsUninstall.ps1)\"}}"
virsh qemu-agent-command "$VM" "{\"execute\":\"guest-file-close\",\"arguments\":{\"handle\":$H}}"

# run it as SYSTEM (returns a pid)
virsh qemu-agent-command "$VM" "{\"execute\":\"guest-exec\",\"arguments\":{\"path\":\"powershell.exe\",\"arg\":[\"-NoProfile\",\"-ExecutionPolicy\",\"Bypass\",\"-File\",\"$GUEST_PS1\"],\"capture-output\":true}}"

# read the result (repeat until "exited":true); out-data is base64
virsh qemu-agent-command "$VM" '{"execute":"guest-exec-status","arguments":{"pid":1234}}'
```

Add `-DryRun` to the `arg` list for a report-only run first.

### Proxmox VE

```bash
VMID=106
# copy the script into the guest through the Proxmox agent API
pvesh create /nodes/$(hostname)/qemu/$VMID/agent/file-write \
  --file 'C:\Windows\Temp\Fix-VMwareToolsUninstall.ps1' \
  --content "$(cat scripts/Fix-VMwareToolsUninstall.ps1)"

# run it as SYSTEM and wait for the output
qm guest exec $VMID --timeout 300 -- powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'C:\Windows\Temp\Fix-VMwareToolsUninstall.ps1'
```

`qm guest exec` waits and prints the exit code and output.

### The uninstall step

Run the uninstall through the same channel. One way is to put steps 3 and 4 of section 1 into a small file, for example `uninstall-vmtools.ps1`:

```powershell
$tools = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                          'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' |
         Where-Object DisplayName -eq 'VMware Tools'
if (@($tools).Count -ne 1) { Write-Output "VMware Tools entries found: $(@($tools).Count)"; exit 1 }
$p = Start-Process msiexec.exe -Wait -PassThru -ArgumentList "/x $($tools.PSChildName) /quiet /norestart REBOOT=ReallySuppress /l*v C:\Windows\Temp\vmtools-uninstall.log"
exit $p.ExitCode
```

Copy it into the guest and run it exactly as the fix script above (`-File C:\Windows\Temp\uninstall-vmtools.ps1`). With Proxmox, use a longer `--timeout`, as the uninstall can take several minutes. The exit code is that of `msiexec`: 0 or 3010 means success.

If the agent refuses `guest-exec` or `guest-file-*` with "has been disabled", its command policy is locked down. In that case use section 1, or the first-boot step of your migration tool.

---

## 3. Optional: fix the file offline with `vmtfix.py`

This is only needed if you would rather not run a script inside Windows. Typical cases:

- **The VM is powered off** and you work on its disk from a Linux machine (for example a migration tool that adjusts the disk before the first boot on KVM).
- **You want to see exactly what will change** before touching a production VM. In report mode `vmtfix.py` lists every instruction it would change and writes nothing.

It makes the same change as the PowerShell script, to the same file: the cached VMware Tools `.msi` from the VM's `C:\Windows\Installer\` folder. Steps:

1. **Copy that `.msi` out of the VM's disk** to your Linux machine, with whatever disk tool you use. Keep its file name. To find which `.msi` is the VMware Tools one: it is the `LocalPackage` value under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Installer\UserData\S-1-5-18\Products\<packed-guid>\InstallProperties` for the product whose `DisplayName` is `VMware Tools`. On a running VM, the fix script's `-DryRun` output shows it as `package`.
2. **Run `vmtfix.py` on it:**

   ```bash
   # report only: what would change, nothing is written
   python3 scripts/vmtfix.py 1a2b3c.msi

   # write the fixed package as 1a2b3c.msi.fixed (the original is left untouched)
   python3 scripts/vmtfix.py --write 1a2b3c.msi
   ```

3. **Copy `1a2b3c.msi.fixed` back into the VM** as `C:\Windows\Installer\1a2b3c.msi` (same name, replacing the cached package). Keep the original as a backup.
4. **Uninstall VMware Tools** (section 1, steps 3 and 4) when the VM is running again.

`vmtfix.py` also accepts a single VMware Tools `.dll` or `.exe` instead of an `.msi`, to inspect or fix one program file on its own.

> [!NOTE]
> I have not tested this offline path on a real migration. What I did check: for the same input MSI, `vmtfix.py --write` and the PowerShell script produce byte-identical files (tested on the 11.3.5 and 13.1.10 packages).

---

## Tested

The results, per Windows and Tools version, are in the [README](../README.md#tested). This section says which run paths were part of the live tests.

| Run path | Part of my live tests? |
|---|---|
| Fix script inside the guest, before the migration | ✅ Yes. In these rows the script ran just before the migration, while the VM was still on VMware. The removal then ran on KVM at the first boot, started by the migration tool with `MsiExec.exe /x{product} /quiet /norestart REMOVE=ALL`. |
| Fix script inside the guest after the migration, then the uninstall by hand (the path in the step-by-step guide) | ➖ Not as such. The closest live test is the next row: the same script and the same uninstall, after the migration, as SYSTEM. |
| Fix script from the KVM host through the QEMU guest agent, as SYSTEM, no guest login | ✅ Yes, on Proxmox, Server 2019 with Tools 11.3.5. The script was pushed in base64 pieces through `guest-exec`, then run with `guest-exec`. The removal was then repeated as SYSTEM through the agent and exited with 3010. |
| Single-call `guest-file-write` (`virsh`) and `pvesh ... agent/file-write` copy commands in section 2 | ➖ Not in my runs. They use the same agent. The user in [issue 1](https://github.com/andrijapanicsb/make-tools-behave/issues/1) reported that the `pvesh` copy and `qm guest exec` worked on Server 2025 with Tools 12.5.1, with their own uninstall script. |
| The `uninstall-vmtools.ps1` example in section 2 | ➖ Not in my runs. |
| `-InstalledFiles` | ➖ Not tested live. |
| Offline fix with `vmtfix.py` (section 3) | ➖ Not tested live. Byte-identical output to the PowerShell script, checked on two packages. |
