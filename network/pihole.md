# Setting up a Pi-hole
 
## What is a Pi-hole
 
When I'd hear people talk about setting up a Pi-hole, I assumed it was a firewall that blocked ad servers. It's actually a DNS forwarder that blocks by name rather than by actual traffic, so in a way it's a firewall for addresses.
 
When a device asks for a name, one of three things happens:
 
- **It's on the blocklist:** Pi-hole answers `0.0.0.0`, so the ad never loads.
- **It was looked up recently:** it answers from its cache.
- **Anything else:** it asks the upstream I picked (Cloudflare) and passes the answer back.
 
So it's really a middleman. It doesn't replace Cloudflare or Google, it just filters what goes to them.
 
## Approaches I considered
 
There were two ways to get devices using it:
 
- **Pi-hole as DHCP for the whole network**, with DHCP turned off on the router.
- **DNS set per device.** I went with this one to keep it limited to my devices without affecting anyone else at home.
 
To run it I used a Debian LXC container on Proxmox instead of a VM. A VM emulates a whole computer, so it needs its own kernel, a full OS install, and its own chunk of memory and disk. A container shares the Proxmox host's kernel and only brings its own files, packages and IP, so it starts in seconds and barely uses any memory.
 
The tradeoff is weaker isolation, since the kernel is shared. For something small like a DNS forwarder on my own network that's fine, and a full VM would be too much overhead.
 
I also got sidetracked upgrading to PVE 9 along the way, that's in `notes/upgrade-pve-9.md`.
 
## Setup
 
### 1. Download the template
 
In Proxmox, go to `pve > local > CT Templates > Templates` and download `debian-13-standard`.
 
### 2. Create the container
 
| Setting | Value |
|---|---|
| Hostname | `pihole` |
| Template | `debian-13-standard_13.6-1_amd64.tar.zst` |
| Disk size (GiB) | 4 |
| Cores | 1 |
| Memory (MiB) | 512 |
| Swap (MiB) | 512 |
| IPv4 | Static |
| IPv4/CIDR | `192.168.1.14/24` |
| Gateway (IPv4) | `192.168.1.254` |
| DNS domain | (blank) |
| DNS servers | `1.1.1.1` |
 
512 MiB is plenty. Pi-hole and a minimal Debian only use around 100 to 200, and the rest is headroom for updates and blocklist rebuilds. It's a limit, not a reservation.
 
Then create it and wait for it to spin up.
 
### 3. Install Pi-hole
 
In the container's console, I did a quick lil upgrade and then ran the installer:
 
```shell
apt update && apt full-upgrade -y && apt install -y curl
curl -sSL https://install.pi-hole.net | bash
```
 
I went with:
 
- **Upstream provider:** Cloudflare (DNSSEC)
- **Blocklist:** StevenBlack's Unified Hosts List
- **Query logging:** yes
- **Privacy mode:** 0 (show everything), so I can troubleshoot and see what my devices are doing
 
At the end it shows the addresses, the web interface and the admin password:
 
```text
Installation Complete!
 
Configure your devices to use the Pi-hole as their DNS server using:
 
IPv4: 192.168.1.14
IPv6: <pihole-ipv6>
 
View the web interface at http://pi.hole:80/admin or http://192.168.1.14:80/admin
 
Your Admin Webpage login password is ********
```
 
### 4. Test it from my desktop
 
Before changing any settings, I queried the Pi-hole directly:
 
```text
C:\>nslookup doubleclick.net 192.168.1.14
Server:  pi.hole
Address:  192.168.1.14
 
Name:    doubleclick.net
Addresses:  ::
          0.0.0.0
 
C:\>nslookup github.com 192.168.1.14
Server:  pi.hole
Address:  192.168.1.14
 
Non-authoritative answer:
Name:    github.com
Address:  20.169.109.160
```
 
The ad domain is blocked and GitHub resolves like normal.
 
### 5. Point my desktop at it
 
From PowerShell as admin:
 
```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses "192.168.1.14","<pihole-ipv6>"
Clear-DnsClientCache
```
 
Then I checked that it stuck. The IPv6 one didn't, but IPv4 did and lookups now go through Pi-hole by default:
 
```text
PS C:\> Get-DnsClientServerAddress -InterfaceAlias "Ethernet 2"
 
InterfaceAlias               Interface Address ServerAddresses
                             Index     Family
--------------               --------- ------- ---------------
Ethernet 2                          29 IPv4    {192.168.1.14}
Ethernet 2                          29 IPv6    {}
 
PS C:\> Resolve-DnsName doubleclick.net
 
Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
doubleclick.net                                AAAA   2     Answer     ::
doubleclick.net                                A      2     Answer     0.0.0.0
```
 
