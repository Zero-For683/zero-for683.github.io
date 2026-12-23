---
title: Vuln management - GOAD
categories:
  - homelab
tags:
  - active-directory
  - goad
  - homelab
---
# GOAD Remediation — Step by Step

Run each section on the DC that owns the objects:
- **KINGSLANDING** (192.168.56.10) = `sevenkingdoms.local` — the Lannisters/Baratheons, Kingsguard, DragonStone, Small Council
- **WINTERFELL** (192.168.56.11) = `north.sevenkingdoms.local` — the Starks, jon.snow, sql_svc

RDP in with `xfreerdp /u:Administrator /v:192.168.56.10 +clipboard` so copy/paste works. Open **PowerShell as Administrator**.

## 0. Snapshot
- [ ] Snapshot all VMs before touching anything.

## 1. Cleartext Credentials in Logon Scripts
**On WINTERFELL:**
1. Open `C:\Windows\SYSVOL\sysvol\north.sevenkingdoms.local\scripts\` in Explorer.
2. Open `script.ps1` and `secret.ps1` in Notepad, delete the hardcoded password/secret, save.

**On KINGSLANDING** (rotate the exposed account):
```powershell
Set-ADAccountPassword -Identity tywin.lannister -Reset -NewPassword (ConvertTo-SecureString "N3w-L10n-Pass!2026" -AsPlainText -Force)
```
**Re-test (Kali):** `nxc smb 192.168.56.11 -u brandon.stark -p iseedeadpeople -M spider_plus -o DOWNLOAD_FLAG=True` → no creds in the files.

## 2. AS-REP Roasting (brandon.stark)
**On WINTERFELL:**
```powershell
Set-ADAccountControl -Identity brandon.stark -DoesNotRequirePreAuth $false
Set-ADAccountPassword -Identity brandon.stark -Reset -NewPassword (ConvertTo-SecureString "L0ng-R@ndom-Pass!2026" -AsPlainText -Force)
```
**Re-test (Kali):** `impacket-GetNPUsers north.sevenkingdoms.local/brandon.stark -no-pass -dc-ip 192.168.56.11` → no hash.

## 3. Kerberoasting (sansa.stark, jon.snow, sql_svc)
**On WINTERFELL.** For accounts that aren't real services, remove the SPN:
```powershell
Set-ADUser sansa.stark -Clear servicePrincipalName
Set-ADUser jon.snow   -Clear servicePrincipalName
```
For the real service account, force AES and set a long password:
```powershell
Set-ADUser sql_svc -KerberosEncryptionType AES128,AES256
Set-ADAccountPassword -Identity sql_svc -Reset -NewPassword (ConvertTo-SecureString "25char-min-random-pass-here!" -AsPlainText -Force)
```
**Re-test (Kali):** `impacket-GetUserSPNs north.sevenkingdoms.local/brandon.stark:<newpass> -dc-ip 192.168.56.11 -request` → sansa/jon return nothing; sql_svc ticket is AES (`$krb5tgs$18$`).

## 4. ACL Abuse Chain
**On KINGSLANDING.** First turn on the Security tab:
1. Open **Active Directory Users and Computers**.
2. **View → Advanced Features** (tick it).

For each step below: right-click the **target** → **Properties → Security → Advanced**, click the row granting the **attacker** their right, click **Remove**, then **OK**.

- [ ] Target `jaime.lannister` — remove `tywin.lannister`
- [ ] Target `joffrey.baratheon` — remove `jaime.lannister`
- [ ] Target `tyron.lannister` — remove `joffrey.baratheon`
- [ ] Group `Small Council` — remove `tyron.lannister`
- [ ] Group `DragonStone` — remove `Small Council`
- [ ] Group `Kingsguard` — remove `DragonStone` (also reset its **Owner** on the Advanced screen → Change → back to Domain Admins)
- [ ] Target `stannis.baratheon` — remove `Kingsguard`

Then remove any group members the attack added, and reset the chain accounts:
```powershell
"jaime.lannister","joffrey.baratheon","tyron.lannister","stannis.baratheon" | ForEach-Object {
  Set-ADAccountPassword -Identity $_ -Reset -NewPassword (ConvertTo-SecureString "Reset-Pass-2026!$_" -AsPlainText -Force)
}
```
**Re-test:** re-run BloodHound → the path from `brandon.stark` to `stannis` is gone.

## 5. Resource-Based Constrained Delegation
**On KINGSLANDING:**
```powershell
# Clear the delegation attribute on the DC object
Set-ADComputer KINGSLANDING -Clear "msDS-AllowedToActOnBehalfOfOtherIdentity"

# Stop users from creating computer accounts
Set-ADDomain -Identity sevenkingdoms.local -Replace @{"ms-DS-MachineAccountQuota"="0"}

# Delete the rogue computer accounts
Get-ADComputer -Filter 'Name -like "KALI-ATTACKER*"' | Remove-ADComputer -Confirm:$false
```
**Re-test (Kali):** `impacket-rbcd -delegate-to 'KINGSLANDING$' -action read 'sevenkingdoms.local/stannis.baratheon:<newpass>' -dc-ip 192.168.56.10` → empty, and a write attempt is denied.

## 6. DCSync & Golden Ticket
**On KINGSLANDING.** Rotate the stolen machine and admin hashes, and reset krbtgt twice to kill the forged ticket:
```powershell
# Reset this DC's own machine account password
Reset-ComputerMachinePassword

# Reset Administrator
Set-ADAccountPassword -Identity Administrator -Reset -NewPassword (ConvertTo-SecureString "N3w-Admin-Pass!2026" -AsPlainText -Force)

# Reset krbtgt (run this block, wait ~10 min, then run it ONCE more)
Set-ADAccountPassword -Identity krbtgt -Reset -NewPassword (ConvertTo-SecureString "krbtgt-rotate-1-$(Get-Random)" -AsPlainText -Force)
```
Single DC per domain here, so the wait is short. Run the krbtgt line a second time after a pause so both password versions are rotated.

**Re-test (Kali):** `impacket-secretsdump 'sevenkingdoms.local/KINGSLANDING$@192.168.56.10' -hashes :<old_hash>` → fails.

## 7. Pass-the-Hash, psexec & Defender
**On KINGSLANDING** (and WINTERFELL):
```powershell
# Re-enable Defender real-time protection
Set-MpPreference -DisableRealtimeMonitoring $false

# Require SMB signing
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
```
Then turn **Tamper Protection** back on: **Windows Security → Virus & threat protection → Manage settings → Tamper Protection → On**.

**Re-test (Kali):** `impacket-psexec` with the old Administrator hash → access denied.

## 8. Final Sweep
- [ ] Re-run the full attack chain from `brandon.stark`'s foothold → it should die at the first ACL step.
- [ ] Confirm the Wazuh detections now fire only on failed attempts, or go silent.
- [ ] Write up each fix as before → after with the re-test proof.