# 🛠️ Windows 10 Pro Upgrade Journey  
**Restoration Log: LG Gram 15Z970 A.AAS7U1**

---

## 🖥️ Salvage Begins  
The LG Gram 15Z970 arrived as a bare-metal shell — RAM intact, but no SSD, no OS, no promise. Salvaged from obsolescence due to its lack of TPM 2.0 and unsupported i7 chip for Windows 11, it felt destined for Linux. But I saw potential in reviving it with Windows 10 Pro — not just as a functioning machine, but as a reliable IT troubleshooting companion.

---

## 📅 Timeline Unfolds  

### 🧭 First Boot  
After installing a fresh SSD and preparing a bootable USB, the Gram came to life with Windows 10 Home. Stability was confirmed, but limitations surfaced. Home lacked the depth I needed — no Group Policy, no BitLocker, no remote desktop. The decision to upgrade was clear.

### 🔐 License Leap  
I sourced a Windows 10 Pro key from a third-party vendor. Risky, yes — but calculated. The upgrade path was set, though activation would prove to be a test of patience and persistence.

### ⚠️ Activation Wall  
The system rejected the key. Each attempt met with cryptic error codes and vague prompts. I documented everything — error messages, conditions, connectivity status. Still, no success.

### 🧪 USB Override  
With Copilot’s help, I explored a cleaner method: modifying the installation media itself. By embedding `PID.txt` and `ei.cfg` into the USB’s `/sources` directory, I could force a Pro edition install from the start. It worked. The system booted directly into Windows 10 Pro, bypassing the Home detour.

```ini
; PID.txt
[PID]
Value=XXXXX-XXXXX-XXXXX-XXXXX-XXXXX

; ei.cfg
[EditionID]
Professional
[Channel]
Retail
[VL]
0

🎯 Final Activation
Even with the Pro edition installed, activation still required manual key entry. But this time, it succeeded instantly. The Gram was no longer salvage — it was restored, upgraded, and ready for duty.

📑 Reflections & Lessons
- Persistence matters. Reboots and retries often resolve what diagnostics can’t.
- Preparing installation media with edition files saves time and avoids upgrade loops.
- Vendor choice is critical — shady keys cost more in time than they save in money.
- Document everything. Error codes, activation paths, BIOS settings — they become your future roadmap.


✅ Future Improvements
- Embed PID.txt and ei.cfg before first install.
- Maintain a secure record of retail keys.
- Confirm edition selection early to avoid redundant upgrades.
- Build a reusable checklist for BIOS setup, boot order, and activation flow.


This format is clean, semantic, and ready for GitHub — whether you're publishing it as a README, a project log, or part of a restoration series. Want help turning this into a repo structure with folders for scripts, screenshots, or symbolic device naming?


