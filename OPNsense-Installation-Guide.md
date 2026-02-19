This guide was tested on OPNsense 26.1 (amd64)

## 1. Enable SSH Access
Go to `System > Settings > Administration > Secure Shell` and enable:
- `Enable Secure Shell`
- `Permit root user login`
- `Permit password login`

## 2. SSH Into Your System
```sh
ssh root@$YOUR_OPNSENSE_LAN_IP
```

After logging in, enter `8` to select `8) Shell`.

## 3. Download the OPNsense FreeBSD Source Tree
```sh
opnsense-code src
```

You will need around 1.5 GiB of free space to clone the source tree.

Alternatively, you can build on another system with the same OPNsense version and copy the module binary.

## 4. Build the Kernel Module
```sh
git clone https://github.com/albb0920/aqtion-freebsd-aq2 --depth 1
cd aqtion-freebsd-aq2
make
```

If the build succeeds, you should see `if_atlantic.ko`:
```sh
ls if_atlantic.ko
```

## 5. Test the Kernel Module
Load the kernel module:
```sh
kldload ./if_atlantic.ko
```

Your Marvell (AQUANTIA) NIC should appear as `aq*` (e.g. aq0)
```sh
ifconfig
```

## 6. Install the Kernel Module
Install the module:
```sh
make install
```

After installation, you can safely remove this repository (or keep it for future updates):
```sh
cd ..
rm -rf aqtion-freebsd-aq2

# Optional: remove the OPNsense FreeBSD source tree
opnsense-code -r src
```

## 7. Set the Module to Load at Boot
### Option A: Configure in the Web UI
Go to `System > Settings > Tunables`, click `+`, and add:

```
Tunable: if_atlantic_load
Value: YES
```

Click `Save`, then `Apply`.

### Option B: Configure in SSH
```sh
echo 'if_atlantic_load="YES"' >> /boot/loader.conf.local
```

### Option C: Configure via rc.syshook
I couldn't get the module to load at boot with either option A or B for some reason, but I was able to use the "early rc.syshook" mechanism to get it to work. This is also done from the shell via SSH:
```sh
echo 'kldload if_atlantic' >/usr/local/etc/rc.syshook.d/early/50-atlantic
chmod a+x /usr/local/etc/rc.syshook.d/early/50-atlantic
```

## 8. Reboot
Reboot your OPNsense instance (either through the Web UI or console), then confirm an `aq*` interface appears after reboot.
