# Hi3798MV100 failure capture (serial-first)

Goal: capture one failure episode with evidence instead of guessing.
TTL header = UART0, 115200 8n1. Save the full serial log for both a
good boot and a failed boot.

## 0. Bootloader (interrupt autoboot, capture before it boots)

```
printenv
```

Note `bootargs` (especially `root=` / `console=`) and any `ethaddr`.

## 1. Good boot baseline (run once, save output)

```sh
ip -br a; ip -br link; ethtool eth0
cat /sys/class/net/eth0/address
cat /etc/systemd/network/10-eth0.link 2>/dev/null
cat /proc/cmdline
mount | grep ' / '
free -m
cat /sys/class/thermal/thermal_zone*/temp 2>/dev/null
lsusb; lsusb -t
lsmod | grep -iE 'rtl|cfg80211|mac80211'
iw dev; rfkill list
ls /lib/firmware/rtlwifi/ | grep 8188
dmesg | grep -iE 'femac|phy|mmc|dw_mmc|usb|rtl|8188|thermal|error|Call Trace'
journalctl --list-boots
```

Note the MAC/IP, then cold-boot twice and check whether MAC/IP change.

## 2. When it dies (days later) — do NOT power-cycle first

Attach serial and try to log in.

- Frozen console: note the last kernel lines and whether the green:ir
  LED is solid (panic indicator). Then power-cycle; on the next boot run
  `journalctl -b -1` and save it.
- Login works: run

```sh
ip -br a; ip link; ethtool eth0
mount | grep ' / '
free -m
dmesg | tail -100
journalctl -n 100 --no-pager
cat /sys/class/thermal/thermal_zone*/temp 2>/dev/null
lsusb; iw dev
```

A read-only root mount, `EXT4-fs error`/`remount-ro`, link-down,
or a hung-task/softlockup/oops splat each indicts a different fix.

The rootfs now persists the journal (`Storage=persistent`), so
`journalctl -b -1` works after any power cut. WiFi SSID/PSK
`CHANGE-ME` placeholders in `/etc/systemd/network/20-wlan0.network`
are expected; they are not the bug.
