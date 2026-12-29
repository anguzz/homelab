# Upgrading Proxmox VE 8 to 9
 
Got sidetracked while working on `/network/pihole.md`. The web UI was showing this, so I upgraded while I was at it:
 
```text
Virtual Environment 8.4.19
Support for Proxmox VE 8 ends on 2026-08-31
```
 
Official guide: https://pve.proxmox.com/wiki/Upgrade_from_8_to_9
 
## Before upgrading
 
- All PVE nodes online (`pve2` was down, which fails the checker).
- Enough disk space, at least 5 GB free on root (`df -h /`).
- SSH set up in case the web UI goes down mid upgrade. I also have physical access.
- Back up VMs. I skipped this since nothing on here is critical to me if it dies.
 
## Process
 
### 1. Update to the latest 8.4 and run the checker
 
```shell
apt update && apt full-upgrade
pve8to9 --full
```
 
Reboot if a new kernel was installed.
 
### 2. Fix the failures
 
I had 2:
 
- **Node offline:** brought `pve2` back up.
- **`systemd-boot` installed:** removed it, since this host boots with GRUB.
 
```shell
apt remove systemd-boot
```
 
Rerun `pve8to9 --full` until there are 0 failures:
 
```text
TOTAL:    51
PASSED:   39
SKIPPED:  8
WARNINGS: 2
FAILURES: 0
```
 
### 3. Switch the repos from bookworm to trixie
 
This backs up the old repo files, and removes the enterprise and Ceph repos since I don't use them.
 
```shell
mkdir -p /root/apt-backup && cp -a /etc/apt/sources.list /etc/apt/sources.list.d /root/apt-backup/
 
sed -i -e 's/bookworm/trixie/g' -e 's/main contrib$/main contrib non-free-firmware/' /etc/apt/sources.list
 
rm /etc/apt/sources.list.d/{pve-enterprise,pve-no-subscription,ceph,ceph-no-subscription}.list
 
cat > /etc/apt/sources.list.d/proxmox.sources << 'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
 
grep -rn "bookworm" /etc/apt/
apt update
```
 
The `grep` should return nothing and `apt update` should have no errors. I got `599 packages can be upgraded`.
 
### 4. Run the upgrade
 
```shell
apt full-upgrade
```
 
Check that `proxmox-ve` is not in the REMOVED list before pressing `Y`.
 
Stay on the console tab until it finishes. I clicked over to `pve2` during the download and it killed the upgrade. Nothing had installed yet, so I just ran `apt full-upgrade` again.
 
It stops to ask about config files. For `/etc/lvm/lvm.conf`, the official guide says to take the new version (`Y`) if you never customized it.
 
### 5. Check and reboot
 
```shell
apt install intel-microcode
pve8to9 --full
reboot
```
 
After the reboot, `pveversion` should show `pve-manager/9.x`.
 
## Results
 
`pve` is on 9 as of 2026-12-28:
 
```text
pve-manager/9.3.1/4cbab754a7da645d (running kernel: 7.0.14-37-pve)
```
 
- [x] `pve`
- [ ] `pve2`
- [ ] `pve3`
 