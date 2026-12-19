---
title: GOAD - Environment Enumeration
categories:
  - homelab
tags:
  - active-directory
  - red-team
  - goad
  - homelab
---
# Active Directory Enumeration

Throughout this attack phase, I'll be referencing [Orange Cyberdefense's Active Directory Mindmap](https://orange-cyberdefense.github.io/ocd-mindmaps/img/mindmap_ad_dark_classic_2025.03.excalidraw.svg)

This is an excellent reference for organizing Active Directory enumeration and ensuring important areas aren't overlooked.

We'll begin with network enumeration, identifying domain controllers, discovering users, and configuring Kerberos for subsequent testing.

# Network Scanning

As with any test, we start with some basic scanning.

## Initial SMB Enumeration

We'll start with Server Message Block (SMB) enumeration because it provides a quick way to gather information about machines and identify domain-related details across the lab subnet.

```console
$ nxc smb 192.168.56.0/24
SMB  192.168.56.1   445  G-DESKTOP     [*] Windows 11 / Server 2025 Build 26100 x64 (name:G-DESKTOP) (domain:G-Desktop) (signing:True) (SMBv1:None)
SMB  192.168.56.11  445  WINTERFELL    [*] Windows 10 / Server 2019 Build 17763 x64 (name:WINTERFELL) (domain:north.sevenkingdoms.local) (signing:True) (SMBv1:None) (Null Auth:True)
SMB  192.168.56.10  445  KINGSLANDING  [*] Windows 10 / Server 2019 Build 17763 x64 (name:KINGSLANDING) (domain:sevenkingdoms.local) (signing:True) (SMBv1:None) (Null Auth:True)
SMB  192.168.56.22  445  CASTELBLACK   [*] Windows 10 / Server 2019 Build 17763 x64 (name:CASTELBLACK) (domain:north.sevenkingdoms.local) (signing:True) (SMBv1:None)
```

## Identifying Domain Controllers

Next, we'll identify the domain controllers within the environment.

Domain controllers register Service (SRV) records in DNS. These records allow us to identify the services responsible for Active Directory authentication and locate domain controllers.

We can query the relevant DNS records to identify them.

```console
$ dig +short SRV @192.168.56.11 SRV _ldap._tcp.dc._msdcs.north.sevenkingdoms.local +short
;; Warning, extra type option
0 100 389 winterfell.north.sevenkingdoms.local.

$ dig +short SRV @192.168.56.11 SRV _ldap._tcp.dc._msdcs.sevenkingdoms.local +short
;; Warning, extra type option
0 100 389 kingslanding.sevenkingdoms.local.
```

The results identify two domain controllers:

- **WINTERFELL:** `192.168.56.11` — `north.sevenkingdoms.local`
- **KINGSLANDING:** `192.168.56.10` — `sevenkingdoms.local`

This gives us two domains to work with:

- `sevenkingdoms.local` — Domain controller at `192.168.56.10`
- `north.sevenkingdoms.local` — Domain controller at `192.168.56.11`

The `north.sevenkingdoms.local` domain is a child domain of `sevenkingdoms.local`.

## Full TCP Port Scanning

With the domain controllers identified, we can move on to a more comprehensive network scan.

A full TCP port scan can take considerable time with Nmap. To improve scanning efficiency, we'll use RustScan to identify open ports and pass the results to Nmap for service and version detection.

The scan uses a full TCP port range and requests Nmap's default scripts and service detection.

```console
$ rustscan -a targets.txt -r 1-65535 --ulimit 5000 -- -sC -sV -oN goad_full_nmap --append-output
[~] The config file is expected to be at "/home/kali/.rustscan.toml"
[~] Automatically increasing ulimit value to 5000.
Open 192.168.56.10:53
Open 192.168.56.11:53
Open 192.168.56.10:80
Open 192.168.56.22:80
Open 192.168.56.10:88
--snip--
```

I'll omit the complete Nmap output because of its length. Instead, I'll include relevant findings throughout the following sections whenever they become useful.

# Updating the `/etc/hosts` File

Now that we've identified the domain controllers and their associated domains, we can organize this information in our local `/etc/hosts` file.

We'll use the hostnames and IP addresses discovered during SMB enumeration and DNS lookups to create the entries.

```text
192.168.56.11 winterfell winterfell.north.sevenkingdoms.local
192.168.56.22 castelblack castelblack.north.sevenkingdoms.local
192.168.56.10 kingslanding kingslanding.sevenkingdoms.local sevenkingdoms.local
```

Keeping these entries organized makes it easier to reference the different machines and domain controllers throughout the engagement.

# Username Enumeration

With the initial network information collected, we can begin identifying domain users.

## Enumerating Users with NetExec

We'll use NetExec to enumerate available domain users. The results can be exported into a text file for further analysis.

```console
$ nxc smb 192.168.56.10-11 --users
SMB  192.168.56.10  445  KINGSLANDING  [*] Windows 10 / Server 2019 Build 17763 x64 (name:KINGSLANDING) ...
SMB  192.168.56.11  445  WINTERFELL    [*] Windows 10 / Server 2019 Build 17763 x64 (name:WINTERFELL) ...
SMB  192.168.56.11  445  WINTERFELL    -Username-
SMB  192.168.56.11  445  WINTERFELL    Guest
SMB  192.168.56.11  445  WINTERFELL    arya.stark
SMB  192.168.56.11  445  WINTERFELL    sansa.stark
SMB  192.168.56.11  445  WINTERFELL    brandon.stark
SMB  192.168.56.11  445  WINTERFELL    rickon.stark
SMB  192.168.56.11  445  WINTERFELL    hodor
SMB  192.168.56.11  445  WINTERFELL    jon.snow
SMB  192.168.56.11  445  WINTERFELL    samwell.tarly
SMB  192.168.56.11  445  WINTERFELL    jeor.mormont
SMB  192.168.56.11  445  WINTERFELL    sql_svc
```

In this environment, the output includes some entries that aren't relevant to our user list, so I'll clean up the results before saving them to `users.txt`.

```console
$ nxc smb 192.168.56.10-11 --users > nxc-users.txt | awk '{print $5}' > users.txt
$ cat users.txt
[*]
[*]
-Username-
Guest
arya.stark
sansa.stark
brandon.stark
rickon.stark
hodor
jon.snow
samwell.tarly
jeor.mormont
sql_svc
[*]
targets
```

## Brute Forcing Usernames

We can also brute force usernames. 

Since this lab is based on *Game of Thrones*, the usernames follow a predictable `first.last` format.

We can use the character names from the series to build an additional candidate username list. AI can help generate an initial list in the required format, which we can then review and clean up.

Here was my prompt:

```text
Find all of the character names from game of thrones, and output them here for me in the format first.last
```

With the list in hand, we can brute force using kerbrute, then add them into our `users.txt` file:

```console
$ kerbrute userenum --dc 192.168.56.10 -d sevenkingdoms.local got-users.txt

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
```

# Configuring Kerberos on the Attack Machine

Before moving on to attacks, I set up my Kali machine to use Kerberos, the protocol Active Directory uses to authenticate users. My tools will need this later to talk to the lab's domain controllers.

First, I installed the Kerberos client tools:

```bash
sudo apt install krb5-user
```

The installer asks a few setup questions. I accepted the default answer for each one.

Next, I added the lab's two Kerberos realms (Kerberos's name for a domain) to `/etc/krb5.conf`, each pointing to its domain controller:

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

I don't have any credentials yet, so there's nothing to test this setup against for now.

---

In Part 2, I'll use the information gathered in this post to start attacking the domain
