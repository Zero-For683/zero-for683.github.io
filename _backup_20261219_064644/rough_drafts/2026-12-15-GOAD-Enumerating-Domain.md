---
title: GOAD - Enumerating the Domain with Compromised Users
categories:
  - homelab
tags:
  - active-directory
  - red-team
  - goad
  - homelab
---
# Continuing Enumeration 

After owning all the users, I loaded bloodhound to examine two main things, ACLs (who has rights over whom) and Delegations (who can act on behalf of whom) 

There are no paths to domain admins, and there are no immediately obvious rights/delegations we have. So we must go back to enumeration.

Some interesting targets to keep in mind, eddard.stark is a domain admin for the domain we've compromised

![[Pasted image 20261215140429.png]]

We can start by listing shares we have access to since we also have SMB access. 

![[Pasted image 20261215141926.png]]

nxc has a useful module called `spider_plus` that enumerates all shares the creds we provide have access to. It walks the directory tree recursively, finding every file, then we can pass in the right options with `-o` to download everything locally so we can avoid the headache of sifting through an smb connection.

```
nxc smb 192.168.56.11 192.168.56.22 -u brandon.stark -p 'iseedeadpeople' -d north.sevenkingdoms.local -M spider_plus -o DOWNLOAD_FLAG=True OUTPUT_FOLDER=/home/kali/GOAD/loot/shares
```

![[Pasted image 20261215142555.png]]


Now we can look at the shares to see if there are any interesting files

![[Pasted image 20261215142636.png]]

![[Pasted image 20261215142718.png]]

We see 3 potentially interesting files, `arya.txt`, `script.ps1`, and `secret.ps1`

`arya.txt` shows the following message:
```
Subject: Quick Departure

Hey Arya,

I hope this message finds you well. Something urgent has come up, and I have to leave for a while. Don't worry; I'll be back soon.

I left a little surprise for you in your room – the sword You've named "Needle." It felt fitting, given your skills. Take care of it, and it'll take care of you.

I'll explain everything when I return. Until then, stay sharp, sis.

Best,
John  
```
"Needle" is a potential password and can be added to our list, and creds. 


`script.ps1` shows a user:password in cleartext:
```
# fake script in netlogon with creds
$task = '/c TODO'
$taskName = "fake task"
$user = "NORTH\jeor.mormont"
$password = "_L0ngCl@w_"

# passwords in sysvol still ...
```


`secret.ps1` has an encrypted secret:
```
# cypher script
# $domain="sevenkingdoms.local"
# $EncryptionKeyBytes = New-Object Byte[] 32
# [Security.Cryptography.RNGCryptoServiceProvider]::Create().GetBytes($EncryptionKeyBytes)
# $EncryptionKeyBytes | Out-File "encryption.key"
# $EncryptionKeyData = Get-Content "encryption.key"
# Read-Host -AsSecureString | ConvertFrom-SecureString -Key $EncryptionKeyData | Out-File -FilePath "secret.encrypted"

# secret stored :
$keyData = 177, 252, 228, 64, 28, 91, 12, 201, 20, 91, 21, 139, 255, 65, 9, 247, 41, 55, 164, 28, 75, 132, 143, 71, 62, 191, 211, 61, 154, 61, 216, 91
$secret="76492d1116743f0423413b16050a5345MgB8AGkAcwBDACsAUwArADIAcABRAEcARABnAGYAMwA3AEEAcgBFAEIAYQB2AEEAPQA9AHwAZQAwADgANAA2ADQAMABiADYANAAwADYANgA1ADcANgAxAGIAMQBhAGQANQBlAGYAYQBiADQAYQA2ADkAZgBlAGQAMQAzADAANQAyADUAMgAyADYANAA3ADAAZABiAGEAOAA0AGUAOQBkAGMAZABmAGEANAAyADkAZgAyADIAMwA="

# T.L. 
```

`# T.L` alludes to someone in the domain who wrote this, or may belong to. 

The key data is a list of 32 random bytes (0-255, or a 256-bit AES key), and the secret is encrypted with AES using the powershell cmdlet `ConvertFrom-SecureString`. 

So we can input the key and secret, then run the two necessary commandlets to get the secret data

![[Pasted image 20261215144617.png]]


Looking through all of the users on each domain, we can see T.L. likely refers to `tywin.lannister` OR `tyron.lannister`


![[Pasted image 20261215145000.png]]
![[Pasted image 20261216140319.png]]


To confirm, I ran a quick nxc command. 

![[Pasted image 20261216140531.png]]

We can safely assume `tywin` is the account we compromised.