If I ever need to undo it:
 
```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ResetServerAddresses
```
 
The same setting is in the Control Panel under `Network and Internet > Network and Sharing Center > Ethernet 2 > Properties > IPv4 > Use the following DNS server addresses`.
 
I thought about adding an alternate DNS server, but Windows doesn't treat it strictly as a backup. If Pi-hole is slow to answer, it can switch to the alternate and stay on it for a while, so ads come back and it's hard to tell why.
 
### 6. Turn off DNS over HTTPS in Firefox
 
Firefox can send its lookups straight to its own DNS provider and skip Pi-hole, so I set `Settings > Privacy & Security > DNS over HTTPS` to Off. The tradeoff is my ISP can see my DNS lookups, which I don't mind (for now). Later I can have Pi-hole encrypt its own upstream lookups with something like Unbound, and get both.
 
## Testing it on real sites

 <img width="1563" height="810" alt="image" src="https://github.com/user-attachments/assets/c557e2ad-379d-4271-b5bc-1150ee27c59f" />

### Hulu
 
Hulu ads still played, since they're built into the stream and don't come from a separate ad domain. The funny part is that clicking through to the advertiser failed, because that link goes through `beacons.extremereach.io`, which didn't resolve.
 
### Daily Mail
 
Next I tried https://www.dailymail.com/ushome/index.html, which has a ton of ads. The web UI showed a ton of blocked queries after like 2 minutes, but some ads were still slipping through.
 
For more coverage I added HaGeZi's Pro list under `Lists`:
 
```text
https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt
```
 
It had a gray question mark next to it, meaning it hadn't downloaded yet. Adding a list only saves the address, so I had to run this in the container's console to pull it:
 
```shell
pihole -g
```
 
The page was cleaner after that and most ads were gone, but a few images and gifs kept showing up late.
 
## Chasing down Ad-Shield
 
I grabbed the URL from one of those ads and it pointed to `html-load.com`. That belongs to Ad-Shield, a service sites pay to get around ad blockers. It notices the normal ads were blocked, then loads replacements through its own domains with scrambled links, which is why they show up late.
 
Pi-hole was still resolving it, and the CNAME gives away who it is:
 
```text
PS C:\> Resolve-DnsName 0.fb.stg.html-load.com
 
Name                           Type   TTL   Section    NameHost
----                           ----   ---   -------    --------
0.fb.stg.html-load.com         CNAME  153   Answer     adshield-fallback-staging-yp6cs.b-cdn.net
 
Name       : adshield-fallback-staging-yp6cs.b-cdn.net
QueryType  : A
TTL        : 33
Section    : Answer
IP4Address : 143.244.49.179
```
 
I added `html-load.com` as a wildcard under `Domains`, but the ads just came back from another domain, `content-loader.com`. So I blocked the rest of the ones I could find, plus a regex for the CNAME they point to:
 
```shell
pihole --wild html-load.com html-load.cc content-loader.com css-load.com error-report.com
pihole --regex '(^|\.)adshield.*\.b-cdn\.net$'
```

 <img width="1264" height="704" alt="domains-blocked" src="https://github.com/user-attachments/assets/451eca1b-42a4-4a3a-b7be-1e7b21a71707" />

Now the site throws a "please allow ads" popup and won't load the page at all. I'm fine with that, I don't actually care about the page, I just wanted those ads blocked regardless.

 <img width="1457" height="807" alt="Screenshot 2026-12-28 215417" src="https://github.com/user-attachments/assets/d0bf7dcb-f5f2-4590-a67c-9e1d3e87c9af" />

## Where Pi-hole stops
 
Pi-hole can only block by domain. It can't do anything about ads served from the same place as the content, or a script inside the page. For that I added [uBlock Origin](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/) in Firefox, which works for Hulu.
 
So Pi-hole covers anything I point at it, and uBlock Origin picks up what's left in the browser.
 

## Could've just used a public one

I could also just use AdGuard's free public DNS servers, idk why I jumped through all these hoops: 94.140.14.14 and 94.140.15.15

They block ads and trackers the same way with nothing to run. But with Pi-hole I administer it myself, so I pick the lists, block my own domains and see what my devices are looking up, which is nice I suppose.