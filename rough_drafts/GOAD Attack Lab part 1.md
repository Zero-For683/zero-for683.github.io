
Throughout this attack phase, I will be referencing Orange Cyberdefense's mindmap for AD

Check it out yourself, its a great resource to make sure you've checked all your bases:
https://orange-cyberdefense.github.io/ocd-mindmaps/img/mindmap_ad_dark_classic_2025.03.excalidraw.svg


We start with enumeration


# Network Scanning


We can just start with SMB, as its the fastest way to get domain name information.

![NetExec SMB sweep of the lab subnet](/assets/images/goad/nxc-smb-host-discovery.png)

Now we determine which machines are Domain Controllers. DC's register SRV records in DNS, which is how we identify them.

![DNS SRV lookup for domain controllers](/assets/images/goad/dig-srv-dc-lookup.png)

The domain controller for `north.sevenkingdoms.local` is WINTERFELL (`192.168.56.11`)

The domain controller for `sevenkingdoms.local` is KINGSLANDING (`192.168.56.10`)

So we have two domains:
- sevenkingdoms.local (.10)
- north.sevenkingdoms.local (.11)

north is the child domain of kingslanding

Now we can start a network scan. Since nmap takes a long time, since we must do a full tcp, we can use rustscan and parse it into nmap like so

```
rustscan -a targets.txt -r 1-65535 --ulimit 5000 -- -sC -sV -oN goad_full_nmap --append-output
```

![RustScan full port scan](/assets/images/goad/rustscan-full-port-scan.png)

I will leave out the full nmap scan as the output it lengthy. I'll paste the relevant details when necessary. 
# /etc/hosts file update

Now we have to piece it all together into our /etc/hosts file. We match and place all the domains from the nxc output

![/etc/hosts entries for the lab](/assets/images/goad/etc-hosts-entries.png)


# Username enumeration

We can use nxc again to enumerate users. Here its discovered users are leaked with nxc, so I pipe it into awk and manually delete a few lines from users.txt

![NetExec user listing](/assets/images/goad/nxc-smb-users.png)
![Saving NetExec users to users.txt](/assets/images/goad/nxc-users-to-file.png)


We can brute-force enumerate users, but need a list. Since this is based on game of thrones, and the usernames follow a determined format (first.last) we can get all of the characters names, format them, and test. Its easiest to just ask AI to give us the list for us. Here was my prompt:

```
Find all of the character names from game of thrones, and output them here for me in the format first.last
```

With the list in hand, we can brute force using kerbrute, then add them into our users.txt file

![Kerbrute username enumeration](/assets/images/goad/kerbrute-userenum.png)

We can also brute-force using nmap too:

```
nmap -p 88 --script krb5-enum-users --script-args="krb5-enum-users.realm='sevenkingdoms.local',userdb=users.txt" 192.168.56.10
```

![Nmap krb5-enum-users results](/assets/images/goad/nmap-krb5-enum-users.png)

This gives us the same result as the kerbrute enumeration. 


# Configuring kerberos on our system

Last thing we need to do before continuing is configure out kerberos on our system

We can download the tool via 

```
sudo apt install krb5-user
```

Then press enter throughout the entire thing for defualts. 

I added the two realms, so my /etc/krb5.conf file looks as so:

![krb5.conf realm configuration](/assets/images/goad/krb5-conf-realms.png)

All other settings stay default

We have no creds to test so we will leave it as is

---

We will continue in the next one with some attacks we can conduct with the information we've collected