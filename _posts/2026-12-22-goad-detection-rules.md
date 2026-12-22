---
title: Detecting My GOAD Attacks with Wazuh
categories:
  - detection-engineering
tags:
  - active-directory
  - goad
  - wazuh
  - purple-team
  - detection-engineering
---

## Summary

This is a purple-team companion to my [four-part GOAD attack walkthrough](https://zerofor.net/homelab/2026/12/13/goad-active-directory-enumeration.html), where I compromised a lab Active Directory (AD) domain from a single foothold. Here I switch to the defender's side and write or tune the [Wazuh](https://wazuh.com/) rule that catches each attack I already ran. *Purple teaming* means running a known attack, then confirming your monitoring actually detects it; knowing exactly what I did is what lets me prove each rule works, rather than guessing.

**I built *seven* detections spanning credential access and privilege escalation, from Kerberoasting to a full domain takeover.** Most fired against a live re-run of their attack. Two needed tuning to cut false positives, and one, DCSync, exposed a genuine blind spot I had to design around.

The post runs in this order:

- **Scope and logging** list the lab hosts and the Windows auditing each rule depends on.
- **Coverage map** ties every attack to its detection and rule ID.
- **Detections 1-7** each give the attack, how the rule triggers, its false positives, and proof it fired.
- **What these rules don't cover** names the gaps and explains why.

## Coverage Map

| Attack | Where I ran it | Detection | Rule |
|---|---|---|---|
| Password resets | Part 4: [step 1](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#1-forcechangepassword-tywin---jaime), [step 3](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#3-writedacl-joffrey---tyron), [step 7](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#7-genericall-kingsguard---stannis) | [Detection 1](#detection-1-password-reset-by-a-user-account) | `100210` |
| Group membership changes | Part 4: [step 4](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#4-addself-tyron---small-council), [step 5](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#5-addmember-small-council---dragonstone), [step 6](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#6-writeowner-dragonstone---kingsguard) | [Detection 2](#detection-2-member-added-to-a-group) | `100211` |
| Resource-based constrained delegation | [Part 4](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#seizing-the-domain-controller-with-rbcd) | [Detection 3](#detection-3-resource-based-constrained-delegation) | `100213`, `100215` |
| The full ACL chain | [Part 4](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#walking-the-acl-abuse-chain) | [Detection 4](#detection-4-the-full-acl-chain) | `100216` |
| AS-REP roasting | [Part 2](https://zerofor.net/homelab/2026/12/14/GOAD-Harvesting-Credentials.html#as-rep-roasting) | [Detection 5](#detection-5-as-rep-roasting) | `202103` |
| Kerberoasting | [Part 2](https://zerofor.net/homelab/2026/12/14/GOAD-Harvesting-Credentials.html#kerberoasting) | [Detection 6](#detection-6-kerberoasting) | `202101`, `202102` |
| DCSync | [Part 4](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#dcsync-dumping-every-hash) | [Detection 7](#detection-7-dcsync-run-as-the-domain-controller) | `100218` |

Rules in the `2021xx` range come from the open-source [SOCFortress ruleset](https://github.com/socfortress/Wazuh-Rules). The `1001xx` rules are custom.

## Detection 1: Password Reset by a User Account

An *access control list* (ACL) is the set of permissions on an AD object. Several steps in my takeover abused ACLs to reset another account's password without knowing the old one:

- [Step 1](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#1-forcechangepassword-tywin---jaime): `tywin.lannister` reset `jaime.lannister`
- [Step 3](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#3-writedacl-joffrey---tyron): `joffrey.baratheon` reset `tyron.lannister`
- [Step 7](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#7-genericall-kingsguard---stannis): `tyron.lannister` reset `stannis.baratheon`

**How it triggers:** Windows logs event 4724 when one account resets another account's password. A user changing their own password is a separate event (4723), so it never matches. The rule also ignores resets made by computer accounts, whose names end in `$`.

```xml
<rule id="100210" level="8">
  <if_sid>60103</if_sid>
  <field name="win.system.eventID">^4724$</field>
  <field name="win.eventdata.subjectUserName" type="pcre2" negate="yes">\$$</field>
  <description>Password of $(win.eventdata.targetUserName) reset by $(win.eventdata.subjectUserName)</description>
  <mitre><id>T1098</id></mitre>
  <options>no_full_log</options>
  <group>ad_control_change,</group>
</rule>
```

**False positives:** help desk and admin password resets, and identity-management software.

**Reducing them:** restrict reset rights to a few dedicated accounts, then lower the severity for those accounts. A reset by anyone else, such as `tywin.lannister`, then stands out.

**Proof it fired:**

![Wazuh rule 100210 firing on three password resets during the ACL chain](/assets/images/goad/wazuh-100210-password-reset.png)

## Detection 2: Member Added to a Group

`tyron.lannister` added himself to three groups in a row, each one granting the rights for the next step:

- [Step 4](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#4-addself-tyron---small-council): `Small Council`
- [Step 5](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#5-addmember-small-council---dragonstone): `DragonStone`
- [Step 6](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#6-writeowner-dragonstone---kingsguard): `Kingsguard`

**How it triggers:** Windows logs a different event for each security-group type: 4728 (global), 4732 (domain local) and 4756 (universal). The rule covers all three.

```xml
<rule id="100211" level="8">
  <if_sid>60103</if_sid>
  <field name="win.system.eventID" type="pcre2">^(4728|4732|4756)$</field>
  <field name="win.eventdata.subjectUserName" type="pcre2" negate="yes">\$$</field>
  <description>$(win.eventdata.subjectUserName) added $(win.eventdata.memberName) to group $(win.eventdata.targetUserName)</description>
  <mitre><id>T1098.007</id></mitre>
  <options>no_full_log</options>
  <group>ad_control_change,</group>
</rule>
```

**False positives:** onboarding, role changes, and admins or identity software managing groups.

**Reducing them:** lower the severity for approved admin accounts, and raise it for groups that hold sensitive rights.

**Limitation:** the rule reports who was added, but doesn't flag the case where the actor adds *themselves*, which is the clearest sign of abuse. An analyst still has to compare the two names.

**Proof it fired:**

![Wazuh rule 100211 firing when tyron.lannister added himself to DragonStone](/assets/images/goad/wazuh-100211-group-add.png)

## Detection 3: Resource-Based Constrained Delegation

`stannis.baratheon` held full control over the domain controller's computer object. I abused that to take over the DC through resource-based constrained delegation (RBCD), a Kerberos feature that lets one account act on behalf of others. I [created the computer account `KALI-ATTACKER$`, then configured `KINGSLANDING` to trust it](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#seizing-the-domain-controller-with-rbcd) to impersonate any user.

**How it triggers:** two rules catch the two halves of the attack.

- **Rule `100215`** fires on event 4741, a computer account created by a user.
- **Rule `100213`** fires on event 5136, a value added to `msDS-AllowedToActOnBehalfOfOtherIdentity`, the attribute that controls RBCD.

Rule `100213` does *not* ignore computer accounts, because NTLM relay attacks often make this change as a computer.

```xml
<!-- Computer account created by a user account -->
<rule id="100215" level="8">
  <if_sid>60103</if_sid>
  <field name="win.system.eventID">^4741$</field>
  <field name="win.eventdata.subjectUserName" type="pcre2" negate="yes">\$$</field>
  <description>Computer account $(win.eventdata.targetUserName) created by $(win.eventdata.subjectUserName)</description>
  <mitre><id>T1136.002</id></mitre>
  <options>no_full_log</options>
  <group>ad_control_change,</group>
</rule>

<!-- RBCD written to an object -->
<rule id="100213" level="14">
  <if_sid>60103</if_sid>
  <field name="win.system.eventID">^5136$</field>
  <field name="win.eventdata.attributeLDAPDisplayName" type="pcre2">(?i)^msDS-AllowedToActOnBehalfOfOtherIdentity$</field>
  <field name="win.eventdata.operationType" type="pcre2">14674</field>
  <description>RBCD configured on $(win.eventdata.objectDN) by $(win.eventdata.subjectUserName): possible delegation attack</description>
  <mitre><id>T1134.001</id></mitre>
  <options>no_full_log</options>
  <group>ad_control_change,</group>
</rule>
```

**False positives:** staff joining computers to the domain (`100215`), and admins configuring RBCD on purpose (`100213`), which should be rare.

**Reducing them:** set `ms-DS-MachineAccountQuota` to 0 so ordinary users cannot create computer accounts, then exclude the account used for domain joins. Review every `100213` alert, especially when the target is a domain controller.

**Proof it fired:** the computer-account creation (`100215`) fired on `KALI-ATTACKER$`. The attribute-write rule (`100213`) keys on event 5136, which depends on the Directory Service Changes auditing listed under [Logging Requirements](#logging-requirements); with that auditing on, it matches the delegation write.

![Wazuh rule 100215 firing when the attacker created the KALI-ATTACKER computer account](/assets/images/goad/wazuh-100215-computer-account.png)

## Detection 4: The Full ACL Chain

Any single step in [the ACL chain](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#walking-the-acl-abuse-chain) could pass for normal admin work. Several in quick succession are far more suspicious, so this rule watches for the pattern rather than any one event.

**How it triggers:** Detections 1 through 3 all tag their alerts with the group `ad_control_change`. This rule fires when four of those alerts land within 30 minutes. It deliberately does not require the same user, because I switched accounts at every step of the chain.

```xml
<rule id="100216" level="14" frequency="4" timeframe="1800">
  <if_matched_group>ad_control_change</if_matched_group>
  <description>Multiple Active Directory control changes in 30 minutes: possible ACL attack chain</description>
  <mitre><id>T1098</id></mitre>
  <options>no_full_log</options>
</rule>
```

**False positives:** bulk onboarding, migrations, or a busy help desk.

**Reducing them:** measure normal activity first, then raise the threshold or exclude provisioning accounts.

**Limitation:** an attacker who spreads the steps over several hours slips under the window. The individual detections still fire, so this rule adds correlation rather than replacing them.

**Proof it fired:**

![Wazuh rule 100216 firing after four control changes inside the window](/assets/images/goad/wazuh-100216-acl-chain.png)

## Detection 5: AS-REP Roasting

`brandon.stark` had Kerberos pre-authentication disabled, which let me [request his encrypted login data without a password](https://zerofor.net/homelab/2026/12/14/GOAD-Harvesting-Credentials.html#as-rep-roasting) and crack it offline. This is *AS-REP roasting*.

**How it triggers:** SOCFortress rule `202103` matches event 4768 (a Kerberos logon ticket was issued) with a pre-authentication type of 0, meaning the account never had to prove it knew its password.

**False positives:** normal logins by any account that has pre-authentication disabled, usually for legacy software.

**Reducing them:** re-enable pre-authentication. That removes the false positives and closes the vulnerability at the same time.

**Proof it fired:**

![SOCFortress rule 202103 firing on the AS-REP roast of brandon.stark](/assets/images/goad/wazuh-202103-asrep.png)

## Detection 6: Kerberoasting

Using `brandon.stark`'s credentials, I [requested service tickets](https://zerofor.net/homelab/2026/12/14/GOAD-Harvesting-Credentials.html#kerberoasting) for `sansa.stark`, `jon.snow` and `sql_svc`, then cracked two of the three offline. *Kerberoasting* abuses the fact that any user can request a service ticket, which comes back encrypted with the service account's password hash.

**How it triggers:** both SOCFortress rules key on event 4769 (a service ticket was requested).

- **Rule `202101`** fires on a ticket for a user account that uses RC4, an older encryption type that cracks quickly.
- **Rule `202102`** fires on four or more of those from one IP address in two minutes. My attack requested three tickets, so only `202101` fired.

**False positives:** service accounts that still negotiate RC4. My lab had this problem. A month of logs held 1,396 RC4 ticket requests, and the noisiest source was a domain computer (`CASTELBLACK$`) repeatedly requesting the `jon.snow` service, not an attacker.

**Reducing them:** move service accounts to AES, which removes the RC4 fingerprint entirely. Until then, exclude the specific noise, a computer account requesting the `jon.snow` ticket, rather than all RC4 traffic:

```xml
<rule id="100219" level="0">
  <if_sid>202101</if_sid>
  <field name="win.eventdata.targetUserName" type="pcre2">(?i)\$@</field>
  <field name="win.eventdata.serviceName" type="pcre2">(?i)^jon\.snow$</field>
  <description>Ignore computer accounts requesting the jon.snow service ticket</description>
</rule>
```

Level 0 drops the match without blinding the detection: a *user* requesting `jon.snow` still alerts.

**Proof it fired (before and after tuning):**

![SOCFortress rule 202101 firing on the Kerberoast burst, with the RC4 noise alongside it](/assets/images/goad/wazuh-202101-kerberoasting.png)

## Detection 7: DCSync Run as the Domain Controller

I used the stolen `KINGSLANDING$` machine hash to [replicate every password hash in the domain](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#dcsync-dumping-every-hash). This is *DCSync*: an attacker with replication rights asks a DC for its secrets as if it were another DC.

**Why the obvious rule misses it:** SOCFortress rule `202104` watches event 4662 for replication rights, but ignores accounts ending in `$`, because domain controllers replicate with each other constantly and would otherwise flood the console. I ran DCSync *as* the DC's own account, so the replication itself looked identical to normal DC traffic and raised nothing.

**So I detect the step that enabled it, not the replication.** To DCSync as `KINGSLANDING$`, I first had to authenticate with its stolen hash. A machine account authenticating over the network with NTLM is the anomaly, because a healthy DC uses Kerberos for this. Rule `100218` keys on that.

```xml
<rule id="100218" level="14">
  <if_sid>60106, 92651, 92652</if_sid>
  <field name="win.system.eventID">^4624$</field>
  <field name="win.eventdata.logonType">^3$</field>
  <field name="win.eventdata.targetUserName" type="pcre2">(?i)^KINGSLANDING\$$</field>
  <field name="win.eventdata.authenticationPackageName" type="pcre2">(?i)NTLM</field>
  <description>Machine account $(win.eventdata.targetUserName) authenticated with NTLM from $(win.eventdata.ipAddress): possible pass-the-hash</description>
  <mitre>
    <id>T1550.002</id>
    <id>T1003.006</id>
  </mitre>
  <options>no_full_log</options>
</rule>
```

**Getting to this rule took two tries, and that is the interesting part.** My first version flagged any logon by `KINGSLANDING$` from an address other than its own. It was noisy: the DC logs legitimate network logons to itself over IPv6, and those slipped past an IPv4-only exclusion list. Source IP was the wrong signal anyway, because my attack traffic was routed through the lab gateway (`192.168.56.1`) rather than showing my real address. Switching the match from *where* the logon came from to *how* it authenticated (NTLM instead of Kerberos) cut the noise and kept the attack.

**What this does and does not prove:** it catches the pass-the-hash that made the DCSync possible, not the replication itself. The replication, run as a machine account, remains a blind spot I name in the next section.

**False positives:** environments that still rely on NTLM for machine authentication, such as those with legacy applications. This lab does not, so the signal is clean here.

**Reducing them:** baseline which machine accounts legitimately use NTLM, and exclude them; the remaining matches are worth investigating.

**Proof it fired:**

![Wazuh rule 100218 firing on the KINGSLANDING$ NTLM logon from the attack host](/assets/images/goad/wazuh-100218-pth.png)

## What These Rules Don't Cover

Honest detection work means naming the gaps, not just the wins.

| Activity                                                                                                                                                                                                                                                        | Why it is not covered                                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Port scanning](https://zerofor.net/homelab/2026/12/13/goad-active-directory-enumeration.html#full-tcp-port-scanning) and [username guessing](https://zerofor.net/homelab/2026/12/13/goad-active-directory-enumeration.html#guess-more-usernames-with-kerbrute) | Out of scope: this series starts once I had credentials.                                                                                                    |
| [BloodHound collection](https://zerofor.net/homelab/2026/12/14/GOAD-Harvesting-Credentials.html#valid-credentials)                                                                                                                                              | Hard to separate from normal directory lookups with these logs alone.                                                                                       |
| The DCSync replication itself (event 4662)                                                                                                                                                                                                                      | Run as a machine account, it is indistinguishable from legitimate DC replication without multi-DC baselining. Detection 7 covers the pass-the-hash instead. |
| [Cracking hashes](https://zerofor.net/homelab/2026/12/14/GOAD-Harvesting-Credentials.html#as-rep-roasting)                                                                                                                                                      | Happens offline on the attacker's machine, so the domain never sees it.                                                                                     |
| [Golden ticket](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#persistence-forging-a-golden-ticket)                                                                                                                                         | No single event reliably exposes it; better suited to a dedicated threat hunt.                                                                              |
| [psexec service creation](https://zerofor.net/homelab/2026/12/16/goad-owning-the-domain.html#proof-of-control-system-on-the-dc)                                                                                                                                 | Already caught by Wazuh's built-in rule 92650, so a custom rule added nothing.                                                                              |

## What's Next

A natural follow-up is to return to the same lab and fix each misconfiguration I abused, then re-run the attacks to confirm the fixes hold.
