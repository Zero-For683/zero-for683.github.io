---
title: GOAD - Lab Build & Environment Setup
categories:
  - homelab
tags:
  - active-directory
  - red-team
  - goad
  - homelab
---
# Active Directory Enumeration

Throughout this attack phase, I'll be referencing [Orange Cyberdefense's Active Directory Mindmap](https://orange-cyberdefense.github.io/ocd-mindmaps/img/mindmap_ad_dark_classic_2025.03.excalidraw.svg).

This is an excellent reference for organizing Active Directory enumeration and ensuring important areas aren't overlooked.

We'll begin with network enumeration, identifying domain controllers, discovering users, and configuring Kerberos for subsequent testing.

# Network Scanning

As with any test, we start with some basic scanning.

## Initial SMB Enumeration

We'll start with Server Message Block (SMB) enumeration because it provides a quick way to gather information about machines and identify domain-related details across the lab subnet.

![NetExec SMB sweep of the lab subnet](/assets/images/goad/nxc-smb-host-discovery.png)

## Identifying Domain Controllers

Next, we'll identify the domain controllers within the environment.

Domain controllers register Service (SRV) records in DNS. These records allow us to identify the services responsible for Active Directory authentication and locate domain controllers.

We can query the relevant DNS records to identify them.

![DNS SRV lookup for domain controllers](/assets/images/goad/dig-srv-dc-lookup.png)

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

![RustScan full port scan](/assets/images/goad/rustscan-full-port-scan.png)

I'll omit the complete Nmap output because of its length. Instead, I'll include relevant findings throughout the following sections whenever they become useful.

# Updating the `/etc/hosts` File

Now that we've identified the domain controllers and their associated domains, we can organize this information in our local `/etc/hosts` file.

We'll use the hostnames and IP addresses discovered during SMB enumeration and DNS lookups to create the entries.

![/etc/hosts entries for the lab](/assets/images/goad/etc-hosts-entries.png)

Keeping these entries organized makes it easier to reference the different machines and domain controllers throughout the engagement.

# Username Enumeration

With the initial network information collected, we can begin identifying domain users.

## Enumerating Users with NetExec

We'll use NetExec to enumerate available domain users. The results can be exported into a text file for further analysis.

In this environment, the output includes some entries that aren't relevant to our user list, so I'll clean up the results before saving them to `users.txt`.

![NetExec user listing](/assets/images/goad/nxc-smb-users.png)

![Saving NetExec users to users.txt](/assets/images/goad/nxc-users-to-file.png)

## Brute Forcing Usernames

We can also brute force usernames. 

Since this lab is based on *Game of Thrones*, the usernames follow a predictable `first.last` format.

We can use the character names from the series to build an additional candidate username list. AI can help generate an initial list in the required format, which we can then review and clean up.

Here was my prompt:

```
Find all of the character names from game of thrones, and output them here for me in the format first.last
```

With the list in hand, we can brute force using kerbrute, then add them into our `users.txt` file:
![Kerbrute username enumeration](/assets/images/goad/kerbrute-userenum.png)


# Configuring Kerberos on the Attack Machine

Before moving on to attacks, I set up my Kali machine to use Kerberos, the protocol Active Directory uses to authenticate users. My tools will need this later to talk to the lab's domain controllers.

First, I installed the Kerberos client tools:

```bash
sudo apt install krb5-user
```

The installer asks a few setup questions. I accepted the default answer for each one.

Next, I added the lab's two Kerberos realms (Kerberos's name for a domain) to `/etc/krb5.conf`, each pointing to its domain controller:

![krb5.conf realm configuration](/assets/images/goad/krb5-conf-realms.png)

I don't have any credentials yet, so there's nothing to test this setup against for now.

---

In Part 2, I'll use the information gathered in this post to start attacking the domain