# Real-time kernel

Start `pixi shell` in the repository root so Ansible finds the local roles.
Replace `alice` with the SSH user you created in Raspberry Pi Imager.

```sh
ansible-playbook -i czesio.local, -u alice playbooks/kernel.yml
```

The role installs the RT image for the running kernel release. For example,
`6.18.60+rpt-rpi-2712` selects `linux-image-6.18.60+rpt-rpi-v8-rt`. If APT
cannot find that package, the role stops before changing the boot configuration.

The Pi reboots once with a copy of `config.txt` named `tryboot.txt`.
The trial selects `kernel8_rt.img`. The stock `auto_initramfs=1` setting loads
`initramfs8_rt`. After SSH reconnects, Ansible checks the running release and
`PREEMPT_RT` before making the selection permanent in `/boot/firmware/config.txt`.
If the RT kernel is already running, the role skips the trial reboot.

## Recovery

If the trial hangs, reset the Pi. The [tryboot flag][tryboot] applies to one
boot, so the next normal boot uses the original `config.txt`. An interrupted
run can leave `/boot/firmware/tryboot.txt` behind. The role refuses to
overwrite it. Check its contents and remove it if it belongs to that trial
before retrying.

To return to the stock kernel after a successful trial, remove
`kernel=kernel8_rt.img` from `config.txt` on the boot partition and reboot.

[tryboot]: https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#fail-safe-os-updates-tryboot
