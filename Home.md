This is a fork of the abandoned [aqtion-freebsd](https://github.com/Aquantia/aqtion-freebsd) driver, adding support for the AQ2 family chips
(AQC113/AQC113C/AQC113CS/AQC114CS/AQC115C/AQC116C).

**Please note that I don't have hardware to test anything other than AQC113C, your mileage may vary.**

## How is this made?
- Some OpenBSD code was ported directly.
- We only looked at the Linux driver to understand register layout and operation protocols.  
  Our intent is to avoid bringing in any GPL code.
- Most patches were written by LLMs.<br>
  Every change after `55fe5965ece8cee09a914630dbab8e03161990d0` has been reviewed carefully by the maintainer.

## Is it working?
Yes.<br>
Tested on FreeBSD 15.1 and OPNsense 26.1.

## Project status
All functions I use are working (though the scope is very limited).

- Pending a full code review of the changes introduced in commit [55fe5965ece8cee09a914630dbab8e03161990d0](https://github.com/albb0920/aqtion-freebsd-aq2/commit/55fe5965ece8cee09a914630dbab8e03161990d0)
- Pending additional testing to make the driver more mature

## Notes on force pushes
Current `master` branch is being rebased against FreeBSD in tree `aq` driver.

It's hard to do the rebase right in one shot, I'm still fixing each commit as I find new problems.

Instead of doing `git pull` to update, please do this for now:
```bash
git fetch && git reset --hard origin/master
```

Old history is in the `before-rebase` branch.

## How to install
### FreeBSD
* Make sure you have full FreeBSD source tree under `/usr/src`<br>
  If not, follow [this handbook](https://docs.freebsd.org/en/books/handbook/cutting-edge/#updating-src-obtaining-src)
* `git clone https://github.com/albb0920/aqtion-freebsd-aq2.git`
* `cd aqtion-freebsd-aq2`
* `make && make install`
* If everything works, `echo 'if_atlantic_load="YES"' >> /boot/loader.conf`

### OPNsense
See [OPNsense Installation Guide](https://github.com/albb0920/aqtion-freebsd-aq2/wiki/OPNsense-Installation-Guide)

## Tuning
Not specific to this driver, if you cannot use large MTU (jumbo frame),
you can try enabling TX abdication for better RX performance. (~48% uplift in issue #8)

This might harm TX performance, so need benchmarking.

```
# Runtime
sysctl dev.aq.0.iflib.tx_abdicate=1

# Or permanently
echo "dev.aq.0.iflib.tx_abdicate=1" >> /boot/loader.conf
```
