---
title: Active Directory Enumeration in My Home Lab (GOAD Part 1)
categories:
  - homelab
tags:
  - active-directory
  - red-team
  - goad
  - homelab
---
## Summary

Before attacking a target, you map it. This post shows how I enumerated an Active Directory environment, **the system many companies use to manage accounts and computers for their organization**. I found 16 valid domain usernames, which an attacker could use to attack kerberos authentication and map the network further. 

To outline, in this post I:
1. Scan the network
2. Enumerate SMB
3. Enumerate Usernames

I used [Orange Cyberdefense's Active Directory Mindmap](https://orange-cyberdefense.github.io/ocd-mindmaps/img/mindmap_ad_dark_classic_2025.03.excalidraw.svg) as a guide for methodology and command syntax.

## Initial SMB Enumeration

I started with Server Message Block (SMB), the Windows file-sharing protocol, because a single scan quickly reveals each machine's name, operating system, and domain. I used NetExec (`nxc`) to scan the lab subnet:

```bash
$ nxc smb 192.168.56.0/24
```

```console
--snip--
SMB  192.168.56.11  445  WINTERFELL    [*] Windows 10 / Server 2019 Build 17763 x64 (name:WINTERFELL) (domain:north.sevenkingdoms.local) (signing:True) (SMBv1:None) (Null Auth:True)

SMB  192.168.56.10  445  KINGSLANDING  [*] Windows 10 / Server 2019 Build 17763 x64 (name:KINGSLANDING) (domain:sevenkingdoms.local) (signing:True) (SMBv1:None) (Null Auth:True)

SMB  192.168.56.22  445  CASTELBLACK   [*] Windows 10 / Server 2019 Build 17763 x64 (name:CASTELBLACK) (domain:north.sevenkingdoms.local) (signing:True) (SMBv1:None)
--snip--
```

The output above shows three hosts across two domains:

| Host | IP address | Domain | Anonymous login |
|---|---|---|---|
| `KINGSLANDING` | `192.168.56.10` | `sevenkingdoms.local` | Yes |
| `WINTERFELL` | `192.168.56.11` | `north.sevenkingdoms.local` | Yes |
| `CASTELBLACK` | `192.168.56.22` | `north.sevenkingdoms.local` | Not shown |

## Identifying Domain Controllers

Next, I identified the domain controllers, the servers that handle logins and store account data for each domain. Domain controllers advertise themselves in DNS through service (SRV) records, so I queried those records for both domains:

```bash
$ dig +short @192.168.56.11 SRV _ldap._tcp.dc._msdcs.north.sevenkingdoms.local
```
```console
0 100 389 winterfell.north.sevenkingdoms.local.
```

---

```bash
$ dig +short @192.168.56.11 SRV _ldap._tcp.dc._msdcs.sevenkingdoms.local
```
```console
0 100 389 kingslanding.sevenkingdoms.local.
```

Matching these names to the earlier scan gave me **two domain controllers to target**
- **WINTERFELL:** `192.168.56.11` — `north.sevenkingdoms.local`
- **KINGSLANDING:** `192.168.56.10` — `sevenkingdoms.local`

## Full TCP Port Scanning

With the domain controllers identified, I scanned all 65,535 TCP ports on each host to see which services were exposed. A full `Nmap` scan can be slow, so I used `RustScan` to find open ports quickly, then passed them to `Nmap` to identify the services and versions:

```bash
$ rustscan -a targets.txt -r 1-65535 --ulimit 5000 -- -sC -sV -oN goad_full_nmap --append-output
```

```console
--snip--
Open 192.168.56.10:53
Open 192.168.56.11:53
Open 192.168.56.10:80
Open 192.168.56.22:80
Open 192.168.56.10:88
--snip--
```

I'll omit the complete Nmap output because of its length. Instead, I'll include relevant findings throughout the following sections whenever they become useful.

## Updating the `/etc/hosts` File

Now that we've identified the domain controllers and their associated domains, we can organize this information in our local `/etc/hosts` file.

We'll use the hostnames and IP addresses discovered during SMB enumeration and DNS lookups to create the entries.

```text
192.168.56.11 winterfell winterfell.north.sevenkingdoms.local
192.168.56.22 castelblack castelblack.north.sevenkingdoms.local
192.168.56.10 kingslanding kingslanding.sevenkingdoms.local sevenkingdoms.local
```

Keeping these entries organized makes it easier to reference the different machines and domain controllers throughout the engagement.

## Username Enumeration

With the initial network information collected, we can begin identifying domain users.

### List Users with `NetExec`

Because the domain controllers allowed anonymous SMB access, I used NetExec to pull the list of domain users directly. I saved the results to a file for the next steps:

```bash
$ nxc smb 192.168.56.10-11 --users
```

```console
--snip--
SMB  192.168.56.11  445  WINTERFELL    arya.stark
SMB  192.168.56.11  445  WINTERFELL    sansa.stark
SMB  192.168.56.11  445  WINTERFELL    brandon.stark
SMB  192.168.56.11  445  WINTERFELL    rickon.stark
SMB  192.168.56.11  445  WINTERFELL    hodor
SMB  192.168.56.11  445  WINTERFELL    jon.snow
SMB  192.168.56.11  445  WINTERFELL    samwell.tarly
SMB  192.168.56.11  445  WINTERFELL    jeor.mormont
SMB  192.168.56.11  445  WINTERFELL    sql_svc
--snip--
```

As I confirm usernames, passwords, and working pairs, I collected them into separate `users`, `passwords`, and `creds` files.
### Guess More Usernames with `kerbrute`

The usernames follow a predictable `first.last` pattern, and the lab is themed on *Game of Thrones*, so I built a second wordlist from the show's characters to catch any accounts the first method missed. I had AI generate the initial list in `first.last` format, then reviewed and cleaned it:

Here was my prompt:

```text
Find all of the character names from game of thrones, and output them here for me in the format first.last
```

`Kerbrute` checks each name against the domain controller's Kerberos service (port 88) and reports which ones exist, without needing a password:

```bash
$ kerbrute userenum --dc 192.168.56.10 -d sevenkingdoms.local got-users.txt
```

```console
--snip--
Version: v1.0.3 (9dad6e1) - 12/13/26 - Ronnie Flathers @ropnop
2026/12/13 20:31:50 >  Using KDC(s):
2026/12/13 20:31:50 >   192.168.56.10:88

2026/12/13 20:31:50 >  [+] VALID USERNAME:   jaime.lannister@sevenkingdoms.local
2026/12/13 20:31:50 >  [+] VALID USERNAME:   tywin.lannister@sevenkingdoms.local
2026/12/13 20:31:50 >  [+] VALID USERNAME:   robert.baratheon@sevenkingdoms.local
2026/12/13 20:31:50 >  [+] VALID USERNAME:   cersei.lannister@sevenkingdoms.local
2026/12/13 20:31:50 >  [+] VALID USERNAME:   stannis.baratheon@sevenkingdoms.local
2026/12/13 20:31:50 >  [+] VALID USERNAME:   renly.baratheon@sevenkingdoms.local
2026/12/13 20:31:50 >  [+] VALID USERNAME:   joffrey.baratheon@sevenkingdoms.local
2026/12/13 20:31:55 >  Done! Tested 76 usernames (7 valid) in 5.029 seconds
--snip--
```

`Kerbrute` tested 76 candidate names and confirmed 7 valid accounts in the `sevenkingdoms.local` domain, which I added to my `users` file. 

## Configuring Kerberos on the Attack Machine

Before moving on to attacks, I set up my Kali machine to use Kerberos, the protocol Active Directory uses to verify who a user is. My tools will need this later to authenticate to the lab's domain controllers.

First, I installed the Kerberos client tools:

```bash
$ sudo apt install krb5-user
```

The installer asks a few setup questions. I accepted the defaults, since I planned to edit the configuration file by hand anyway.

Next, I added the lab's two Kerberos realms (a realm is Kerberos's term for a domain) to `/etc/krb5.conf`, each pointing to its domain controller:

```ini
[libdefaults]
    default_realm = sevenkingdoms.local

# The following krb5.conf variables are only for MIT Kerberos.
    kdc_timesync = 1
    ccache_type = 4
    forwardable = true
    proxiable = true
    rdns = false

# The following libdefaults parameters are only for Heimdal Kerberos.
    fcc-mit-ticketflags = true

[realms]
    sevenkingdoms.local = {
        kdc = kingslanding.sevenkingdoms.local
    }
    north.sevenkingdoms.local = {
        kdc = winterfell.north.sevenkingdoms.local
    }
```

---

I don't have any credentials yet, so there's nothing to authenticate against for now. In Part 2, I'll use the information gathered here to start attacking the domain.

