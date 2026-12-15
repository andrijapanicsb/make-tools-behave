# Which approach should I use?

When a Windows VM moves from VMware to another hypervisor (KVM, Proxmox, CloudStack, Hyper-V), VMware Tools has to be removed at some point. There are two ways to do it. Neither is perfect. This page sets out the trade-offs so you can choose.

## Option A: uninstall VMware Tools on VMware, before migrating

This is the common advice. On VMware the uninstaller works, because the hypervisor answers the calls that crash on KVM.

**Advantages**

- Simplest. No extra tool, no edited files.
- Uses only VMware's own, unmodified uninstaller.

**Disadvantages**

- **It changes the source VM.** The VM you would fall back to is no longer the VM that was running before.
- **Rollback becomes harder.** If the migration fails and has to be rolled back, the Windows VM must boot on VMware again, but without the Tools drivers it was using: the VMware paravirtual SCSI controller (PVSCSI) for its disks, VMXNET3 for its network, and others. Depending on the VM's virtual hardware, it may not boot, or it may boot without network.
- To recover from that you need a snapshot or backup taken before the uninstall, or you must reinstall VMware Tools (which itself needs a working console session on the VM).
- It must be planned before the migration. It does not help VMs that have already been migrated with Tools still installed.

## Option B: migrate first, then fix and uninstall Tools on the target

This is what this repository is for. The VM is migrated with VMware Tools still installed. On the target, the cached Tools installer is patched and Tools is uninstalled. The *cached installer* (cached MSI) is the copy of the VMware Tools installer package that Windows kept in `C:\Windows\Installer\` when Tools was installed. The uninstall runs from it.

**Advantages**

- **The source VM stays untouched.** A rollback to VMware is clean: the original VM still has all its drivers. (Data written on the new platform after the cutover is a separate question for any rollback.)
- Works for VMs that were already migrated with Tools still installed.
- The fix is run once, against one file on the migrated VM (the cached VMware Tools `.msi` in `C:\Windows\Installer\`). A backup of that file is kept.
- On KVM and Proxmox it can be run from the host through the QEMU guest agent, without a guest login.

**Disadvantages**

- **An extra step on the target.** You run the fix before the uninstall.
- **It edits a signed VMware file.** After the fix, Windows reports the signature of the cached `.msi` as `HashMismatch`, and any signature on the patched DLLs inside it no longer matches. In my tests Windows Installer still used the package. Security tools that check signatures may report it. A policy that allows only validly signed software could block it; I have not tested that.
- **It needs high privileges in the guest:** Administrator or SYSTEM, or the QEMU guest agent (which runs as SYSTEM).
- It is a community fix, not a vendor-supported procedure.

## Summary

| | A. Uninstall on VMware first | B. Migrate, then fix and uninstall |
|---|---|---|
| Source VM changed | ⚠️ Yes | ✅ No |
| Clean rollback to VMware | ⚠️ Only with a snapshot, backup or Tools reinstall | ✅ Yes |
| Extra tools needed | ✅ None | ⚠️ This script |
| Edits a signed VMware file | ✅ No | ⚠️ Yes (one cached `.msi`, backed up) |
| Works on already-migrated VMs | ❌ No | ✅ Yes |
| Rights needed | Admin in the guest on VMware | Admin or SYSTEM in the guest on the target, or the QEMU guest agent |

If keeping a clean rollback path matters more to you than avoiding an edited installer file, use option B. If you have a reliable snapshot of the source VM, and the rollback risk is acceptable, option A is simpler.

Whichever you choose, test it on one VM first. If the normal uninstall works on the new platform, you do not need the fix. [Does this apply to my VM?](../README.md#does-this-apply-to-my-vm) shows how to tell.

To use option B, follow the [step-by-step guide](step-by-step.md).

## Other approaches

Others have met the same problem. The [virt-v2v manual](https://libguestfs.org/virt-v2v.1.html#removing-vmware-tools-from-windows-guests) says that its automatic removal of VMware Tools at the first boot usually fails with error 1603. These are other ways to remove Tools after the migration that I know of. I have not tested them.

| Approach | Example | What it does | Difference to this fix |
|---|---|---|---|
| Remove the leftovers directly | [virtio-win/vmwremover](https://github.com/virtio-win/vmwremover) | Scripts that remove VMware Tools drivers, services, devices and registry entries one by one, without the VMware uninstaller. | VMware's uninstall does not run. What is removed depends on that script's own list. |
| Remove the crashing steps from the MSI | [A script that deletes custom actions](https://gist.github.com/KGHague/2c562ee88492c1c0c0eac1b3ae0fecd8); [a 2024 write-up of the same idea](https://www.chrullrich.net/posts/2024/06/exeunt-vmware-tools/) | Deletes the crashing custom actions (for example `VM_LogStart`, `VM_CheckRequirements`) from the VMware Tools MSI, then runs the normal uninstall. | Those VMware steps do not run at all. Which steps must go can differ between Tools versions: the comments on that script show that `VM_CheckRequirements` was added later, for newer versions. |
| Patch the code in the cached MSI | This repository | Changes only the backdoor instructions inside the custom-action DLLs. | Every VMware step still runs, in the original order. The changed calls get VMware's own "not on VMware" answer. |

More scripts are collected in a [Proxmox forum thread](https://forum.proxmox.com/threads/collection-of-scripts-to-uninstall-remove-vmware-tools-in-windows-post-migration.175787/).
