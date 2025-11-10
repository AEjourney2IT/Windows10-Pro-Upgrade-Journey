# 🛠️ Windows 10 Pro Upgrade Journey

**Restoration Log: LG Gram 15Z970 A.AAS7U1**

## 🖥️ Salvage Begins

The LG Gram 15Z970 arrived as a bare-metal shell — RAM intact, but no SSD, no OS, no promise. Salvaged from obsolescence due to its lack of TPM 2.0 and unsupported i7 chip for Windows 11, it felt destined for Linux. But I saw potential in reviving it with Windows 10 Pro — not just as a functioning machine, but as a reliable IT troubleshooting companion.

## 📅 Timeline Unfolds

### 🧭 First Boot

After installing a fresh SSD and preparing a bootable USB, the Gram came to life with Windows 10 Home. Stability was confirmed, but limitations surfaced. Home lacked the depth I needed — no Group Policy, no BitLocker, no remote desktop. The decision to upgrade was clear.

### 🔐 License Leap

I sourced a Windows 10 Pro key from a third-party vendor. Risky, yes — but calculated. The upgrade path was set, though activation would prove to be a test of patience and persistence.

### ⚠️ Activation Wall

The system rejected the key. Each attempt met with cryptic error codes and vague prompts. I documented everything — error messages, conditions, connectivity status. Still, no success.

### 🧪 USB Override

With Copilot's help, I explored a cleaner method: modifying the installation media itself. By embedding `PID.txt` and `ei.cfg` into the USB's `/sources` directory, I could force a Pro edition install from the start. It worked. The system booted directly into Windows 10 Pro, bypassing the Home detour.

#### Configuration Files

```ini
; PID.txt
[PID]
Value=XXXXX-XXXXX-XXXXX-XXXXX-XXXXX
```

```ini
; ei.cfg
[EditionID]
Professional
[Channel]
Retail
[VL]
0
```

### 🎯 Final Activation

Even with the Pro edition installed, activation still required manual key entry. But this time, it succeeded instantly. The Gram was no longer salvage — it was restored, upgraded, and ready for duty.

### 🔄 Windows Updates & Optimization

After successful activation, the next crucial step was bringing the system up to date. Windows Update revealed numerous pending updates, including:
- Cumulative updates for Windows 10
- Security updates
- Driver updates for the LG Gram hardware
- Microsoft Defender updates

The update process required multiple reboots, but patience ensured a fully patched system.

### ⚡ System Optimization with CTT Windows Tool

With updates complete, I turned to the [Chris Titus Tech Windows Tool](https://christitus.com/windows-tool/) for system optimization. This powerful utility helped:

- Remove bloatware and unnecessary Windows components
- Optimize system performance settings
- Configure privacy settings
- Install essential applications
- Tweak system features for better performance

The CTT Windows Tool proved invaluable for transforming a fresh Windows installation into a lean, efficient workstation. The installation was straightforward:

```powershell
# Download and run CTT Windows Tool
irm christitus.com/win | iex
```

Key optimizations applied:
- Disabled unnecessary Windows services
- Removed pre-installed Microsoft Store apps
- Optimized system performance settings
- Configured Windows privacy settings
- Installed essential utilities and software

## 📑 Reflections & Lessons

- Persistence matters. Reboots and retries often resolve what diagnostics can't.
- Preparing installation media with edition files saves time and avoids upgrade loops.
- Vendor choice is critical — shady keys cost more in time than they save in money.
- Document everything. Error codes, activation paths, BIOS settings — they become your future roadmap.

## ✅ Future Improvements

- Embed PID.txt and ei.cfg before first install.
- Maintain a secure record of retail keys.
- Confirm edition selection early to avoid redundant upgrades.
- Build a reusable checklist for BIOS setup, boot order, and activation flow.

## 🛠️ Tools & Resources

- Windows 10 Media Creation Tool
- Rufus for bootable USB creation
- PowerShell scripts for system verification
- Windows License verification tools

## 📝 Notes

- Always backup data before major system changes
- Keep installation media and product keys in a secure location
- Document error codes and solutions for future reference

---

> **Disclaimer**: This documentation is provided for educational purposes only. Always ensure you're using properly licensed software and following your organization's IT policies.